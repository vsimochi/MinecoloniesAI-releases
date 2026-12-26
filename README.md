# MineColonies AI

Your MineColonies citizens talk, remember you, get to know each other, sing along with your music and speak with their own voices.

There are two downloads, both in the [newest release](https://github.com/vsimochi/MinecoloniesAI-releases/releases/latest):

| File | What it is | Who needs it |
|---|---|---|
| **`minecoloniesai-0.1.0.jar`** | The mod | The server **and** every player |
| **`MinecoloniesAI-voice-files.zip`** (1.1 GB) | The voices, hearing and singing | Only the server. In single player: you |

Without the zip the mod still works, but citizens only answer in text.

## What you need first

- Minecraft **1.21.1** with **NeoForge 21.1.248** or newer
- [MineColonies](https://www.curseforge.com/minecraft/mc-mods/minecolonies) 1.1.1368 or newer, with the mods it needs (CurseForge adds those by itself)
- [Simple Voice Chat](https://www.curseforge.com/minecraft/mc-mods/simple-voice-chat) 2.6.22 or newer, to hear the citizens and talk to them. On the server and for every player

## Install: single player

1. Open your **game folder**. That is the folder with `mods` and `saves` in it. In the CurseForge app: right-click your profile, then **Open Folder**.
2. Put `minecoloniesai-0.1.0.jar` into `mods`.
3. Move `MinecoloniesAI-voice-files.zip` into the game folder itself, **not** into `mods`.
4. Right-click the zip and choose **Extract All...**. Windows suggests a new folder that ends in `\MinecoloniesAI-voice-files`. **Delete that last part**, so that the path ends with your game folder. Then press **Extract**.
5. Compare it with the picture below. You can delete the zip now.

```text
your game folder/
├── config/
├── mods/
│   └── minecoloniesai-0.1.0.jar
├── saves/
└── MinecoloniesAI/          <- from the zip, next to mods
    ├── CREDITS.md
    ├── INSTALL.txt
    ├── singing/
    ├── speech/
    └── voiceforge/
        ├── models/
        └── native/
```

6. Start the game and open your world.

## Install: server

1. Stop the server.
2. Put `minecoloniesai-0.1.0.jar` into the server's `mods` folder.
3. Unpack the zip into the **server folder**, the one with `mods` and `server.properties` in it.
   - **Windows:** as in step 4 above, with the server folder as the path.
   - **Linux:** `unzip MinecoloniesAI-voice-files.zip -d /path/to/your/server`
   - **Rented server:** upload the zip into the main folder with the host's file manager and unpack it there. If the host can not do that, unpack it on your computer and upload the folder `MinecoloniesAI`.
4. It should look like this:

```text
your server folder/
├── config/
├── mods/
│   └── minecoloniesai-0.1.0.jar
├── server.properties
├── world/
└── MinecoloniesAI/          <- from the zip, next to mods
    ├── CREDITS.md
    ├── INSTALL.txt
    ├── singing/
    ├── speech/
    └── voiceforge/
        ├── models/
        └── native/
```

5. Start the server.
6. Every player puts the same `minecoloniesai-0.1.0.jar` and Simple Voice Chat into their own `mods` folder. Players do **not** need the zip.

Simple Voice Chat uses its own port, normally UDP 24454. It has to be open on the server, or nobody hears anything.

## Did it work?

Open `logs/latest.log` in the server folder (single player: the game folder, after you opened a world) and look for this line:

```text
[VoiceForge] 18 voices ready on the processor
```

In the game, stand in your colony and type `/mcai`. Choose a citizen, press **Configure** on the Voice card and then **Test Voice**.

| Problem | What to do |
|---|---|
| The log says that no voices are available | The folder is in the wrong place. Most often it is one folder too deep, like `MinecoloniesAI-voice-files/MinecoloniesAI`. Move the inner `MinecoloniesAI` next to `mods` and start again |
| The voices are ready, but you hear nothing | Is Simple Voice Chat installed on both sides, and is its port open? Is its volume up? |
| You are not let onto the server | The server and the players have different versions of the mod. Use the jar from the newest release everywhere |
| An older setup stays silent | In `config/minecoloniesai-server.toml`, `provider` under `[tts]` has to be `"voiceforge"` |

## Give the citizens a mind (an AI)

The voices speak what an AI thinks up. Without an AI, citizens only have simple ready-made answers. Choose one in `config/minecoloniesai-server.toml` under `[ai]` (on a server in the server's `config`), then restart:

| | `endpoint` | `model` | `apiToken` |
|---|---|---|---|
| **[Ollama](https://ollama.com)**, on your own computer (the default) | `http://127.0.0.1:11434` | `qwen3:4b` | stays empty |
| **[NVIDIA](https://build.nvidia.com)**, online | `https://integrate.api.nvidia.com/v1` | the name of a model there | your key |
| **[Google Gemini](https://aistudio.google.com)**, online | `https://generativelanguage.googleapis.com/v1beta` | the name of a Gemini model | your key |

For Ollama, install it and run `ollama pull qwen3:4b` once. Never share your key or a settings file that holds one.

## Faster voices with an NVIDIA graphics card (optional)

The voices run on the processor, on Windows and Linux. On 64-bit Windows with an NVIDIA card they can use the card instead: put the CUDA 12 and cuDNN 9 `.dll` files into `MinecoloniesAI/voiceforge/cuda`. They come from NVIDIA and are not in the zip. If one is missing, the log names it.

## Updates

- **Players:** the game downloads new versions of the mod by itself and uses them from the next start on.
- **Server:** replace the jar by hand whenever a new version is out. The server and all players need the same one.
- **Voice files:** they do not update by themselves. When the notes of a release say that they changed, unpack the new zip in the same place and let it replace the files. Your own voices and songs stay.

## Rules

- The voice files are **for non-commercial use only**. Where everything comes from is in [`CREDITS.md`](CREDITS.md), also in the zip. Keep that file with the voice files if you pass them on.
- Only make voices of people who agreed to it, and only use music you may use.

This page only holds finished downloads, no source code.
