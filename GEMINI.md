# SFXMint

The `sfxmint` MCP server provides free CC0 1.0 sound effects, seamless looping BGM, server-side 5-bus video mixing, and optional AI audio generation (https://sfxmint.com). Connect via OAuth 2.1 (`https://sfxmint.com/mcp/oauth`) or API key (`https://sfxmint.com/mcp`).

- One named UI/game event (`button-click`, `coin-pickup`, `game-over`): `get_role_sound`.
- Multiple events for a whole app or game: `get_sound_set` (38 curated sets) or `batch_search_sounds`.
- Free-text SFX or gap search: `search_sounds`; seamless looping BGM: `search_music` (17 collections).
- Auditioning 4+ events: `create_listen_page` gives the user a zero-credit preview page; `get_picks` reads back picks and notes.
- Video / trailer / Remotion mixing: use `export_video_timeline` (5-Bus Cinema Audio Mixer with `mix_preset`, `bgm:<track_id>` sidechain ducking, optional 5-bus stems, `-14 LUFS` master WAV + DaVinci FCPXML / Premiere XML / Remotion JSON) instead of writing local ffmpeg/scipy mix scripts.
- Missing cues: fill via `generate_sound`, `generate_sound_pack`, `generate_voice` / `generate_voice_pack`, `generate_ambience`, `generate_music`, `spot_video_sfx`, or `generate_video_audio` (always ask before spending paid AI sounds; never pay silently).

Download chosen files into the project and record permanent `page_url` (never signed `g=` links), license, and SHA-256 hashes in `SOUNDS.md`. Full live reference: https://sfxmint.com/api/docs.
