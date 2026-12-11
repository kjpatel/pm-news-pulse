# How to Measure Your AI Features, with Sumit Chauhan, EVP of Microsoft Office

**Source**: [Product Growth](https://www.news.aakashg.com/p/excel-agent-ship-decision)
**Author**: Aakash Gupta (featuring Sumit Chauhan) | **Date**: Dec 10, 2026

---

## Summary

Measuring an AI feature requires combining offline evals, a deliberate ship decision, online production traces, and business metrics, since evals alone can't predict real usage. The article uses Microsoft's Excel Agent Mode to show that teams can ship when an AI feature beats what users have today, even before it matches human performance.

## Key Takeaways

- **Build your offline eval set from real customer workflows.** Start with your own expertise, then expand it with subject-matter experts, and move to live production traces as quickly as possible.
- **Break each job into layers before writing metrics.** Separate single actions (L1), medium chained tasks (L2), and full end-to-end jobs (L3) so you can see exactly where the feature fails.
- **Match the grader to the task type.** Use code-based evals for factual outputs and LLM judges with binary yes/no checks for subjective outputs like design or tone.
- **Calibrate your LLM judge before trusting it.** Split human labels into roughly 10-20% training, 40% dev, and 40% test, then have humans grade about 1% of live traces (10-20 per day) on an ongoing basis.
- **Set four ship thresholds: floor, company minimum, bar, and ceiling.** Ship when the feature beats the best alternative users have today, and use a take-away test with power users to confirm they would miss it.
- **Treat evals as one input and check business metrics after launch.** Compare eval scores with real usage and retention data, since a weak eval score can coexist with strong adoption.

## Related

- [[2026-09-22 Advanced evals How to find (and fix) hidden AI failures in your product]]
- [[2026-03-20 Evals are the new PRD. Here is the playbook with the CEO of the leader in the]]
- [[2026-07-28 How to Build Frontier-Lab Quality Evals with Daniel McKinnon, ex-PM at Meta,]]
