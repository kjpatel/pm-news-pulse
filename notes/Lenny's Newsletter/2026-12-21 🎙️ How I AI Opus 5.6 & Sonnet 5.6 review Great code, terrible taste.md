# 🎙️ How I AI: Opus 5.6 & Sonnet 5.6 review: Great code, terrible taste

**Source**: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review)
**Author**: Lenny Rachitsky | **Date**: Dec 21, 2026

---

## Summary

Claire Vo's week-long test of Claude Opus 5.6 and Sonnet 5.6 argues that AI coding speed has outpaced product and design taste, so models need tight scoping, references, and human direction. Sonnet is the better everyday workhorse, while Opus suits high-powered, budgeted autonomous runs.

## Key Takeaways

- **Ground models in a real design system or reference.** Opus produced a strong redesign when it had a clear design system to follow, and Ninety North improved when anchored to an existing reference. Greenfield prompts yielded wildly inconsistent taste.
- **Default to Sonnet for repeatable, tactical work.** At half Opus's price, Sonnet handled bug fixes, analytics, video cuts, and scaled five sample pages into 74 outreach pages. Move everyday workloads from Opus to Sonnet.
- **Run at high effort and manage each model differently.** Give Opus tight scope and explicit checkpoints. Have Sonnet inventory existing components, research, and prior versions before writing code. Medium effort consistently underperformed.
- **Constrain overnight Opus runs with hard limits.** Set a time limit, a spending cap, and an evidence bar, such as a tested pull request plus documentation of what remains incomplete. Under those constraints, long autonomous runs worked well.
- **Use a multi-model workflow by task.** Use Gemini 4 Neon for product thinking, planning, and architecture, GPT-6.3 Astra for 3D, video, images, and audio, and Opus or Sonnet for heavy coding and execution.

## Related

- [[2026-07-24 Claude Opus 5 review this model is brilliant (but annoying)]]
- [[2026-06-30 Sonnet 5 review I ran 64 generations to find out if it's worth it]]
- [[2026-11-16 🎙️ How I AI Fable 5.2 Review + How I fight token fraud as a solo founder +]]
