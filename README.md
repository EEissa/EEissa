# Hi, I’m Essam 👋

I’m an **iOS engineer and engineering lead** with 13+ years in mobile. I build apps that talk to physical devices and software that helps children learn in Arabic, English and French.

One question keeps coming up in my work. **What happens when a perfectly good response arrives at the wrong time?** A Bluetooth connection opens after the driver taps Disconnect. A tutor explains an exercise the learner has already left. A saved edit gets sent twice because the first reply never came back.

I built these small projects so you can reproduce those problems yourself.

### Start with a failure

| Project | Try this |
| --- | --- |
| [ConnectionLab](https://github.com/EEissa/ConnectionLab) · Swift | Replay two connections out of order. Watch the old callback take over in one implementation and get closed in the other. |
| [OfflineKit](https://github.com/EEissa/OfflineKit) · Swift | Lose a server acknowledgement, restart the client and watch a duplicate write get recognized. |
| [TurnCheck](https://github.com/EEissa/TurnCheck) · Swift | Send a worked solution when a learner asked for a hint. See what a contract check catches and what it misses. |

### Explore the other demos

- **[Tutor Playground](https://github.com/EEissa/TutorPlayground)** · Change the help language, simulate an incorrect reply and replay a saved answer. Runs offline with synthetic lessons.
- **[SwiftInference](https://github.com/EEissa/SwiftInference)** · Train a small Core ML model and find out why it mistakes a retraced line for a loop.
- **[NetworkInspector](https://github.com/EEissa/NetworkInspector)** · Compare slow requests and transport failures without logging URLs or payloads.

### Beyond the demos

At Nabtino I shipped a multilingual AI tutor with lesson context, voice and guided explanations. I’ve also led releases across mobile, web, APIs and databases. One question I like to ask in design reviews is *“What happens if only half the release goes out?”*

I’m interested in senior and lead iOS roles and hands-on AI product engineering.
