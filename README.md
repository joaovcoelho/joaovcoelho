# Hi, I’m João V. Coelho 👋

I wanted to fix a bug while walking around the city. Somehow I ended up building an IDE. 🚌

I’m a Senior Software Engineer with a background in industrial IoT, Python, Node-RED and MQTT. I build developer tools for the places we actually work.

## [BRcode](https://github.com/joaovcoelho/BRcode) · Bus Reinforced Development

BRcode runs VS Code’s own extension host on Android, alongside Monaco, Git and a terminal. I built the interface around touch, which led to a surprisingly fun question.

**How do you press Ctrl+C with one thumb while your other hand holds the handrail?**

<img src="https://raw.githubusercontent.com/joaovcoelho/BRcode/main/site/public/media/brcode-C2-thumbs.gif" width="260" alt="In BRcode’s Android terminal, tapping Ctrl and then c stops a loop printing waiting for L12.">

Tap Ctrl once and it waits for your next key. Tap it twice within 300 milliseconds and it stays locked until you tap it again. [See how the keyboard handles it](https://github.com/joaovcoelho/BRcode/blob/e88e9ff6d92d124f2b4686c90d965b8b2df34e6e/src/ui/keyboard/controller.ts#L99-L124).

[Try BRcode](https://joaovcoelho.github.io/BRcode/start/install) · [Explore the architecture](https://github.com/joaovcoelho/BRcode/blob/main/docs/ARCHITECTURE.md) · [Report an issue](https://github.com/joaovcoelho/BRcode/issues)
