# FollowAnyUser

A standalone [Vencord](https://github.com/Vendicated/Vencord) user plugin that lets you follow **any** user into voice channels — even users who are **not** on your friends list.

It is a minimal adaptation of the Equicord plugin [`FollowVoiceUser`](https://github.com/Equicord/Equicord) (by TheArmagan), with the friend-list restriction removed. The original plugin is left untouched.

## Differences with the original FollowVoiceUser

| | FollowVoiceUser (Equicord) | FollowAnyUser |
|---|---|---|
| "Follow User" menu entry | Friends only | **Any user** |
| Friend check in `VOICE_STATE_UPDATES` | Yes (`RelationshipStore.getFriendIDs()`) | **Removed** |
| Alternative friend verification | — | None added |
| Rejoining the same channel after the user leaves and returns | Not re-joined (stale sentinel bug) | **Fixed** |
| Everything else | Same | Same |

No friendship check is performed anywhere, and none was introduced to replace the removed one. Only the self-check (you cannot follow yourself) is kept.

## Features (identical to the original)

- **Follow User** context-menu entry on any user profile (right-click).
- Automatic join into the followed user's voice channel when they join or move.
- **`onlyWhenInVoice`** setting (default: on): only follow while you are yourself in a voice channel.
- **`leaveWhenUserLeaves`** setting (default: off): leave the voice channel when the followed user leaves (can cause a join/leave loop, same warning as the original).
- One followed user at a time (original behavior preserved).

## Installation

1. Copy `index.tsx` into your Vencord build under `src/userplugins/FollowAnyUser/index.tsx`.
2. Build Vencord: `pnpm build --dev` (or your usual build command).
3. Install the patched client as usual.

## Usage

1. Right-click any user in Discord (friend or not).
2. Click **Follow User**.
3. When that user joins or moves to a voice channel you can see, the plugin moves you into it.
4. Click the checkbox again (it shows as checked) to stop following.

## Settings

- **`onlyWhenInVoice`** — Only follow the user when you are in a voice channel. *(default: enabled)*
- **`leaveWhenUserLeaves`** — Leave the voice channel when the user leaves. *(default: disabled)*

Setting keys are identical to the original plugin and must not be renamed.

## Known limitations (Discord-imposed)

- Discord only sends `VOICE_STATE_UPDATES` for users whose voice activity your client already receives. If you cannot see a user in a voice channel (different guild, hidden channel, etc.), there is no event to follow: the plugin cannot and does not work around this.
- The plugin does not bypass Discord permissions: joining a voice channel you cannot `CONNECT` to simply fails silently, exactly as with the original.
- No private data is accessed; only voice state events already delivered to your client are used.

## License

GPL-3.0-or-later, same as the original plugin. Copyright (c) 2025 Vendicated and contributors.
