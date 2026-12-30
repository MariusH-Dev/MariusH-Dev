[![A robin’s song becomes an audio waveform and feeds into a microcontroller.](assets/birdsong.webp)](https://mariushuebbertz.info/)

# Hi, I’m Marius

I’m a **Full Stack AI Engineer** based in Bottrop, Germany. At work, I build digital signage software with Angular, C# and ASP.NET Core. Users schedule content in a browser. Our Windows player caches media and schedules locally so the screens keep playing when the network drops.

[Portfolio](https://mariushuebbertz.info/) · [Work experience](https://mariushuebbertz.info/profil/#beruf) · [Try Paarlauf](https://mariushuebbertz.info/projekte/paarlauf/)

## When is an AI code review worth the cost?

I built **[Paarlauf](https://github.com/MariusH-Dev/paarlauf)** to find out. My Python tool lets me test a single solution, design benchmarks for specific models and compare coding agents on the same Git commit. I can trace a failed test back to the diff and see how a review affects pass rates, runtime and cost per successful run.

- **[Agent Workflow](https://github.com/MariusH-Dev/agentic-workflow)** gives each task its own Git worktree. Claude Code implements the change, Codex reviews it and I decide when to push. The public version includes a local demo and a template for your repository paths, branches and test commands.
- **[Agentic Version Control](https://mariushuebbertz.info/projekte/avc/)** is a Git tool I built at work so one agent can continue another’s task without the original chat. My anonymized case study examines three handoffs and shows how to spot outdated test results.
- **[Agent Governance](https://github.com/MariusH-Dev/standards-governance-sandbox#follow-the-experiment)** began when a GitHub App approved and merged my pull request on its own. After I changed the rules, GitHub accepted the same app’s approval and blocked its merge.

## On-device AI

**[Artenblick](https://mariushuebbertz.info/projekte/artenblick/)** started with a bird I could hear but couldn’t see. The iPhone app identifies birds by song and wildlife from photos, even offline. We’re building a hybrid search for the field guide using keywords and German text embeddings.

**[Klarzeile](https://github.com/MariusH-Dev/Klarzeile)** transcribes dictation on my Mac with WhisperKit. Gemma can clean up the text locally. If it returns an empty response, Klarzeile keeps the original transcript.
