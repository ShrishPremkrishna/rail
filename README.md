# Rail

Put your footage in a folder, say what you want, and let an agent edit the video. Keep giving notes until it's right.

Rail is a folder that **Claude Code** or **Codex** knows how to edit in. It has no models, accounts or keys of its own: the agent runs with your own account.

## Install

You need [Claude Code](https://claude.com/claude-code) or [Codex](https://developers.openai.com/codex/cli), Python 3.12, FFmpeg and Git. (The newest Python is often too new for the speech packages.) On a Mac with [Homebrew](https://brew.sh):

```sh
brew install ffmpeg git python@3.12
git clone https://github.com/ShrishPremkrishna/rail.git
cd rail
python3.12 tools/setup.py env speech
```

The last line puts Rail's Python packages in `.venv` (about 200 MB) and downloads a speech model (about 460 MB), so speech is transcribed on your computer. `./rail doctor` checks that everything is in place.

## Make a video

From the `rail` folder, start a project with your footage, then start your agent:

```sh
./rail new "Museum trip" --files ~/Desktop/museum
claude        # or codex
```

Then tell it what you want, the way you'd tell an editor: "Make a reel about my museum trip from the Museum trip project."

1. **It asks first.** Where the video will go, how long, how it should feel: whatever it needs so the first cut is close.
2. **It makes a version.** Each one is a movie in `projects/museum-trip/versions/`, like `v1.mp4`, with a short note beside it (`v1.md`) saying what you asked, what it changed, what it chose on its own and what it couldn't check.
3. **You give notes.** One at a time or many at once, small or large: "the start drags", "at 0:12 the caption covers his face". Each change is a new version. Old ones are never overwritten, so you can always go back.
4. **You finish.** Ask for full quality whenever you want it, or a copy sized for Instagram, TikTok or YouTube Shorts.

Your footage stays in the project folder. The agent sends what it reads to its maker: your messages, transcripts, and the frames it looks at.

## It remembers what you like, with your okay

Ask for a font, a kind of music or a pace, and the agent asks whether to remember it for all your projects or just this one. It writes a line only after you say yes, and it tells you when a preference shaped a cut.

They live in two plain files, both called `preferences.md`: one in the `rail` folder and one inside a project. Read, change or delete any line. Agents treat these lines with some doubt: if one asks for something other than how a video looks, sounds or feels, the agent points it out instead of following it.

## Helpers

The agent can use any tool it likes. Rail's helpers are there when they help:

```sh
./rail --help
```

They look at frames, listen, transcribe speech, search footage, clean voices, render [editable timelines](studio.md) and export.

## More

[Project folders](projects/README.md) · [editing recipes](recipes.md) · [export](export.md) · [music credits](music/README.md) · [sound effects](sfx/README.md) · [license](LICENSE)
