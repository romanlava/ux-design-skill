# Next step and noise — fewer screens, no noise, always one clear next step

Use this for any **task-oriented screen that people work through repeatedly**: record or case cards, work
queues, inboxes, triage lists, back-office consoles, field-worker phone flows, and the task screens of a
self-service portal. The question it answers: *does the person always see the one thing to do next, and nothing
that does not help them do it — and can we prove it with numbers?*

It sits inside the journey method, not beside it. `journey-evaluation.md` finds where the path breaks;
`heuristics.md` lenses 1, 2, 5, 7, 8 and 11 say what good looks like on a screen. This file adds what those leave
to judgment: a **screen anatomy**, **per-step metrics**, **budgets**, an **audit procedure** and a **failure
catalogue** specific to operator work. Where a lens already states a rule, this file links to it rather than
repeating it.

**When not to use it.** Exploratory analysis tools, creative canvases, reading surfaces, and rare one-off flows
(use the ordinary journey walk). Overview and report screens use only the "overview" budget column (§5); they
often have no single next step, and that is correct.

## 1. The method in five lines

1. **One screen = one task**, and its title names the task in the user's words. A screen is focused when its
   purpose fits a short, natural title (Microsoft inductive-UI guidance, paraphrased).
2. Every working screen carries a **next-step strip**: the reason, a question about a fact the person saw,
   2–5 short answers, ONE primary button, and a one-line consequence. The system computes the step, in one place.
3. Everything derivable (status, code, payer, amount, due date) is **computed and shown for confirmation**, never
   asked (Tesler's law; WCAG 2.2 SC 3.3.7 redundant entry).
4. Reference information stays on screen but goes **quieter by size and place**, not by transparency and not by
   hiding what the step needs. Methodology, history and full tables sit behind **one** disclosure per area.
5. Every flow is **measured** with the §4 metrics: before → mockup → built.

## 2. Principles (each with a measurable check)

| # | Rule | Check | Why (source) |
|---|---|---|---|
| P1 | One task per screen; the title is an instruction or a question ("Record what the customer said", not "Debt panel") | Title is a verb or a question, ≤6 words; one primary action per area | Microsoft inductive UI; ISO 9241-110 suitability for the task |
| P2 | **One decision, not one field.** Group a question with the facts needed to answer it. Wizard only for infrequent flows or where later questions depend on earlier answers | Decisions per step ≤2 (§5); a wizard is justified by frequency or branching, in writing | GOV.UK "one thing per page" is the default for infrequent public users; the archived MoJ pattern library and the NHS service manual allow grouping for staff who repeat tasks *if research shows it*; Companies House / DWP: for colleagues the "thing" is larger; Microsoft: wizards for infrequent tasks; Tullis 1983: search time follows the number and size of groups, not the amount of data. **Treat grouping for daily staff as a hypothesis to confirm in the first audits** |
| P3 | Exactly one primary action per screen area, ≤2 secondary, the rest in one overflow menu; a consequence line under the primary | Primary buttons per area = 1; consequence line present | Von Restorff (`psychology.md` §D); agent desktops narrow the action surface: Salesforce Path, Next Best Action (accept/reject), Linear Triage, ServiceNow playbooks |
| P4 | Ask about physical facts, not system states; no internal words on screen | Internal-words count = 0 (§4) | Lens 2 (match to the real world) |
| P5 | The system absorbs complexity; the person confirms. Pre-filled values are visible and changeable with one "Change". Never silently record a check that may not have happened | Typed fields the system could derive = 0 | Tesler's law (`psychology.md` §C); NN/g "offload tasks" |
| P6 | Show exceptions, not everything. A work list shows rows that need action plus "Show all N". Colour and alarms only for deviations that have a defined action (lens 8) | Default filter = needs action; every coloured state maps to an action | ISA-101 high-performance HMI; ISA-18.2 / EEMUA 191 (an alarm requires a response); ASM Consortium simulation (n=21): abnormal situations detected before an alarm 48% vs 10%, solved in 10.6 vs 18.1 min (industry publication) |
| P7 | Quieter by size and place, not by hiding what the step needs (the rule itself is lens 8; this adds the check) | Clicks to the information the step needs = 0; ≤1 disclosure per area | Few (one screen, no switching); NN/g "reduce clutter without reducing capability"; calm technology; Koppel et al. 2005 (JAMA, one hospital): information fragmented across screens facilitated medication errors |
| P8 | Measure critical-path time, not screen beauty. A click is not the enemy; a decision, a read or a wait on the critical path is | Every audited flow carries a before → after KLM estimate; a change that cuts clicks but adds decisions or seconds needs a stated reason | Project Ernestine (Gray, John & Atwood 1993): a "better" operator workstation was ~0.65–0.8 s slower per call (the CHI'92 précis puts 0.8 s at ~$2.4M a year), and CPM-GOMS predicted it; click count does not predict success |
| P9 | Prevent errors by constraint (finite answers as buttons); keep the submit enabled and, on activation, focus the missing field with the message beside it | No submit disabled without a visible reason | Lenses 5 and 9; ISO 9241-110 controllability. Practitioner guidance, not a measured result: a greyed button with no reason leaves the person guessing what is missing |
| P10 | After the action, go to the next object ("Next: <name>"), not back to a dead end — with a visible way back to the list. An empty queue says when the next item is due | 1 press from save to the next record; ≤1 to the list | Inbox "send and close" pattern (Intercom); journey §4 dead ends; peak-end — the ending of each unit of work |
| P11 | A computed step shows its **reason**, and the manual alternative stays visible. "One next step" is the default order, not a ban on choosing: in a queue the operator may take another item | Every strip has a reason line; the alternative is visible without a disclosure | Automation bias (Parasuraman & Manzey 2010): with imperfect aids people err by commission and omission, experts included, and training does not prevent it; ISO 9241-110 controllability |
| P12 | Daily operators get accelerators: keyboard answers for frequent choices, bulk actions for uniform rows. No single-key irreversible action without undo or confirmation | Daily paths: main answers reachable by keyboard; irreversible single-key actions = 0 | Lens 7; Linear Triage shortcuts; complaints about accidental send-and-close |
| P13 | Accessibility of the strip: a sticky strip never hides keyboard focus (SC 2.4.11); known data is not re-entered (3.3.7); help in the same place on every screen (3.2.6); "Details" is a `button` with `aria-expanded`, keyboard-operable | Yes/no per item in the audit table | WCAG 2.2; WAI-ARIA APG disclosure pattern; lens 12 |

## 3. Screen anatomy

**Record card**, top to bottom:

1. **Identity line** (sticky): name, stage and 2–4 distinguishing facts (compare a Salesforce record header:
   title + 4 compact fields).
2. **Next-step strip**, the first thing in the main column:
   - the **reason in words**, each number once ("Missed the 600 payment due Tue 17 Nov");
   - a **question about a fact** with 2–5 answer buttons, the system's default visibly selected;
   - a **one-line result** of what the system computed from the answer;
   - **one primary button** with an outcome verb, ≤2 secondary actions, and a visible text link to the rare but
     legitimate exit;
   - a **consequence line**: what changes and what opens next.
   For a multi-step path, show "Step 2 of 4" with the same labels in every state.
3. **Computed values, shown**: one status label, amounts, dates, payer — each with "Change" where the person may
   correct it.
4. **Quiet reference**: side column, small type, no colour.
5. **One disclosure** ("Details"): how it was calculated, full breakdown, history, full message text.
6. **Never on the card**: a second primary button; two blocks offering the same action; internal words; the same
   number repeated **with the same meaning on the same screen** (the same value in another block with another
   meaning is not a repeat); empty tiles.

**Work queue**: one row = one record, with a phrase saying what to do and one button; the default filter is
"needs action today", not "All"; at most 4 tiles above the first row.

**Phone task screen**: the same strip, the primary button in the thumb zone (≥44 px), typing only behind
"Other…" (see `archetype-mobile-consumer.md` §1 for ergonomics).

**One rule for the step.** A single pure function computes the next step from the record's facts — ranked rules,
first match wins. The queue row, the card strip, any mirror task and the counters all read it, so they never
disagree. In build mode, specify this function with the screen — e.g. `nextStep(facts) → { reason, question,
answers, default, primary }`.

## 4. Metrics, counted per step of a flow

| Metric | How |
|---|---|
| Screens / dialogs | every new page, tab or dialog on the path (dialogs inside a card count) |
| Clicks | presses, excluding typing; scrolling to reach a button = +1 |
| Decisions | choices the person makes |
| Typed fields | fields typed by hand, and how many of them the system could derive |
| Numbers / blocks on first screen | distinct numbers and semantic blocks above the fold; same-meaning repeats counted separately |
| Words on first screen | visible text, excluding navigation |
| Choice-to-action distance | 0 = same group · 1 = same area but below the fold · 2 = another dialog |
| Next step visible | yes / no / several competing — in every state, including error and empty |
| Internal words | enum keys, phases, column names on screen (target 0) |
| KLM estimate (s) | ≈ 1.35·decisions + 1.1·clicks + 0.2·characters + 0.4·hand moves + system waits (Card, Moran & Newell 1980; ~21% RMS error, skilled users). Compare variants with it; never promise it |

Every number in the audit cites its evidence: a screenshot or a `file:line`.

## 5. Budgets (starting targets, calibrated per product)

| | Working screen, desktop 1440×900 | Overview / report, desktop | Phone 390×844 |
|---|---|---|---|
| Screens per path | ≤2 by default (dialogs count) | ≤2 | ≤2 |
| Primary actions | 1 per area, ≤2 secondary | 1 or none | 1, thumb zone, ≥44 px |
| Answers per question | 2–5 | — | 2–4 |
| Decisions per step | 1 (max 2) | — | 1 |
| Typed fields | 0–1 per step, ≤3 per flow | — | 0; typing only behind "Other…" |
| Numbers on first screen | ~12, each once | ≤80, each once | ≤6 in ≤4 blocks |
| Words on first screen | ~150 | ≤600 | ≤80 |
| Tiles above a list | ≤4 | 1 hero + small tiles | ≤2 |
| Choice-to-action distance | 0 | — | 0 |
| Next step visible | every state | — | every state |

These are engineering targets from working-memory limits (Cowan: ~4 chunks in focus) and from walk measurements
on one product, not laws — confirm them on your first two audits and say in the report which you used. Numbers
and words on a working screen are a **target, not a threshold**: going over is a reason to group and quieten
(P2, P7; Tullis), never to hide what the step needs. A budget is never a reason to remove a function; removing
one is the product owner's decision. For menus and navigation the usual 5–7 items stand; 2–5 is for answers to
a question.

## 6. Audit procedure

Run it as step 4–6 of the evaluation workflow for operator flows; scale it down for a single screen (§9).

1. **Goal, persona, frequency.** The goal in the worker's words, who the worker is, how often they do this.
   Frequency decides speed vs guidance ("When lenses collide" in `SKILL.md`).
2. **The whole path.** Every step from the entry point (queue, task, call, notification) to the result, unhappy
   branches included.
3. **Every state captured** at 1440 (and 390 for phone paths), on demo or seeded data — never production.
4. **Step table** with the §4 metrics, each number with its evidence.
5. **Five questions per step:**
   - Is there exactly one visible next step — with its reason, and with the manual alternative visible?
   - Are we asking a fact or a system state?
   - What that we ask could the system have computed?
   - What on screen does not serve this step?
   - Where is the choice, and where is its button?
6. **Hunt the failure catalogue** (§7).
7. **Falsify each finding against the code** (`audit-method.md` §0); list the refuted ones separately.
8. **Before → after** in the same columns. Rank fixes by (errors × frequency) / effort — the method's form of
   severity × reach.
9. **Mockup first** for any non-trivial change; recount the metrics on the mockup.
10. **Fresh critic** without your conclusions, then the owner, then build, then re-measure the built flow.

## 7. Failure catalogue (operator-specific; general seams are in `journey-evaluation.md` §4)

Each failure with a short marked example. Examples are from one product and illustrate the sign, not a rule.

| Failure | Sign | Fix | *Example (one field-operations CRM)* |
|---|---|---|---|
| **Many doors to one action** | the same person or object is prompted from several blocks, tasks and messages | one block owns the action; the others go quiet and point to it | A rider in collection prompted from 5 places (card, Today row, task, SMS ladder, collector) → one line "In collection · ₱X left" |
| **Dead end after an answer** (operator form of journey §4 dead end) | an answer leads to "nothing to do yet", and tomorrow the same question is asked again | store the answer; the next screen opens on the follow-up | "Can't pay, wants to keep riding" → "No offer"; the same call again on Wednesday |
| **One event, several records** | one real-world act needs 2–3 separate saves | one dialog per real event | One call = "Log attempt" + "Record the call" + "What happened?"; header still says "Last contact never" |
| **Failure looks like success** | green toast or "waiting" state while the action failed; a raw provider error on screen | honest status in plain words, with a retry | Unsent SMS shown as sent, provider error string on the card |
| **Wrong default** | the default is the largest or riskiest value, not the usual one | the system computes the expected value as the default; others are buttons | "Paying now" defaulted to the whole debt (₱3,300) when ₱600 was agreed |
| **Choice far from its action** | the option is picked in one place and its button is below the fold or in a footer | one group: controls + result line + primary button | Plan picked at the top of a dialog; the signing method below the fold; footer shows only Cancel |
| **Data dump** | ~25–40 numbers before the first actionable row; one number repeated 4 times | hero + small tiles + action rows; each number once; the rest behind "Details" | Collector card: ~40 numbers in 12 blocks → 6 in 4 |
| **"All" by default** | the work list opens unfiltered | open on "needs action today" | Today list defaulting to "All" |
| **Status picker** | a dropdown of internal states on a routine step | buttons answering a fact; the status follows | Service: 9 statuses set by next-step buttons, never picked |
| **Back to the list after save** | after saving, the user lands on the same card and navigates back | "Next: <name>" | Save → card → "← Today" → row (3 presses) → "Next: Carlo" (1) |
| **No reason, no alternative** | the system picks the next item or answer and shows neither why nor how to choose otherwise | a reason line and a visible manual alternative (P11) | — |
| **Hidden exit** | the rare-but-legitimate exit is only in "⋯" | a visible text link in the strip | "No repair needed…" as a visible link |

Disabled buttons without a reason and "two buttons, one effect" are covered by lenses 4, 5 and 9.

## 8. When sources disagree

Resolve as in "When lenses collide" (`SKILL.md`), weighted by frequency: for daily operators prefer one decision
panel per step over a wizard (wizards for rare or branching flows); keep what the step needs visible but quiet;
weight decisions and typed fields above clicks; keep the submit enabled. If a project's design-rules base says
otherwise (e.g. "split complex forms into a wizard"), the base's own conflict resolutions govern — state the
tension in the finding rather than silently picking a side.

**Evidence strength.** Measured data is thin and old: Ernestine (field, ~78k calls), KLM, Hick/Cowan, the ASM
simulation (n=21), Tullis, Koppel (one hospital), the automation-bias review. The rest is standards (ISO, ISA,
WCAG) and guidance (GOV.UK, NHS, Microsoft, NN/g, vendors). No study was found comparing one-step-per-screen with
a dense panel for staff with low computer literacy — which is why every audit measures before and after.

## 9. Scaled down: a single screen or a quick question

Still name the goal and the step. Then answer only: (1) is there exactly one next step, with reason and
alternative, in this state? (2) what does the person type or pick that the system could compute? (3) count the
numbers and words above the fold against §5 and name the one block that does not serve the step. Three lines,
not a step table — and say which states you could not see.
