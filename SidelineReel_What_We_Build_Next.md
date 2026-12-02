# SidelineReel: What We Build Next

**Prepared by:** Clarence Baker Jr, Product Manager, SidelineReel
**Product:** SidelineReel, part of the Ajaia product suite ([ajaia.ai](https://ajaia.ai))
Prototype: https://mcvp18.github.io/sidelinereel-case-study/ (details in Task 3)

---


## Task 1. The roadmap call

**The call in short:** the next build is a safety check that holds back any clip when the app isn't sure it has the right kid, so a coach can confirm it before a family sees it. Wrong-kid clips are the one problem showing up across clubs, sports and our own numbers, and they break the thing families pay for. We are not committing to livestreaming for Ridgeline. Instead we offer full-game replay after each game, plus a dated fix for the mix-up their own parent reported.

### 1.1 What every piece of signal says

Each source is read on its own terms before any ranking. For each one, the log separates what it claims, what kind of evidence it is, and what it leaves out.

| # | Source | What it says | Type of evidence | What it doesn't tell us |
|---|---|---|---|---|
| M1 | Carla Reyes, Executive Director, Ridgeline Youth Soccer Club (email) | Her board wants every game streamed live, for grandparents and college scouts. Highlight reels are "a big part of why half our parents renewed." Renewal and signups open in six weeks. She is asking whether livestreaming is **on the roadmap**, not asking for it to ship in six weeks. She has raised it with sales twice. | One customer's request. It comes from our largest account, through its decision-maker. | How many Ridgeline families want live video vs. the board. Whether "watch the full game" would meet the need if it weren't live. Whether any other club has asked. |
| M2a | Parent survey, 210 parents across 40 clubs | 58% named "more editing controls (trim, add music)" as their single biggest ask. | What parents **say** they want. | Whether the question was leading. Why parents want it. |
| M2b | Usage data, all accounts, last 90 days | Share button used on 90% of weekly recaps sent. Reel Editor opened by 6% of parents. Fewer than 1% of those finished an edit, which is under 0.06% of all parents. | What parents **do**. | Whether the editor goes unused because nobody wants it, or because it is hard to use or hard to find. |
| M3 | Support tickets this week (5) | **3 of 5 are wrong-kid clips**, across 3 clubs and 3 sports (soccer, lacrosse, baseball). Every one is a similar-looking jersey number: 14 → 4, swapped digits, 1 → 11. One is from a Ridgeline parent. The other two: one request to change the app icon (unnamed all-sports league), and one note that the team logo watermark is sometimes missing when a reel is saved to a phone ("not urgent"). | Real failures reported by users. | How often mix-ups happen overall. Tickets undercount, because most upset parents don't file one. |
| M4 | Jamal Whitfield, VP of Sales, plus Sales Ops (Slack) | Ridgeline is worth $180k a season, our biggest club "by a wide margin," and the highest-risk renewal this quarter. Jamal asks if there is "any version we can commit to." Sales Ops says the answer needs to be concrete, not "we hear you." | Internal pressure tied to revenue. | Whether Carla would stay for something other than livestreaming. |
| M5 | Weekly Product Health dashboard | Reel Share Rate shows 92%, but it only counts reels a parent opened. About 30% of reels are never opened. The analytics team names two causes: notifications arriving late at night, and thumbnails showing the wrong kid (most often with similar jersey numbers). | Our own number, with a known blind spot. | How the 30% splits between the two causes. |

**Arithmetic check on M5:** if 70% of reels are opened and 92% of those are shared, then only about **64%** of all reels made (0.70 × 0.92) get shared. The dashboard shows 92%.

**Two things that look alike but aren't:**
- M2b's 90% is about the **team recap**. M5's 92% is about **personal reels**, and only the opened ones. They measure different things and shouldn't be read as backing each other up.
- The wrong-kid problem shows up in two places: in the tickets (M3), and as a named cause of unopened reels (M5). But M5's link is itself based on support tickets, so it is **not** a second, independent source. M5 tells us wrong-kid thumbnails are one of two likely reasons reels go unopened. It does not tell us how big a share that is.

### 1.2 What we still need to find out

None of these block the decision, but each one could change a detail of it.

| # | Question | Why it matters | Who can answer |
|---|---|---|---|
| 1 | How often does a clip go to the wrong kid, out of all clips sent? | Four reported mix-ups in one week is the minimum. Most upset parents never file a ticket. | Engineering / analytics. Item #1 will also measure this once it ships. |
| 2 | Does roster tagging already score how sure it is about each match? | If yes, item #1 is smaller. If not, the look-alike-number rule in the spec still works without it. | Engineering |
| 3 | How many highlight clips does a typical game produce? | Decides how much extra checking item #1 puts on coaches. | Engineering / analytics |
| 4 | Of the ~30% of reels never opened, how many are about late-night notifications vs. the wrong kid? | Tells us how much item #1 and item #4 can each win back. | Item #4 is designed to answer this. |
| 5 | Does Ridgeline's board need games **live**, or do grandparents and scouts mainly need to **see the full game**? | Decides whether full-game replay (item #3) meets the need. | Carla, through Jamal |
| 6 | Has any club besides Ridgeline asked for livestreaming? | One club asking vs. many is the line for revisiting it. | Sales |
| 7 | Is the Reel Editor unused because parents don't need it, or because it's hard to find or use? Did the survey wording push people toward "yes"? | Decides whether editing tools ever earn a build. | Item #5 is designed to answer this. |

### 1.3 Candidates on the table

Every item that came out of the signal, before ranking:

- Livestreaming every game (M1, M4)
- More editing controls: trim and add music (M2)
- Fixing wrong-kid clips from similar jersey numbers (M3, M5)
- Fixing the Reel Share Rate so it counts all reels, not just opened ones (M5)
- Sending notifications at a better time of day (M5)
- Missing watermark when saving to camera roll (M3)
- App icon for all-sports leagues (M3)

### 1.4 The ranking

| Rank | What we build | Why, and the evidence | Size |
|---|---|---|---|
| **1** | **Hold back a clip when the app isn't sure it has the right kid.** A coach confirms or fixes it before any family sees it. | Three of this week's five tickets are wrong-kid clips, from three clubs in three different sports (M3). Every one involves look-alike jersey numbers: 14 and 4, 1 and 11, swapped digits. That points to a flaw in how the app reads numbers, not one club's bad footage. A wrong-kid reel fails at the one job the product exists to do, and Carla says reels are why half her parents renewed (M1). One of the tickets came from a Ridgeline parent. | Medium. A defined piece of work the team can put a date on. |
| **2** | **Fix the share number so it counts every reel, not just opened ones.** Show it next to the old number. | The dashboard says 92% of reels are shared. Counted across every reel made, it's about 64% (M5). Without the honest number, we can't tell whether item #1 worked. | Small |
| **3** | **Full-game replay after each game.** Families, and anyone the club allows, can watch the whole game once it ends. | This is ranked for the Ridgeline renewal (M1, M4), not because of broad evidence from users. Only one club has asked. It earns a slot because coaches already upload the full game, so the footage already exists. It meets the part of Carla's ask we can deliver: grandparents and scouts can see the game. | Small to medium. **Engineering must size it before Sales names a date.** |
| **4** | **Test a better notification time on half the clubs.** | Late-night notifications are one of two named reasons reels go unopened (M5). The change is cheap, and splitting the clubs tells us how much of the 30% is about timing and how much is about the wrong kid (question 4). | Small |
| **5** | **Find out why parents don't use the Reel Editor.** This means interviews and a look at where parents drop off. We are not building new editing tools yet. | 58% of parents *say* they want more editing (M2a). But only 6% opened the editor, and fewer than 1% of those finished an edit (M2b). Meanwhile 90% of recaps get shared with no editing at all. We need to know whether the tool is unwanted or just hard to use before building more of it. | Small (research) |
| **6** | **Missing team logo when a reel is saved to a phone.** | One coach report, called "not urgent" (M3). It goes in the normal bug fixes, because shared reels carry the club's brand. | Small (bug fix) |

### 1.5 What we are not building next, and why

**Livestreaming.** This is the hardest no, so here is the full reasoning:
- One club is asking. No other club and no other material mentions it.
- It's a different job from what SidelineReel does. The product makes highlights after the game. Livestreaming means live video, which is a much bigger build.
- It could not ship in six weeks anyway. Promising it to save the renewal and then missing the date would cost more trust than an honest "not now."
- We are not ignoring the need behind it. Full-game replay (item #3) covers grandparents and scouts seeing the game, just not live.

**What would make us look again:** several other clubs ask for it, or Ridgeline tells us replay doesn't meet the need. We revisit after item #1 ships. Livestreaming is **not** on the roadmap. Sales should not describe it as planned.

**More editing tools (trim, add music).** What parents say (58%) and what they do (6% open the editor, under 1% finish) point in opposite directions. Item #5 finds out why. We decide on building after that.

**A new app icon.** One request from an unnamed account. We pass it to the design team as feedback. It isn't a product priority.

**Making the app better at reading jersey numbers.** This is next after item #1, not dropped. Item #1 comes first because it protects families right away and we can put a date on it. Accuracy work is harder to predict. Item #1 also helps it: every clip a coach fixes shows where the app misreads numbers.

### 1.6 What we tell Carla and Jamal

**To Jamal (before anyone talks to Carla):** livestreaming is not on this cycle's roadmap, and we shouldn't hint that it is. What we can commit to, concretely:
1. The mix-up a Ridgeline parent reported this week (a clip of #4 in #14's reel) is our top priority. Starting on a set date, a clip the app isn't sure about won't reach a family until a coach confirms it.
2. Full-game replay after every game, with the club choosing who can watch. Grandparents and scouts can see the whole game.

Neither date goes to Carla until engineering confirms it.

**Draft note for Jamal to adapt for Carla:**
> Carla, thank you for raising this twice. You shouldn't have had to. Live streaming isn't something we can commit to for this season, and I'd rather tell you that plainly than promise a date we'd miss. Here's what we can commit to. First, one of your parents reported a highlight of the wrong child this week. Fixing that is our top priority, and from [date] the app won't send a clip it isn't sure about until a coach confirms it. Second, from [date], every Ridgeline game will be available to watch in full after it ends, so grandparents and scouts can see the whole game. You'll control who has access. If your board needs something beyond that, I'd like to hear exactly what, so we can weigh it properly.

**If Ridgeline leaves anyway, was this still the right call?** Yes, for three reasons:
- **The alternative was a promise we couldn't keep.** Livestreaming couldn't ship in six weeks. Committing to it would have delayed losing the account, not prevented it, and cost trust when the date slipped.
- **We didn't ignore Ridgeline.** We offered the part of the request we can deliver, plus a fix for the problem their own parent reported.
- **The top pick protects every club, Ridgeline included.** Wrong-kid clips are showing up across three sports, and they break the one thing families pay for.

Losing $180k would hurt. But a good decision is judged on what we knew when we made it, not only on how it turned out.

---

## Task 2. The spec

**Feature:** Clip safety check. The app holds back clips it isn't sure about until a person confirms the right kid.

**Words used in this spec**
- **Held clip:** a highlight clip the app won't send to any family until a person decides who is in it.
- **Look-alike pair:** two kids on the **same roster** whose jersey numbers are easy to confuse (rule in 2.3).
- **Review list:** the list of held clips a club admin (or coach) works through.
- **Cutoff:** the time after which undecided clips are left out so the weekly send can go out on schedule.
- **Family-facing:** anything a parent sees: a personal reel, the weekly recap, a reel's thumbnail image, or a notification.

### 2.1 The outcome it is meant to produce

**No family receives a highlight of a different kid.** Reels and recaps still go out on time, and checking adds only a few minutes of work per game for the club.

How we'll know it worked:

| Measure | Starting point | Target |
|---|---|---|
| Wrong-kid mix-ups between look-alike numbers reaching a family | 4 reported this week (M3) | **Zero.** The rule holds every clip of a kid in a look-alike pair, so none should get through. |
| All wrong-kid reports (tickets + the new "Not my kid" button) per 1,000 clips sent | Measured in the first 2 weeks after launch | Down by half within 6 weeks of launch |
| Weekly recaps sent on schedule | Today's on-time rate | No drop |
| Held clips decided before the cutoff | n/a | 90% or more, per club |
| Admin time spent per game on the review list | n/a | Typically under 5 minutes |
| Share of reels opened, counted over **all** reels made (uses ranking item #2) | About 70% (M5) | Goes up. Read it alongside the notification-time test (item #4) so we don't give this feature credit for that one's gains. |

### 2.2 In scope / out of scope

**In scope**
1. Finding look-alike pairs on every roster, automatically, whenever a roster is created or changed.
2. Holding clips (rule in 2.3) so they never reach anything family-facing until a person decides.
3. A review list for the club admin: watch the clip, choose the right kid, or pass it to the coach.
4. A handoff to the head coach for clips the admin can't tell apart.
5. The cutoff: undecided clips are left out, and everything else sends on time.
6. A record of every decision (what the app guessed, what the person chose, who, when).
7. A **"Not my kid"** button on each clip in a parent's reel. It removes the clip from that reel and puts it on the admin's review list. This is the safety net for mix-ups the rule doesn't catch (see 2.5, failure 2).
8. New measures from 2.1 added to the weekly Product Health dashboard.

**Out of scope (this cycle)**
- Making the app better at reading jersey numbers. That is next on the roadmap and will use this feature's decision record.
- Recognizing kids by their faces. We will not use face recognition on minors.
- Detecting players from the other team who wear the same number. If this turns out to be common, the "Not my kid" button will show it (2.5).
- Letting admins edit the look-alike rule. In this version the rule is fixed; engineering can change it.
- Changing which moments count as highlights.
- Livestreaming, full-game replay, and editing tools. These are separate roadmap items.

### 2.3 Where a person stays in the loop

**The split:** the app decides which clips are at risk. A person decides who is actually in an at-risk clip. The app never sends an at-risk clip on its own, and a person never has to check a clip that isn't at risk.

**Which clips are held.** A clip is held if **either** is true:
- **A. Look-alike rule (always on).** The clip is tagged to a kid whose number forms a look-alike pair with a teammate's. Two numbers on the same roster are a look-alike pair if:
  - one becomes the other by adding or removing one digit (4 and 14, 1 and 11, 4 and 41, 3 and 30), **or**
  - they have the same two digits in reverse order (12 and 21).
- **B. Low how-sure score (only if one exists).** If roster tagging already gives each match a score for how sure it is (open question 2), a clip below the cutoff score is held even if its kid isn't in a look-alike pair. Engineering sets the starting cutoff score using last season's known mix-ups, and it is a setting, not a code change. If no score exists, this version ships with rule A only.

**The flow**
1. **Footage is processed.** Held clips go to the club admin's review list, grouped by game. Every other clip goes through as it does today.
2. **The admin is told once per game, not once per clip:** "6 clips from Saturday vs. Eastside need a quick check." A reminder goes out 4 hours before the cutoff if anything is still undecided. **No notice goes out between 9 PM and 7 AM** (club's local time). A notice that would land then waits until 7 AM. Late-night notifications are already one reason parents ignore reels (M5), and we shouldn't repeat that with admins.
3. **The admin decides each clip.** They see the clip, the kid the app tagged, and the look-alike teammate or teammates, each with name, number and roster photo if the club has one on file. The choices are:
   - **Confirm**: it is the kid the app tagged.
   - **Switch**: it is the look-alike teammate.
   - **Someone else**: pick any kid on the roster.
   - **Remove**: not a usable clip, so it goes to no one.
   - **Ask the coach**: one tap passes it to the head coach.
4. **The coach (only for clips passed to them)** gets the same choices, minus "Ask the coach."
5. **At the cutoff** (default: 2 hours before the weekly send; this and the reminder timing are settings), any clip still undecided is **left out**. Reels and the recap send on schedule without it.
6. **Late decisions** made after the cutoff add the clip to that kid's personal reel. They do not re-send the recap or trigger a new notification.

**Who reviews**
- **Club admin first.** Coaches are volunteers and already busy. The admin isn't asked to know every kid by sight, only to choose between two or three named teammates.
- **Coach second,** only for clips the admin passes on.
- **If a club has no admin,** the head coach gets the review list directly.
- Admins see only their own club's clips. Coaches see only their own team's.

### 2.4 Acceptance criteria someone could test

Each criterion can be checked by a tester with a test club, a roster and sample clips.

| # | Given | When | Then |
|---|---|---|---|
| AC1 | A roster with numbers 4, 7, 12, 14, 21, 30 | The roster is saved | Exactly two look-alike pairs are found: 4 & 14, and 12 & 21. Numbers 7 and 30 are not flagged. |
| AC2 | The roster above is changed so #3 joins | The roster is saved | A new pair, 3 & 30, is found without anyone doing anything else. |
| AC3 | A clip tagged to #14 (in a pair) | Footage finishes processing | The clip is on the admin's review list and in **no** family-facing place: not the reel, the recap, the thumbnail or any notification. |
| AC4 | A clip tagged to #7 (not in a pair) and, if scores exist, above the cutoff score | Footage finishes processing | The clip goes to #7's reel as it does today, and it never appears on any review list. |
| AC5 | A how-sure score exists, and a clip tagged to #7 scores below the cutoff score | Footage finishes processing | The clip is held, even though #7 isn't in a pair. |
| AC6 | A held clip tagged to #14 | The admin picks **Switch** to #4 | The clip appears in #4's reel only. It never appears in #14's reel, recap or notifications. |
| AC7 | A held clip | The admin picks **Remove** | The clip appears for no family. |
| AC8 | A held clip | The admin picks **Ask the coach** | The clip moves to the head coach's list and shows as "With coach" on the admin's list. The coach's choices don't include "Ask the coach." |
| AC9 | One clip still undecided at the cutoff | The weekly send runs | Everything else sends on time. The undecided clip appears nowhere family-facing. |
| AC10 | The clip from AC9 | It is confirmed after the cutoff | It is added to that kid's personal reel. The recap is not re-sent, and no new notification goes out. |
| AC11 | A kid whose only highlights this week are held | The thumbnail for their reel is chosen | The thumbnail never comes from a held or undecided clip. If no other clip is available, the reel waits until a clip is confirmed. |
| AC12 | A game with 6 held clips, processed at 9:30 PM Saturday | Processing finishes | The admin gets **one** notice for the game, not six, and it arrives at 7:00 AM, not overnight. If any clips are still undecided 4 hours before the cutoff, one reminder goes out. |
| AC13 | A club with no admin set up | A clip is held | It goes straight to the head coach's list. |
| AC14 | Any decision is made | The record is checked | It shows the clip, what the app tagged, the final choice, who decided, and when. |
| AC15 | A parent watching their kid's reel | They tap **Not my kid** on a clip | The clip disappears from that reel, appears on the admin's list marked "Reported by parent," and is counted in the wrong-kid measure. |
| AC16 | An admin at Club A | They open the review list | They see only Club A's clips. |

### 2.5 The top two ways this could fail once it ships, and what would catch each one

**Failure 1: Clubs don't keep up with the review list, so kids quietly lose highlights.**
The look-alike rule may hold more clips than expected (for example, #1 pairs with 10 to 19, 21, 31 and so on), or admins may ignore the list. Either way, the safe default leaves clips out. No wrong kid gets a clip, but some kids get thin reels, and "my kid had no highlights" becomes the new complaint.

*What catches it:*
- Dashboard: held clips per game, and the share decided before the cutoff, **per club**.
- Alert: any club under 90% decided before the cutoff for two weeks in a row goes to the customer success team to follow up.
- Watch: the share of clips held across all clubs. If it climbs above an agreed level, the rule is too broad, and we narrow it using the decision record (pairs that are almost always confirmed as tagged can be dropped).
- **Before launch:** engineering runs the rule against last season's rosters to see how many kids it flags (open question 3). If that number is too high, we revisit before shipping.

**Failure 2: Wrong-kid clips still get through, because the rule doesn't cover how they happen.**
The rule only covers look-alike numbers on the same roster. A mix-up could also come from an opposing player wearing the same number, a number hidden by an arm, or an admin picking the wrong kid. In those cases the clip was never held, or was confirmed wrongly.

*What catches it:*
- The **"Not my kid"** button. Every report is counted and sorted by cause on the review list ("Reported by parent").
- Support tickets tagged "wrong kid," reviewed weekly against the starting point of 4 this week.
- The decision record. If parent reports cluster on clips that weren't held, the rule is missing a pattern. That becomes the brief for the accuracy work that comes next on the roadmap.

---

## Task 3. Working prototype

**Working prototype:** https://claude.ai/artifact/GU93bgX3wqC4dVkdr32YTi
**Runnable file:** `sidelinereel-clip-check.html`. A single file that opens in any browser, with no install or sign-in.

### What it does

The prototype runs one week of a real club, Ridgeline U12 Girls, from the moment Saturday's footage is processed to the Monday after reels go out. The look-alike rule, the holding of clips, the handoff, the cutoff and the weekly send are all working logic, not mock screens.

**The core flow (three steps):**
1. **The app holds at-risk clips.** Saturday's 12 clips are checked against the roster. The rule finds two look-alike pairs (4 & 14, 12 & 21), so 6 clips are held and the other 6 go through on their own.
2. **A person decides.** The club admin sees each held clip with the two look-alike kids named side by side. They confirm, switch, pick someone else, remove the clip, or pass it to the coach. The coach only sees what the admin passed on.
3. **The week runs on time.** A clock button moves through the week. The admin's notice waits until 7 AM instead of arriving overnight, a reminder goes out at noon if clips are still open, undecided clips are left out at the 4 PM cutoff, and reels go out at 6 PM. The Family tab shows exactly what each family received.

**Cases built in to test the edges:**
- **38':** Maya's #14 is half hidden, so the app read it as #4. The fix is to switch it to Maya. This is the Ridgeline ticket from M3.
- **66':** an Eastside player wearing #14. The fix is to remove it.
- **79':** too dark to tell. The fix is to pass it to the coach, or leave it to see the cutoff work.
- **44':** an Eastside #7 the rule *can't* catch, because #7 has no look-alike on the roster. It reaches Chloe's family, and the **Not my kid** button catches it. This is failure 2 from the spec, shown on purpose.

**Behind the scenes tab:**
- **Live roster editing.** The look-alike pairs update as you edit. Adding #1 creates five new pairs, which shows failure 1, the rule being too broad.
- **Two settings.** One turns on how-sure scores. The other covers a club with no admin, so held clips go straight to the coach.
- **The week's measures,** the full decision record, and a table of every clip.
- **One button runs the spec's acceptance criteria** (AC1–AC16, plus a mixed safety run) against the prototype's logic. **All 17 pass.**

### How it was checked
- The acceptance checks were also run outside the page, against the same logic. As a test of the tests, the logic was broken on purpose twice. First, look-alike pairs were stopped from being found, and four checks failed. Second, held clips were allowed into reels, and four checks failed, including the safety run.
- The page was clicked through in a headless browser at desktop and phone widths, in light and dark mode. There were no script errors and no sideways scrolling on a 375px phone screen.

### What's simulated
- Video clips are drawings of a jersey, not real footage.
- Names, players and clips are made up.
- Notifications appear on the page; nothing is sent.
- The "how-sure" scores are sample values. Whether real ones exist is open question 2.

---

## Task 4. AI workflow note

I used Claude (Anthropic's AI assistant) as a working partner on all four tasks. It sorted the five materials into the evidence log, checked the share-rate arithmetic (92% of opened reels is about 64% of all reels), argued against each of my choices so I had to defend them, turned my decisions into spec wording and test cases, and built the prototype. I kept the calls themselves human: what to build first, saying no to livestreaming for now, having the club admin check clips instead of the coach, and how to answer "this is extra work for our customers." Two ideas came from the AI and I adopted them only after weighing them: offering Ridgeline full-game replay, and the "Not my kid" button. One thing it got wrong: its first spec draft sent admins a reminder at 4 AM, repeating the late-night problem that already leaves reels unopened (M5). That was caught while building the prototype, and the spec now holds all notices between 9 PM and 7 AM. It also caught a mistake of mine. I had first treated the dashboard's explanation for unopened reels as separate proof of the wrong-kid problem, but that explanation is based on the same support tickets, so the ranking now rests on the tickets alone.
