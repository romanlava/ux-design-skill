# Decision screens — the next step, enough information, the right form

Every non-promotional screen where a person chooses or acts is a **decision screen**. This file is how to
evaluate and build one: what it must communicate (§1), how much it should show (§2), in what form (§3), and how to
get the step actually taken (§4). `next-step-and-noise.md` adds measurement and budgets for operator screens people
work through repeatedly; this file applies to every decision screen, operator or not.

Each section lists its evidence and how strong it is. Treat the numbers as calibrated starting points, not laws.

## 1. Three questions every decision screen answers at a glance

1. **State** — where am I, what is the status, what does it mean? *(bridges Norman's gulf of evaluation; situation
   awareness levels 1–2, Endsley)*
2. **Next step** — the one recommended action, with its reason. *(bridges the gulf of execution)*
3. **Consequence** — what that action changes and what opens next, said *before* it is taken. *(feedforward —
   Vermeulen et al., CHI 2013; situation awareness level 3, projection)*

Checks:
- Can a newcomer state all three after ~10 seconds on the screen? (Abandonment risk is highest in the first ~10 s
  of a visit — Liu, White & Dumais, SIGIR 2010.)
- Is the primary action labeled by its **outcome** ("Send invoice"), not its mechanism ("Submit")? Outcome labels
  carry information scent (Pirolli & Card 1999).
- Does a one-line consequence sit under the primary action?
- Is the reason for a recommended step visible, and the manual alternative reachable without a disclosure?
  Recommendations behave like defaults — people accept them, experts included (Johnson & Goldstein 2003;
  automation bias, Parasuraman & Manzey 2010).
- Does every state — empty, error, loading, done — still answer all three?

Overview and report screens may correctly have no single next step; they still answer "what does this show?"

## 2. Decision-sufficient information: enough, never more

**The target is sufficiency, not completeness.** Decision quality rises with information up to a point and then
falls (the information-overload inverted U — Eppler & Mengis 2004 review). Past that point extra data is not
neutral: experts given more statistics became far more *confident* and barely more *accurate* (Tsai, Klayman &
Hastie 2008). Unimportant numbers pull weight away from important ones (Peters et al. 2007, "less is more").

How to judge a screen:
1. **Name the decision** the screen supports and list the facts it needs. That set is the **decision core**.
2. **Visible together:** every core fact at zero clicks, grouped beside the action it informs. Facts split across
   tabs get forgotten or re-found (fragmentation facilitated medication errors — Koppel et al. 2005, one hospital).
3. **Few groups:** about four groups competing for attention in the decision zone. Working memory holds ~4 chunks
   (Cowan 2001; Luck & Vogel 1997); search time follows the number and size of groups, not the amount of data
   (Tullis 1983). Count groups, not fields.
4. **Short must-read text:** what the decision needs should read in ~10 seconds — about 40 words at the average
   238 wpm (Brysbaert 2019); people read roughly a fifth of a page's words (Nielsen 2008). *(Inference, not a
   measured threshold.)*
5. **Every number with a comparison** — target, previous period, threshold, due date ("compared to what?",
   Tufte). Hard-to-judge numbers are ignored in isolation and decisive in comparison (evaluability — Hsee 1996);
   add an evaluative label ("on track", "at risk") and keep "better" pointing one way across the screen
   (Peters et al. 2007).
6. **Highlight only what needs a response.** Frequent alerts get overridden — 49–96% of drug-safety alerts in
   one review (van der Sijs et al. 2006); process-industry practice treats >10 alarms in 10 minutes as a flood and
   requires every alarm to have an action (EEMUA 191 / ISA-18.2). If most items are colored, color has stopped
   working.
7. **Density by audience:** novices and rare tasks see the core only (training wheels: novices finished 21%
   faster on a reduced interface — Carroll & Carrithers 1984, n=12); daily experts tolerate more if it is grouped
   (choice-overload effects shrink with expertise and grow with task difficulty — Chernev et al. 2015).
8. **Quieter, not hidden:** reference stays on screen at lower volume (size, position) or behind one labeled
   disclosure per area. Never hide a core fact to hit a budget.

Typical failures: a card that renders every field the data model holds; the overdue amount on tab 4; a bare
"Balance 1,200" with no due date; six red badges of which one needs action; a first-run screen with expert density.

## 3. The right form: sentence, table, number, or chart

Choose the representation from the task the person performs with it (cognitive fit — Vessey & Galletta 1991;
evidence mixed, and people often prefer tables, so default to a table or sentence when unsure):

| Task | Form |
|---|---|
| Read or act on an exact value; few values | text or a table cell |
| One judgement or yes/no | a sentence ("3 invoices overdue, oldest 12 days") |
| One key quantity and whether it's OK | headline number + delta + target |
| Trend over time | line; sparklines when many items share a view |
| Compare categories | sorted bars or dots on a common baseline |
| Many records to act on | table sorted by what needs action |
| A risk or probability | natural frequency ("3 in 100"), plus an icon array for mixed numeracy |

Supporting evidence: quantities are judged most accurately by position on a common scale, then length; worst by
angle, area, volume, color intensity (Cleveland & McGill 1984; Heer & Bostock 2010) — so no pies, donuts, bubbles
or 3D for comparison. Icon + text beats icon alone for new users (Wiedenbeck 1999). Natural frequencies improve
probability reasoning (Gigerenzer & Hoffrage 1995); icon arrays help low- and high-numeracy people alike (Galesic,
Garcia-Retamero & Gigerenzer 2009). A chart that answers no question on this screen is noise. Chart construction
craft (palettes, axes, marks) belongs to a dataviz skill where one is available.

## 4. Getting the step taken: structure over persuasion

- **Do the step instead of explaining it.** Completing a complex aid form *for* families raised filing and college
  enrolment; giving the same information alone had no effect (Bettinger et al., QJE 2012, field RCT). Changing the
  decision structure beats changing the description (Mertens et al., PNAS 2022). When completion is low, find and
  remove the blocking step before writing a banner.
- **Make the step concrete:** what, for whom, by when ("Call Acme Ltd today before 17:00", not "Follow up").
  If–then plans add a medium-to-large effect on follow-through (Gollwitzer & Sheeran 2006, d≈0.65).
- **Prompt specifically, at the moment of action.** Specific reminders raised saving; generic ones did not
  (Karlan et al. 2016).
- **Show the consequence and full cost at the decision point.** Shoppers ignore costs not shown on the tag (Chetty,
  Looney & Kroft 2009); hidden costs revealed later are a deceptive pattern.
- **Expect small effects and measure.** Nudges average ~1.4 percentage points at scale vs ~8.7 in published papers
  (DellaVigna & Linos 2022); the published average may shrink toward zero after bias correction (Maier et al.
  2022). A behavioral tweak complements a flow fix; it never replaces one.

## 5. Scaled down: a quick check of one screen

Name the goal and the decision, then answer in three lines: (1) state, next step and consequence — visible, with
an outcome label? (2) the decision core — all visible together, each number with a comparison, nothing that
changes no decision competing for attention? (3) the form — would a sentence, a number with its reference, or a
sorted table serve better than what is there? Say which states you could not see.

## Evidence strength, in one place

Strong and replicated: working-memory capacity; graphical-perception ranking; defaults; implementation intentions;
the H&R Block field experiment; salience; evaluability; natural frequencies. Solid but narrower: Tullis grouping;
Tsai et al.; Peters et al.; alert-override rates; dwell-time hazard. Mixed: cognitive fit; choice overload (mean
near zero, moderators real); nudge averages. Not used: ego depletion, "decision fatigue" from the hungry-judges
study, the Zeigarnik memory advantage. No study found for an ideal KPI count or for one-decision-per-screen vs a
dense panel for low-literacy staff — measure before and after.
