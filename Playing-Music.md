You can get the bot to join your VC and play an audio file you attach, using the:
# `,play` Command
Uploads and plays an attached audio file in your current voice channel.

What it does:
- Joins your voice channel
- Plays the attached audio file
- Queues additional files if something is already playing
- Auto-leaves after inactivity
- Supports queue controls (pause, stop, skip, restart, etc.)

### Usage
``` text
,play [attach your audio file]
```

## How to use
1. Join a voice channel.
2. In a text channel, type `,play`.
3. Attach an audio file to that same message.
4. Send the message.

If music is already playing, your file is added to the queue.

## Supported Input
- Attachment-based playback (upload audio file directly in Discord)
- Common formats like .mp3, .wav, etc. (depends on FFmpeg support)

### Examples
``` text
,play   + attach song.mp3
,play   + attach clip.wav
```

## More commands
* `,wp` / `,whatsplaying` — shows now playing info + metadata
* `,queue` / `,q` — shows current queue
* `,pause` — pause/resume
* `,skip` — skip current track
* `,restart` — restart current track
* `,remove <position>` — remove a queued track
* `,clearqueue` — clear queued tracks
* `,stop` — stop, clear queue and leave VC
* `,leave` — disconnect bot from VC

## Notes
- You must be in a voice channel to use ,play.
- Bot needs **Connect** and **Speak** permissions in said voice channel.
- Metadata fields in ,wp (codec, sample rate, bitrate, etc.) require `ffprobe` installed and available. You can get it from installing `ffmpeg`.
- Bot auto-leaves after inactivity (currently ~2 minutes). You can change this in `play.js`.