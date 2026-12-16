# Google is cooking: Inside DeepMind’s non-stop push to win the frontier

**Source**: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/google-is-cooking)
**Author**: Lenny Rachitsky (featuring Melvin Johnson) | **Date**: Dec 15, 2026

---

## Summary

Google DeepMind's Gemini post-training lead Melvin Johnson explains how Google turned around its frontier model position, detailing the behavior goals behind Gemini 4 Neon, how post-training shapes model taste and judgment, and how Google uses harsh public feedback and internal designers to improve the model. The conversation also covers recursive self-improvement and alignment.

## Key Takeaways

- **Treat harsh critics as a free evaluation source:** Johnson watches every minute of his harshest critics' YouTube reviews to find real failure modes. Set up a routine to review negative user and creator feedback on your product and log each complaint as a testable behavior.
- **Define specific behavior goals before tuning:** Neon's success came from explicit behavior targets for taste and judgment rather than generic quality. Write down the concrete behaviors you want your AI feature to exhibit and the ones it must avoid, then measure against them.
- **Bring domain experts into the feedback loop:** Google works with internal designers to teach Gemini better design judgment. Identify the people with the deepest craft knowledge in your product area and have them write examples, critiques, or evals for the model.
- **Understand post-training as a product lever:** Post-training shapes how a model behaves after its base capabilities are set, so it directly determines the user experience. Ask your AI vendor or engineering team what post-training was done and what behaviors it targeted.
- **Build for the speed of frontier model change:** Google went from being written off to leading in months, showing how quickly the competitive landscape shifts. Keep your AI feature architecture model-agnostic so you can swap in a better model quickly and re-run your evals on each release.

## Related

- [[Gemini 4 Neon beat GPT-6.2 and Claude in my 25-task AI benchmark]]
- [[Advanced evals How to find (and fix) hidden AI failures in your product]]
- [[Evals are the new PRD. Here is the playbook with the CEO of the leader in the]]
