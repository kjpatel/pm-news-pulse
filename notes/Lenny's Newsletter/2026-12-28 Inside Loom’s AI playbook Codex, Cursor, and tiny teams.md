# Inside Loom’s AI playbook: Codex, Cursor, and tiny teams

**Source**: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/inside-looms-ai-playbook-codex-cursor)
**Author**: Lenny Rachitsky (featuring Zach Waugh and Rick Messer) | **Date**: Dec 28, 2026

---

## Summary

Loom's engineer Zach Waugh and designer Rick Messer rebuilt Loom's Mac app from scratch in six weeks using AI coding tools, showing how a tiny team can replace an existing product and how designers and PMs can ship code themselves. The core argument is that AI lets small cross-functional teams move from prototype to production without traditional handoffs.

## Key Takeaways

- **Use debug panels as prompts and design tools.** Build in-app debug views that expose internal state so AI agents and designers can see what the code is doing, which makes requests and fixes more precise.
- **Let designers and PMs open PRs directly.** Give non-engineers a workflow to contribute code through pull requests, with guardrails and review, instead of handing off mockups.
- **Use Figma designs as pixel-precise prompts.** Export or reference exact Figma specs when prompting coding agents so the generated UI matches the design closely.
- **Build custom AI skills for recurring failure modes.** Create reusable skills that diagnose specific problems, such as failed recordings, so debugging becomes a repeatable process rather than ad hoc troubleshooting.
- **Plan for large AI-generated PRs and clean rebasing.** Break up or organize very large changes, and rebase regularly to keep code manageable and reviewable when agents produce a lot of code at once.

## Related

- [[2026-03-11 From Figma to Claude Code and back Gui Seiz & Alex Kern (Figma)]]
- [[2026-02-23 🎙️ This week on How I AI How Notion's design team uses Claude Code to design]]
- [[2026-05-11 Spec-driven development The AI engineering workflow at Notion Ryan Nystrom]]
