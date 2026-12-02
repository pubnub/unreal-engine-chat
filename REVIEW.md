# REVIEW.md

Review instructions for the PubNub Unreal Engine Chat SDK. The review action provides the general procedure, the severity definitions, the finding format with examples, and the handling of earlier findings. This file only holds what is specific to this repository.

## Scope

- Paths are relative to the repository root, which is the plugin root.
- Code wins when a comment and the implementation disagree. Cite the code.
- Trace a production change from the public chat entry point through validation, the `UPubnubClient` call, the chat result, and tests.
- Search for related declarations, macros, samples, and release metadata outside the diff.

## Writing findings

Write the way a helpful teammate would in a code review: plain words, say what you noticed and why it matters, then suggest a fix. Explain, don't just assert.

Flag an issue only when this diff introduced it, it is concrete, and the author would fix it. Skip speculative concerns and pre-existing problems.

## Review checklist

### Public API

Customers use `Source/PubnubChatSDK/Public`. Chat calls public `UPubnubClient` methods. It does not include C headers and must not start doing so. Including a C header, or calling the C library, is `major`.

- `UPubnubChatSubsystem` owns chats in a map keyed by user ID. `InitChat` builds a `UPubnubClient` and a `UPubnubChat`. `InitChatWithPubnubClient` uses a client the caller already has. A second init for the same user ID returns an error and the existing chat. `GetChat` is local.
- `UPubnubChat` is the factory and the session. The objects are `UPubnubChatUser`, `UPubnubChatChannel`, `UPubnubChatMessage`, and `UPubnubChatMembership`. `UPubnubChatThreadChannel` extends the channel. `UPubnubChatThreadMessage` extends the message. `UPubnubChatMessageDraft` is an in-memory draft owned by a channel until `Send`.
- `UPubnubChatAccessManager` reads the current auth token locally (`CanI`, `ParseToken`, `SetAuthToken`). It does not grant tokens. Granting stays on `UPubnubClient`.
- Public structs live in `Public/StructLibraries/`. Shared constants that are not customer-facing (`Pubnub_Chat_*`) live in `Private/PubnubChatConst.h`.
- Blocking names have no suffix. Non-blocking names end in `Async`. There is no `_priv`. Match the nearest peer. Do not add a new thread, service object, result base, or abstraction for one call.
- A change to a `UFUNCTION`, `UPROPERTY`, or other customer-visible signature, default, or result shape that makes existing Blueprint or C++ callers fail, or that changes the meaning, is `major`.
- Reordering existing `UENUM` values is `major`.

### Breaking changes

Breaking changes may be intentional, but must be declared in the pull request description.

- API break: removal, renaming, or retyping of a public symbol; a changed result struct; a parameter added, removed, or reordered; a reordered `UENUM`.
- Behavior break: a changed default, limit, ordering guarantee, error text, channel-id rule, or callback thread.
- The release bot owns `VersionName` in `PubnubChat.uplugin`, `PUBNUB_CHAT_VERSION_*` in `Source/PubnubChatSDK/Public/PubnubChatVersion.h`, and `version` / `changelog` in `.pubnub.yml`. Do not report a missing version bump or changelog entry.
- Bump `PUBNUB_CHAT_REQUIRES_LIBRARY_VERSION` when the change needs a core API that older `PubnubLibrary` builds do not have. Leaving a too-low requirement is `major`.
- Report one `high` finding for all undeclared source or behavior breaks. Anchor it to the most significant, and name the others.

### Sync, async, and lifetime

Follow `UPubnubChat::CreateUser`:

1. The sync method checks initialization, then field and object macros, then one or more `UPubnubClient` calls, then builds the chat object.
2. The Blueprint async overload binds the dynamic delegate to the native delegate.
3. The native async overload checks init, queues onto `AsyncFunctionsThread`, calls the sync method, then `UPubnubUtilities::CallPubnubDelegate`.

- The lambda captures `TWeakObjectPtr` and returns if it is invalid. Move input structs into the lambda.
- Queued work calls the sync chat method, which calls the sync core method. Calling `UPubnubClient::*Async` from that queue is `major`.
- Object methods (`UPubnubChatUser::Update` and peers) use the `PUBNUB_CHAT_OBJECT_*` macros and queue on `Chat->AsyncFunctionsThread`, not a thread of their own.
- Create `UObject`s with `UPubnubInternalUtilities::SafeNewObject`. `NewObject` from a background thread is `major`.
- `InitChat` sets `bOwnsPubnubClient` only when the subsystem created the client. `DestroyChat` must not destroy a client the caller owns.
- User-facing failures go through the existing result structs. Do not throw. Copy the peer's macros for "not initialized", empty fields, and failed steps.

### Operation results

`FPubnubChatOperationResult` is the chat-level result: `Error`, `ErrorMessage`, and `StepResults`. Each step stores the core `FPubnubOperationResult` under the core method name (`"SetUserMetadata"`, `"GetUserMetadata"`).

- Local failure: `FPubnubChatOperationResult::CreateError`.
- After a core call: `PUBNUB_CHAT_ADD_PUBNUB_RESULT_AND_RETURN_WRAPPER_IF_ERROR` or `PUBNUB_CHAT_ADD_PUBNUB_RESULT_AND_RETURN_OPR_RESULT_IF_ERROR`.
- After another chat call: `PUBNUB_CHAT_MERGE_CHAT_RESULT_AND_RETURN_*`.
- Those macros return on `Error`. Continuing a multi-step call after a failed step is `major`, unless the peer being copied does that.
- `CreateUser` treats "user already exists" as an error and tells the caller to use `GetUser`. Keep method-specific checks next to the peer.

### Repository

`UPubnubChatObjectsRepository` is internal. Every live wrapper with the same ID shares one stored record. Getters copy under a lock. Updates go back through `UpdateUserData` and the matching twins. Register on create, unregister on destroy. The record is removed when the count hits zero.

- User and channel IDs are the PubNub id. Message id is `[ChannelID].[Timetoken]`. Membership id is `[UserID].[ChannelID]`.
- Do not keep a long-lived pointer into a repository struct. Copy, edit, write back. A dangling pointer into that storage is `major`.

### Channels, threads, and drafts

`Type` on channel metadata is the chat kind:

- `CreatePublicConversation` forces `"public"` and requires a channel ID.
- `CreateGroupConversation` forces `"group"`. An empty channel ID becomes a new GUID. It then creates the host membership and invites the users.
- `CreateDirectConversation` forces `"direct"`. An empty channel ID becomes `direct.` plus a hash of the two user IDs sorted and joined with `&`.

Those three reject a thread ID. Threads use the `PUBNUB_INTERNAL_THREAD` prefix. Moderation channels use the `PUBNUB_INTERNAL_MODERATION` prefix. Chat-private JSON fields use the `PN_PRIV.` prefix. A second prefix is `major`.

- `FPubnubChatConfig::EmitReadReceiptEvents` is keyed by `"public"`, `"group"`, and `"direct"`. The C++ default is public off, group on, direct on. Blueprint `Make Struct` does not run that constructor. Callers that want the defaults use `UPubnubChatSubsystem::GetDefaultChatConfig`.
- `UPubnubChatMessageDraft` does not hit the network until `Send`. Mentions are markdown links, `pn-user://` and `pn-channel://`.
- Listen APIs return `UPubnubChatCallbackStop`. `Stop()` runs the stored unlisten function. `BeginDestroy` stops too. A second unlisten handle type is `major`.
- Chat listens to `UPubnubClient::OnSubscriptionStatusChanged` and rebroadcasts `OnConnectionStatusChanged`. It drops `EPubnubSubscriptionStatus::PSS_SubscriptionChanged`. A successful chat subscribe still only means the subscription was registered.

### Security

- No real keys or tokens in the diff, including tests and samples. Tests use `PUBNUB_PUBLISH_KEY` and `PUBNUB_SUBSCRIBE_KEY`, and fall back to `demo`. Do not point a chat test at `PN_PUB_KEY`.
- New logs of secret keys, auth tokens, cipher keys, or signed URLs must not print the raw value.
- `UPubnubChatAccessManager` must not gain a grant or a secret-key setter. Granting stays on the core client.

### Build and release integrity

CI does not catch these.

- Keep the engine's default C++ standard. Setting `CppStandard` or `/std:c++20`, or using a designated initializer, is `major`.
- A hand edit of release metadata is `minor`: `PubnubChat.uplugin` `VersionName`, `PUBNUB_CHAT_VERSION_*`, or `version` / `changelog` in `.pubnub.yml`.
- `PubnubChatSDK.Build.cs` depends on `PubnubLibrary` and must not depend on the C SDK module.
- Every new plugin source file starts with `// Copyright 2026 PubNub Inc. All Rights Reserved.` A missing line is `nitpick`.

### Tests

Tests are Unreal automation tests in `Source/PubnubChatSDKTests`. The test module may include private helpers. Do not move a helper to `Public/` only to test it.

- A bug fix or behavior change comes with a test that would fail without it. A miss is `major`. Comments, formatting, renames, and generated files do not need a new test.
- No client: `IMPLEMENT_SIMPLE_AUTOMATION_TEST`, names `PubnubChat.Unit.*`.
- Session tests: `IMPLEMENT_CUSTOM_SIMPLE_AUTOMATION_TEST` on `FPubnubChatAutomationTestBase`, names `PubnubChat.Integration.*`. `InitTest()` first, `CleanUp()` last, `CleanUpCurrentChatUser` when the test created the chat user.
- Network tests use latent commands and return true from `RunTest`. Wait for the core handshake with `FChatHandshakeTracker` and `FWaitForChatHandshakeCommand` before expecting a message. `PSS_Connected` and `PSS_SubscriptionChanged` count, and both are observed on `UPubnubClient`.
- After the handshake, poll HereNow and WhereNow until the user is listed. Poll App Context list reads the same way after a write.
- Ids start with `UE_ChatSDK_`. Draft unit tests do not need a client.
- Do not report that tests were not executed.

### Samples

`Source/PubnubChatSDKTests/Private/Samples` is the consumer-facing sample. Samples use the public chat API.

- Preserve `// snippet.` and `// snippet.end` markers and IDs. `// snippet.hide` / `// snippet.show` wrap compilation scaffolding only.
- No real secret keys. Demo keys stay as the nearest sample has them.
- Add a snippet for new public API in the matching sample file when that file is the consumer-facing sample for the area.

### Public comments

Public headers are read by customers in the editor and in generated docs.

- Say what the caller does and what they get back. Say whether the call blocks on the network (`Blocking:`) or only touches local state (`Local:`).
- Name a parameter only when the type does not make it obvious, or when a default is surprising.
- Do not mention the C library, its types, or its functions. Naming `UPubnubClient` is fine.
- The synchronous method carries the behavior. Each async overload is one short note that it is non-blocking, plus the callback parameter. Do not paste the same paragraph onto all three overloads.
- Wording and punctuation problems in shipped comments are `nitpick`.
- `README.md` needs an update when the diff changes a fact it states or a public step it shows. A new call that follows existing peers does not need a new paragraph.

## Do not report

- Formatting, include order, and line length.
- Taste and vague suggestions: naming preferences, extra abstractions, and performance concerns without a concrete hot path.
- Missing version bumps and changelog edits. The release pipeline owns them.
- Build and test failures already reported by required CI.
- Pre-existing issues the diff did not introduce.
- Core SDK bugs that this diff did not introduce. Chat reviews the chat plugin.
