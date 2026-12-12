# An A for Effort

**Source**: [Tomasz Tunguz](https://tomtunguz.com/state-of-the-art-on-your-laptop/)
**Author**: Tomasz Tunguz | **Date**: Dec 11, 2026

---

## Summary

Once local models match the free tier of cloud chatbots, the main lever for better answers is reasoning effort, but its payoff depends on model size and vendor. Across 17 models, a bigger model at low or medium effort usually beats a smaller model pushed to maximum effort, and the gains are far more uneven across vendors than the extra cost suggests.

## Key Takeaways

- **Prioritize model size over effort.** Load the largest model that fits your budget or RAM at low or medium effort rather than running a smaller model at maximum effort.
- **Benchmark effort on your own tasks before paying for it.** Cost per task rises about 1.7x per effort step, reaching roughly 1.4x to 20x from lowest to highest setting depending on the model.
- **Choose vendors by how much intelligence each effort step buys.** Google and Anthropic models gained more per effort step than OpenAI's in this data, so the cost-to-quality tradeoff differs by provider.
- **Cap token spend when doubling quality is the goal.** Doubling intelligence can take 11 to 25 times more tokens, so set token or cost ceilings for high-effort runs.
- **Treat local models as time and memory constrained, not token constrained.** On a laptop, tokens are free, so spend your budget on the largest model that fits in RAM at low effort.

## Related

- [[2026-08-02 How to Cut Your AI Bill From $200 to $20 a Month]]
- [[2026-10-01 Stop Overpaying for Your AI Subscription GPT-6.1 Sol, Sonnet 5.5, Opus 5.5]]
- [[2026-04-08 Claude Code Pricing Subscriptions vs API, Token Visibility, and the Models That]]
