# SidelineReel: Clip Safety Check

**Submission by Clarence Baker Jr for the SidelineReel Product Manager exercise.**
SidelineReel is part of the Ajaia product suite ([ajaia.ai](https://ajaia.ai)).

## What's here

| File | What it is |
|---|---|
| `SidelineReel_What_We_Build_Next.md` | The main document. It covers the four tasks in order: the roadmap call, the spec, the prototype, and the AI workflow note. |
| `sidelinereel-clip-check.html` | The working prototype, as a single file. |
| `README.md` | This file. |

**Prototype link:** https://mcvp18.github.io/sidelinereel-case-study/

## The decision in one paragraph

The next thing SidelineReel builds is a **clip safety check**. When the app isn't sure it has the right kid, it holds the clip back until a person confirms it. Three of this week's five support tickets were wrong-kid clips, from three clubs in three sports. Every one involved jersey numbers that look alike (14 and 4, 1 and 11, swapped digits). A reel showing another child breaks the one thing families pay for. We are **not** committing to livestreaming for Ridgeline. Instead we offer full-game replay after each game, plus a dated fix for the mix-up their own parent reported.

## How to run the prototype

You can use either option. Neither needs an install, an account or a sign-in.

- **Open the link** above, or
- **Download `sidelinereel-clip-check.html`** and open it in any web browser (Chrome, Safari, Edge or Firefox).

It works on a phone or a computer, in light or dark mode.

## Try it in about 3 minutes

1. **Club admin tab.** Six clips from Saturday's game are held for a check. For each one, the screen shows the two kids whose numbers look alike, side by side. Try these:
   - **38':** tap *It's Maya*. Her #14 is half hidden, so the app read it as #4.
   - **66':** tap *Remove clip*. That's a player from the other team.
   - **79':** tap *Ask the coach*. It's too dark to tell.
2. **Coach tab.** Settle the clip the admin passed on. Or leave it alone to see what happens at the cutoff.
3. **The yellow button at the top** moves the clock through the week:
   - The admin's notice waits until 7 AM, not overnight.
   - A reminder goes out at noon if anything is still open.
   - Anything undecided at 4 PM is left out of the weekly send.
   - Families get their reels at 6 PM.
4. **Family tab.** Pick any player to see exactly what their family received. On Chloe's reel (#7), tap *Not my kid* on the 44' clip. It's an opposing player the rule can't catch, and this button is the safety net for that.
5. **Behind the scenes tab.**
   - **Edit the roster** and watch the look-alike pairs update. Try adding #1 to see how broad the rule can get.
   - **Change the settings:** turn on "how sure" scores, or switch to a club with no admin.
   - **Read the decision record.**
   - **Press *Run all checks*.** It tests the prototype against all 16 acceptance criteria from the spec, plus a safety run.

## What's real and what's simulated

**Working logic:**
- the look-alike number rule
- holding clips back
- the admin and coach choices, including undo
- the handoff to the coach
- quiet hours for notices
- the cutoff and the weekly send
- what each family receives
- the "Not my kid" report
- the decision record and the measures
- the acceptance checks

**Simulated:**
- Video clips are drawings of a jersey, not real footage.
- Players, clips and staff are made up.
- Notifications appear on the page; nothing is actually sent.
- The "how sure" scores are sample numbers. Whether the real app produces them is an open question in the spec.

## How it was tested

- All 17 checks pass (the 16 acceptance criteria plus the safety run).
- To make sure the checks really catch problems, the logic was broken on purpose twice. Both times, checks failed as they should:
  - Stopping look-alike pairs from being found made 4 checks fail.
  - Letting held clips into families' reels made 4 checks fail, including the safety run.
- The page was clicked through in a browser at computer and phone sizes, in light and dark mode. There were no errors, and nothing ran off the side of a phone screen.

## Where to find things in the main document

| Task | Section |
|---|---|
| Task 1: Roadmap call | Evidence from all five materials, open questions, the ranking, what we won't build, and what we tell Carla and Sales |
| Task 2: Spec | Outcome, in and out of scope, where a person stays involved, 16 acceptance criteria, and the top two ways it could fail |
| Task 3: Prototype | Link, walkthrough, how it was checked, and what's simulated |
| Task 4: AI note | What AI was used for, what stayed human, and what it got wrong |
