# UI refresh: navy header, daily goal, category mastery bars

Date: 2026-12-08. Builds on PR #10 (phone layout), same branch `feat/mobile-responsive`.

## Goal

The app felt bare. Keep its classic Italian character but make it look finished and show progress, without making it busy. Approved direction: mockup "B · Navy header", plain background, one goal bar in the header, mastery inside the category buttons.

## 1. Look (all four modes)

- **Header**: full-width navy (`--navy`) band. Eyebrow "Lezioni 1–12 · A1" in gold (`#E9B26A`), title "Italiano con David" in Fraunces, cream. One small perforated stamp (✉) at the top right, cream with a rust frame, rotated 6°. The subtitle line and the old dashed "Posta Italiana" circle are removed.
- **Background**: plain cream (`--paper`). The graph-paper grid lines are removed.
- **Mode tabs**: replace the boxed toggle with text tabs on one line (Cards, Fill in, Learn, Verbs), muted grey, active tab navy with a 2.5px rust underline. Same four buttons and ids; only styling and labels change ("Flashcards" to "Cards", "Fill in Blank" to "Fill in", "Verb Mixer" to "Verbs").
- **Category buttons**: rounded rectangles (radius 10px) on a light card background, thin border; the selected one has a navy border, not a navy fill.
- **Card and quiz/learn panels**: cream-white fill, 1.5px navy border, 8px radius, soft shadow (`0 8px 20px rgba(31,58,82,.08)`) instead of the offset block shadow. The flashcard keeps a faint rust "ROMA" postmark circle at its top right.
- **Buttons**: primary (Next) solid navy; secondary (Prev, Shuffle, Check) navy outline; 8px radius.
- **Fonts and palette**: unchanged (Fraunces, Space Mono; navy, rust, ochre, sage, cream).
- **Phone rules from PR #10** stay: viewport tag, swipeable category row, 44px tap targets, 16px inputs, safe-area padding, flip fallback.

## 2. Today's goal (new)

- **Where**: inside the navy header, under the title: label "OGGI · today's goal", count "12 / 20", and a 7px bar, gold on a translucent cream track.
- **What counts**: one per card answered, in any mode:
  - Flashcards: a card flipped to its back (flipping back to the front does not count again; re-flipping the same card after moving away and back does).
  - Fill in: the first Check on a sentence (re-checking the same sentence does not count again).
  - Learn: answering a question (multiple choice or typed).
  - Verbs: the first Check on a prompt (re-checking the same prompt does not count again).
- **Target**: default 20. Tapping the goal row cycles 10 → 20 → 30 → 50 → 10.
- **Day boundary**: the device's local date (`YYYY-MM-DD`). A new date starts the count at 0.
- **Storage**: on the device in `localStorage` key `italian-daily-goal`, value `{ date, count, target, targetSetAt }`. If storage is unavailable the goal still works for the session.
- **Google account sync** (signed in): the goal is saved as a `dailyGoal` field in the same Firestore document as Learn mastery (`progress/{uid}`), on the same save path. Signed out: device only, as Learn progress already works.
  - On load, if the device and the account both have today's date, the higher count wins (no double counting; two devices on one day show the larger of the two, not the sum). A count with an earlier date is treated as 0.
  - Target: the one with the later `targetSetAt` wins.
  - Shared browser: the existing rule applies. A device goal left by a different, previously synced account is never merged into this account.
  - Resetting Learn progress clears mastery only and keeps `dailyGoal` (the cloud document is overwritten with just the goal instead of deleted).
- **Goal met**: when `count >= target` the bar turns sage green and the count reads "✓ fatto". Counting continues past the target.
- **No** streak, XP or levels.

## 3. Category mastery bars

- **Data**: existing Learn mastery, `learnMasteredSet` (indices into `DECK`). For a category, mastery = mastered cards with that `cat` ÷ all `DECK` cards with that `cat`. "All Grammar" = mastered ÷ `DECK.length`.
- **Where**: the category buttons in Flashcards (`#filters`) and Learn (`#learnFilters`). Each button shows its name, a percentage on the right, and a 3px bar beneath.
- **Colour**: rust below 34%, ochre below 67%, sage from 67%.
- **Refresh**: re-render the bars whenever mastery changes (a card mastered, progress loaded or reset, sign-in/out).
- **Not shown** on Fill in or Verbs filters: their items are not Learn cards and have no mastery.

## Out of scope

- Summing daily counts across devices (needs a per-device count).
- Streaks, XP, levels, a separate progress screen.
- New card content for lessons 9–12.

## Verification

- WebKit (Playwright) at 390px, 320px and 1280px: all four modes, both card faces, goal met and not met; no horizontal overflow.
- Seed `italian-learn-progress` with known mastered cards and check each category percentage by hand for two categories and for All.
- Goal count: one flip, one Fill-in Check, one Learn answer and one Verbs Check each add exactly 1; changing `date` in storage to yesterday resets to 0; tapping the goal cycles the target.
