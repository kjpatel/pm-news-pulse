# How Hims & Hers Uses Evals to Let AI Talk to Patients

**Source**: [Product Growth](https://www.news.aakashg.com/p/evals-llm-judge)
**Author**: Aakash Gupta (featuring Dheerja Kaur) | **Date**: Dec 02, 2026

---

## Summary

Hims & Hers CPO Dheerja Kaur explains how the company runs AI evals in production for a regulated healthcare product, using an LLM judge that reviews every reply before a patient sees it. The team treats clinical protocols as code, writes rubrics for tone, and triages flagged conversations daily, which lets the agent resolve about 80% of conversations without a human.

## Key Takeaways

- **Treat your domain rules as code.** Check clinical protocols or policy documents into version control so every change is tracked and can feed directly into your evals.
- **Write a rubric for the qualities users feel.** Turn subjective traits like warmth and personalization into a multi-dimension rubric that engineers can build and test against, since a protocol-only version of the product felt cold.
- **Gate every reply with a live judge.** Offline evals are not enough; put an LLM judge between the agent and the user to check each response against your protocols and rubric before it ships.
- **Run a daily triage loop with domain experts.** Review what the judge flags each day with legal and clinical partners in the room, and treat evals as an ongoing process rather than a one-time setup.
- **Test your judge against planted failures and good examples.** Write known-bad and known-good responses, check whether the judge catches the failures, and use any disagreements to fix either your answer key or your rubric.

## Related

- [[2026-02-19 AI Evals Explained Simply by Ankit Shukla]]
- [[2026-09-22 Advanced evals How to find (and fix) hidden AI failures in your product]]
- [[2026-07-28 How to Build Frontier-Lab Quality Evals with Daniel McKinnon, ex-PM at Meta,]]
