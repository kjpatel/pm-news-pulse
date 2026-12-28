# A Billion Tokens in a Backpack

**Source**: [Tomasz Tunguz](https://tomtunguz.com/tokenmaxxing-local-first/)
**Author**: Tomasz Tunguz | **Date**: Dec 27, 2026

---

## Summary

Tomasz Tunguz argues that cloud-based 'tokenmaxxing' is expensive, and that moving agent work onto owned local hardware, combined with tighter context, skills, and tool-calling, cut his cloud token use by 83% while increasing output. He concludes that heavy AI work now fits on a laptop rather than requiring a data center.

## Key Takeaways

- **Measure token spend by source before optimizing.** Track cloud versus local token volume daily so you can see which workflows drive cost and where shifting work locally would pay off.
- **Trim long chats and compact context regularly.** Compactions were the strongest driver of efficiency in his data, so set a routine to summarize and reset long sessions rather than letting them grow.
- **Turn repeated processes into saved skills.** Loading saved instruction playbooks reduced wasted steps, so capture recurring workflows as reusable skill files that agents can load.
- **Tighten tool schemas to reduce retries.** Use strict schemas, explicit parameter checks, and smaller tool sets so models get the right call on the first attempt, which cuts failed calls and token burn.
- **Split the work between a frontier planner and local runners.** Have a cloud model plan the work and local models execute it, and run bounded overnight missions with health checks and timeouts so jobs finish without supervision.
- **Target high utilization of owned hardware.** Aim for around 80% GPU utilization of local machines so the hardware pays back its cost, and expect firms capping engineer compute to make this shift more necessary.

## Related

- [[2026-06-16 5x for Free The Local Coding Stack]]
- [[2026-04-01 Tokenmaxxing]]
- [[2026-09-15 The AI cost crisis is entirely self-inflicted (and Fable 5 just made it worse)]]
