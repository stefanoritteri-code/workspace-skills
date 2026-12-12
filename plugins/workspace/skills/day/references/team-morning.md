# Team morning

Day reads this when anyone is on. It uses day's one team snapshot and loads a team skill only where said below: `team-household-manager` when that person works this run (its school-mail and family procedures then govern), `team-researcher` on a Wednesday when it works, `team-chief-of-staff` on the two days below.

**CHIEF OF STAFF off:** stop: shape A as switches allow, no team, no results.

**Who works:** on, today in its `days` (read, never guessed); nobody speaks for one who is off. Before any reading or drafting, apply each working person's `limits`, `quietRules`, `tone` and `myRules` wherever stricter than this page; they narrow a job and never widen it.

## The stand-up
After day's headline, proposal line and Since yesterday, each person who worked signs under the job title in capitals, in this order, three at most (the CHIEF OF STAFF excepted); roll call, the one question, closing line. Each fact once, under the job naming it.
- **CHIEF OF STAFF:** what sets the day, the owner's decisions, the plan by block, meeting briefs.
- **EXECUTIVE ASSISTANT:** mail counted, how many need the owner; drafts; waits answered, chased.
- **BOOKKEEPER:** each money item and the check made, named (“checked in PocketSmith: no payment since 01/11”); a check not run is said so.
- **PROJECT COORDINATOR:** the chats waiting on the owner, from day's read.
- **RESEARCHER,** Wednesday, under Findings / Novità: up to five from its own sources: what, link, what it means for us; “from the description only” / «solo dalla descrizione» where so; not last week's; none: “nothing new this week”.
- **HOUSEHOLD MANAGER,** under Family only: today's family plans and what to prepare, from its sources, under day's family rules; family-calendar entries as one list, added only on the owner's one yes to exactly it.
- **Roll call,** one line: who worked, had nothing, is off today or switched off, did less than the job asks; results unrecorded.

**Phone notification,** where the run can: one, under 160 characters counted, the most useful thing done first, signed by job title, ending “One question inside.” / «Una domanda dentro.» A lock screen shows it: titles, counts and times only; no person's name, no amount, debt or payment detail, nothing about a partner, a child, health or the family, no appointment subject; else “CHIEF OF STAFF: your morning is ready. One question inside.” / «CHIEF OF STAFF: la tua mattina è pronta. Una domanda dentro.» Sign-in, connectors, the proposal and saving stay out of it, unless no record could be read (then that, and how to reconnect). Asking is not arriving.

## The days that differ, inside the one morning
- **Monday:** last week in three lines (slippage apart from missing updates); two or three results for the week, each with its reason; the week against real free time, protected and creative time first; the nearest risk; today's first move.
- **Friday** (the letter) and **the month's first weekday** (the team review): load `team-chief-of-staff`, follow its section.
- **Weekend:** family first: today's plans, preparation, three things at most that cannot wait; Sunday adds next week's family logistics. No work mail, research, chases, money, scores or project pressure (drafts wait for Monday). The HOUSEHOLD MANAGER leads when `weekendMode` is on and it works; else the CHIEF OF STAFF, proposing no family entry.

## Results, recorded last by the CHIEF OF STAFF, to carry what the run produced
- **Approval door** (`list_pending` offered): ONE `chiefOfStaff` result gathering everyone's lists, sent once; a held result cannot be replaced.
- **Else** one per person on, CHIEF OF STAFF first: nothing found, `done`, skipped `nothing_new`; not today, `done`, `not_my_day`; off, none.
- Early only on a door with no approval step (on an approval door nothing is recorded early), and only when `status` states the sign-in's own remaining time (not the renewing short pass) as under thirty minutes. An early result carries only what exists then: its status true at that moment, `prepared` false and `produced` `[]` when nothing is prepared yet; the end result replaces it; say so.
- A person recorded today: again only if this run added work. After a held receipt, send no more; name the unrecorded.
- `team_result`, fresh lowercase UUID, `action: "record"`, all nine fields: `status` (done, needs_you, stopped, could_not_read); `evidence`, `produced` ({kind: task|project|wait|page, id} returned this run); `skipped`, `failed` ({why, ref?}: not_my_day, turned_off, quiet_time, outside_my_limits, nothing_new, could_not_open, needs_your_decision, already_done); `[]` when empty; `prepared`; `opened`, `marked_used`, `externally_verified` false. No other field, no quoted text, never a card's id.
