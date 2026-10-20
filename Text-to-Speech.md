# Text-to-speech

Join a voice channel, then run `,jointts` (aliases `tts`, `jtts`) or `/tts join`. The bot reads the voice channel chat and any configured TTS text channel aloud. It needs Connect and Speak permissions. TTS and music share a voice session; leave the current mode before starting the other.

## Commands

| Prefix command | Slash equivalent | Purpose |
| --- | --- | --- |
| `,jointts` | `/tts join` | Join your voice channel for TTS |
| `,leave` | `/tts leave` | Stop TTS and disconnect |
| `,ttsskip` | `/tts skip` | Skip the current spoken message |
| `,ttsvoice` | `/tts voice` | Show your personal voice |
| `,ttsvoice <name>` | `/tts voice name:<name>` | Change your voice |
| `,ttsvoice default` | `/tts voice name:default` | Reset your voice |
| `,ttsvoice list [locale]` | `/tts voicelist` | List voices, optionally by language/region |
| `,ttschannel [#channel or ID]` | `/tts channel enabled:true` | Configure an additional text channel (Manage Server) |
| `,ttschannel off` | `/tts channel enabled:false` | Remove the additional text channel (Manage Server) |

With no argument, `ttschannel` selects the current text channel. Removing it keeps voice channel chat reading enabled. Aliases: `ttsch`, `ttsv`, and `shutup`/`stfu` for skip. Prefix examples use `,`; use your instance's configured prefix.

TTS uses the configured PostgreSQL database for channel and user voice preferences. Speech is supplied through the current Edge TTS integration; no separate TTS API key is configured.
