**SRE / platform engineering → agent infrastructure.** Shenzhen.

I build alerting systems, and the rails that let AI agents touch production without being trusted.

---

### WebhookWise · an alert gateway run by agents, supervised by people

Every alert gets exactly one decision — page, notify, digest or log — and a receipt that says why. *"Why wasn't I told?"* is a lookup, not a guess.

The old version measured itself twice. Once it filed **90% of alerts as `high`** and an agentic investigator **agreed with 26%** — fixable, [by calibration](https://blog.wetalk.eu.org/ops/services/severity-calibration/). The second number wasn't: **over 30 days, 0 of 16 incidents were acknowledged by anyone.** Every mechanism was waiting for a person who wasn't coming.

So I rewrote it — one process, one SQLite file, a quarter of the code — and gave the queue to an agent. It looks at every alert first; what it keeps interrupts nobody, what it hands over interrupts people at once, in its own words, and it holds nothing longer than 45 minutes. A week now: 114 reports, 33 interruptions. → [Why, and the numbers](https://blog.wetalk.eu.org/ops/services/webhookwise-for-agents/) (中文)

### [hookstack](https://github.com/itswl/hookstack) · agents on production signals, without the keys

A pipe, a judge, a read-only investigator (**hookprobe**), and a door an agent operates through, one grant at a time. Read-only is *constructed*, not promised — scoped credentials, a bash guard, a disposable container — and the investigator proves it at startup.

The part I hadn't seen elsewhere is the input guard: **an agent cannot write what steers its next run.** One injected line in a runbook would otherwise outlive the run that read it. → [Read-only by construction](https://blog.wetalk.eu.org/ops/services/read-only-by-construction-en/) (English · [中文](https://blog.wetalk.eu.org/ops/services/read-only-by-construction/))

---

The same leash — a token per agent, a rung per grant, a receipt per act, and only a person moves the rungs — now runs [postroom](https://github.com/itswl/postroom) (every inbox) and [quotapulse](https://github.com/itswl/quotapulse) (balances, quotas, renewals). [asq](https://github.com/itswl/agent-session-query) reads what every agent CLI on the machine did, and only reads. → [Nine projects, one leash](https://blog.wetalk.eu.org/ops/services/nine-projects-one-leash/) (中文)
