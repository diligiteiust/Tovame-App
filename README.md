<img src="docs/icon.png" width="96" alt="">

# Tovame

**An assistant with character.** A 3D assistant who lives on your Mac desktop, talks with you, and helps through the day. Say it "to-VA-me".

Until version 1.8, the app was called Sorami. See [From Sorami to Tovame](#from-sorami-to-tovame).

[![Watch the video: Wren, a ranger, waves from the desktop](docs/video.jpg)](https://youtu.be/FAoYQRnjGrQ)

[Watch the video](https://youtu.be/FAoYQRnjGrQ), two minutes.

- **[Download Tovame](https://github.com/diligiteiust/Tovame-App/releases/latest/download/Tovame.dmg)** for macOS 14.5 or later, Apple silicon and Intel. Signed and notarized by Apple.
- [Product page](https://diligiteiustitiam.world/tovame/) · [Premium](https://diligiteiustitiam.world/tovame/premium/)

This public repository is for downloads and [issues](https://github.com/diligiteiust/Tovame-App/issues). The source of the app is private.

## What it does

- Walks across your desktop, listens, and answers aloud. You can write in the chat window instead.
- Voice, listening, and chat can all run on your Mac. Or use the AI service you already have: OpenRouter, Claude, OpenAI, Grok, or Google with an API key, or your own server such as LM Studio or Ollama.
- **A character, not only a voice.** Each one has a life, moods, and a way of talking of its own.
- Reminders and daily routines, weather, news, notes, stories, and music from your Apple Music library.
- **Knows your to-do lists in [Nunc Age](https://diligiteiustitiam.world/nuncage/).** Ask what is open, or add an item by voice.
- **Answers with their sources.** Your character reads the pages it finds, and the chat window shows them. For the whole web, use Tavily, Exa, or Brave Search with your own key, or your own SearXNG server. It is asked together with the free sources.
- **A voice for your AI agents** (Premium). Claude, Codex, Cursor, Grok, Gemini, and others on your Mac can tell you out loud when they are done, ask you something, and get your spoken answer. With two characters, each agent speaks through its own.
- **Knows your character in WoW Forever.** Ask what to wear, whether to take a reward, what to do next, or what is worth selling. It needs the free addon [Character Snapshot](https://github.com/arthef/character-snapshot), only reads, and never plays. Advice about gear goes by rules for each class, your talents, and your level. It needs the game in English, and it can be wrong.
- A second character can join the talk.
- Clothes, gear, size, and name of each character can be changed.
- **Bring your own** (Premium): a body from a VRM file, or a personality from a character card of SillyTavern and similar apps (PNG, JSON, or CHARX).

## Free and Premium

Free: Vesta and Argo, two androids, with everything they can do.

Premium: ten more characters and your own ones from VRM files or character cards, your own personalities, the Story Workshop, voice design, and connecting your own AI agents. $2.99 a month, $14.50 a year, or $29 once with all later versions. One key works on 3 Macs.

## Install

1. Open `Tovame.dmg` and drag Tovame to Applications.
2. Open Tovame. The welcome window helps you choose a character and the AI.
3. Right-click the character for Settings and Help.

To run everything on the Mac, plan 16 GB of memory or more, and 4 to 9 GB of disk space for the models. On a Mac with Intel, the chat on the Mac itself is slow, so a cloud service or your own server is the better choice there.

## From Sorami to Tovame

1. Install Tovame as above. If Sorami is open, Tovame asks it to quit.
2. Your settings, characters, memories, downloaded models, and your license stay. So does your folder `Sorami`.
3. Tovame offers to move the old app to the Trash. It does that only when you say so.
4. Claude Code is connected again by itself. For other agents, copy the prompt once more in Settings, under Models. Tovame tells you which ones.

## Questions

**Why would you use Tovame for voice chat with your agent if the agent already has voice capabilities?**
Voice in an agent's own app can count towards the limits of your plan, and ChatGPT Voice does on plans with shared usage. Tovame can listen and speak with models on your Mac, and then the voice costs nothing extra. The work of the agent itself counts as always.

## Guides

- [Using Tovame](docs/using-tovame.md)
- [Your own character](docs/your-own-character.md), step by step with the free VRoid Studio

## Screenshots

| | |
| --- | --- |
| ![Vesta beside the chat window](docs/talk.jpg) Ask, and hear the answer | ![Wren and Clara](docs/two.jpg) Two at once |
| ![Wardrobe](docs/wardrobe.jpg) Dress them as you like | ![Story Workshop](docs/workshop.jpg) Write your book together (Premium) |
| ![Routines](docs/routines.jpg) Your day in one list | ![First start](docs/setup.jpg) Runs on your Mac |

## World of Warcraft

Tovame is not affiliated with, sponsored by, or endorsed by Blizzard Entertainment. World of Warcraft is a trademark or registered trademark of Blizzard Entertainment, Inc., in the U.S. and/or other countries.

## Support

Something doesn't work? [Open an issue](https://github.com/diligiteiust/Tovame-App/issues), or write to developer@diligiteiustitiam.world. Please don't put license keys or API keys into an issue.
