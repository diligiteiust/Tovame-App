# Using Tovame

New here? [Watch the video](https://youtu.be/FAoYQRnjGrQ), two minutes.

## Talk

- Hold **Control Option Space**, speak, and let go. You can change this shortcut in Settings.
- Or click the chest of your character, speak, and click again.
- With two characters, both can answer: ask "What do you two think?", or choose in Settings how often the other one joins in.
- To talk without touching anything, press **Control Option L**. The microphone stays open until you press it again.
- To write instead, right-click your character and choose Chat.

The light on the chest is red while your character listens, yellow while it thinks, and green while it speaks.

![The chat window](talk.jpg)

## Move it, or make it quiet

- Hold the chest and move the mouse to carry your character to another place.
- Right-click it for Stop Speaking, New Conversation, Settings, and Quit.
- Stroke the head with the pointer, or click it. Your character likes that.
- Clicks next to the chest and the head go to whatever is behind your character.

## Things to say

- "What's the weather tomorrow?" or "What's in the news?"
- "Remind me at five to call Ola."
- "Write down that the red paint is called Rosso."
- "Play something by Chopin." This plays songs from your library in Apple Music.
- "What is on my to-do list?" or "Put the car service on my list for Monday." This needs the app [Nunc Age](https://diligiteiustitiam.world/nuncage/), and you turn it on in Settings, Skills.
- "Let's play a story in an old castle."
- "Wave!", "Dance!", or "Climb on that window."

Weather, news, and searching send your question to the internet. Settings, Skills, says where, and turns it on. The chat window shows which pages an answer comes from.

For the whole web, choose a service under **Whole web** in Settings, Skills: Tavily, Exa, or Brave Search with your own key, or your own SearXNG server. "Test search" shows whether it works. A question goes to the service and to the free sources, and one answer is made from all pages.

New items for your to-do list go into a list of Tovame's own in Nunc Age, and only those can be ticked off by voice. Your other lists are only read.

![Reminders and daily routines](routines.jpg)

## Your AI agents (Premium)

1. Right-click your character and open Settings, Models. Go to **Agents on this Mac**.
2. Choose your agent. For Claude, click **Connect Claude**. For the others, follow the steps shown there.
3. Start a new conversation in the agent. Your character tells you when it is connected.

Then ask your agent, for example: "Tell me through Tovame when the tests are done." The agent has to run on the same Mac as Tovame. With two characters on the desktop, each agent speaks through its own, and you can change who speaks for whom, mute an agent, or remove it.

## Your character in World of Warcraft

This is for WoW Forever on the Mac.

1. Install the free addon [Character Snapshot](https://github.com/arthef/character-snapshot).
2. In Tovame, open Settings, Skills, and turn on **Characters know my character in the game**. If the game is not in Applications, enter its folder.
3. Play. The addon stores your character by itself. Its button **Store character** does it at once.

Things to ask:

- "What in my bags should I wear?"
- "How many healing potions do I have?"
- "What is interesting in the region I am in?"
- "What from my bags is worth auctioning?"
- "Should I take this?" for rewards of quests and what vendors sell. Rewards need Character Snapshot 1.1.0, and vendors 1.2.0.
- "What should I do next?" or "Am I ready for a dungeon?"
- "What did I do today?"
- "That belt is wrong for me" or "I never want daggers." Your character remembers it until you take it back.

While the game is open, your character looks about once a minute, and speaks up for better gear, a dungeon, quests where you are, or badly damaged gear. In Settings, Skills, you choose how much it says. Auction prices are the ones the addon saw when you last looked around in the auction house. Tovame only reads, and never plays.

**Advice about gear** goes by rules for each class, your talents, and your level. Effects of items, bonuses of sets, and the damage of weapons count too. When your character can't judge an effect, it says that it isn't certain. Advice needs the game in English, and it can be wrong.

## When it doesn't answer

- **It doesn't hear you.** Open System Settings, Privacy & Security, Microphone, and turn Tovame on.
- **It says that a server is missing.** Open Settings, Models. "Set up step by step…" leads you through everything again.
- **It is slow.** Choose a smaller model, or a cloud service, in Settings, Models.

## Privacy

- With everything on the Mac, conversations stay there. With a cloud service, they go to the service you chose.
- Looking things up is optional and sends only what the question needs.
- Agents that you connect can't read your talks, memories, or settings.
- What the addon stored about your character in World of Warcraft goes only to the chat model you chose. Names of things in the game are looked up in the Warcraft Wiki.
- API keys are kept in the macOS Keychain. The license check sends the key, a code for the Mac, and the Mac's name to Keyforge.
