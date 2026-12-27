---
name: AgriLens Triage
description: "A plant-health triage bulletin: possible causes ranked in three plain words on solid colour rows, never percentages, with one cobalt and a yellow kept for the reporting notice."
---

<!-- SEED: proposed to the owner before implementation and not yet locked; re-run /impeccable document once there's code to capture the actual tokens and components. -->

# Design System: AgriLens

## Overview

**Creative North Star: "A forecast, not a diagnosis"**

AgriLens reads a photo of a sick tomato leaf the way a forecaster reads the sky. It says what is most likely, what is possible and what is unlikely. It says so in words, it changes its mind in view when a new observation arrives, it puts a warning ahead of everything else, and it publishes how often it was right. The interface borrows that grammar from forecasting and nothing else: band words, a dated bulletin, observations, a warning, a public record. It borrows no weather picture, symbol, map or bureau colour. The grammar is borrowed and the meaning is not: the app sorts what one photo shows now, and it predicts nothing about next week.

**The name.** The system is called "AgriLens Triage", because the product sorts what a photo shows and says where to take it next. "Forecast" is the name of this visual direction only. An outside review judged "Forecast" misleading as the product's name, since the word suggests weather or prediction over time. The owner has confirmed neither name.

The material is a printed bulletin. Colour arrives as whole flat fields at full strength. One serif family does every job. Corners are square. Nothing is separated by a line or lifted by a shadow: a step in tone does that work. The ranked list is the page's colour. Colour says which cause leads right now and nothing else. Whether the app has settled is said in words, on a status line above the list.

The scene that sets the rest: a gardener at midday in a vegetable bed, phone in one hand and a leaf in the other, glare on the screen. That forces a light ground, ink text, 16px or more for anything a person acts on, tap fields a thumb cannot miss and controls that stand clear of what they sit on. The person's own photograph, or a credited real one, is always the largest picture on a screen that has one. Motion is close to absent. The system has one authored moment: when a reply changes the ranking, the rows travel to their new places, and each moved row keeps the words "was 1st" or "was 3rd" until the next step. Nothing else moves for effect, and nothing is ever animated to look like thinking.

**Status.** This file is a seed, written from rendered sketches before any code exists. The owner has seen two rendered directions, this one and an alternative called The Key, and has chosen neither. No rule below is confirmed by the owner. Treat the file as the proposal the first slice is built against, and ask the owner before treating any of it as settled. Tools that read a `DESIGN.md` as a locked system should not do so here. The sketches are in `docs/design-sketches/` and their source is in `.impeccable/mocks/decision/`. The first surface's composition lives in its surface brief, not here.

The sketches were drawn before several of the rules below were written, and they break some of them: separators between rows, row heights, the height of answer choices, link underlines and where the "Recorded run" label sits. They show a direction and are not a reference for components. They are redrawn once a direction is chosen.

**Key Characteristics:**

- Band words, never percentages.
- One cobalt with two jobs. One yellow with one.
- Three reporting states, named, and never mixed.
- Status in words. Colour never says the app has settled.
- Solid fields of colour. No lines, shadows, gradients or rounded corners.
- One serif family, upright headings, lining tabular figures.
- The photograph is the largest picture.
- Every source, rule and figure carries the date it was last checked.
- One authored motion, with a still equivalent that reads the same.

**Not settled yet:**

- The direction itself, which is the owner's to lock.
- The name. "AgriLens Triage" and "Forecast" are both proposals.
- The status line and the two-tone focus ring are specified below and not yet drawn.
- The fallback font stack, the rail's form on a phone, the consultation screen's wide layout, the drawn states of each control and the landing page's transfer budget. Each is marked where it appears below.
- Paper has three meanings: a "Possible" row, an opened detail panel and a publisher's words. One of them may need its own tone.
- "Unlikely" rows stand only 1.11 to 1 from the ground. They rely on their words and their arrow. Untested in sunlight.
- Band words at 16px or at 18px. Untested outdoors.
- The chosen-answer state, the full set of states for each control, and every motion value below are specified and not yet drawn or built.
- The record of a run is sketched at 1440px only. The scorecard is not sketched.
- The sketches link their font and photographs from other hosts. The product serves both itself.

## Colors

Cool grey, ink and paper, with one cobalt at full strength and a yellow that stays out of sight until something must be reported. Values come from the sketches; contrast figures were measured from those values.

### Primary

- **Bulletin Cobalt** (#1f2de6 / oklch(45.5% 0.265 267)): the fill of the "Most likely" row and of the one primary action on a screen. Text on it is Paper, at 8.15 to 1.

### Secondary

- **Notice Yellow** (#ffd400 / oklch(88.1% 0.181 94)): the field of the reporting notice and nothing else. Text on it is Ink, at 13.67 to 1. It stands only 1.25 to 1 from the ground, so the notice never relies on its colour: it leads the screen and opens with its own heading.

### Neutral

- **Ground** (#eef0f3 / oklch(95.4% 0.005 258)): the page behind everything.
- **Step** (#e2e5ea / oklch(92.1% 0.008 261)): "Unlikely" rows and quiet fields, one tone down from the ground.
- **Paper** (#ffffff): "Possible" rows, the panel that opens under a row, and a publisher's own words.
- **Ink** (#0b0c0e / oklch(15.4% 0.005 264)): all running text (17.14 to 1 on Ground, 15.50 on Step, 19.57 on Paper), answer choices on a light ground, the hotline block and one tone of the focus ring.
- **Note Grey** (#5d6470 / oklch(50.1% 0.021 261)): credits and side notes only, at 5.22 to 1 on Ground, 4.72 on Step and 5.96 on Paper. Never on Yellow, Cobalt, Board or Ink.
- **Board** (#1c1f25 / oklch(23.9% 0.012 264)): the dark field on pages that persuade, one tone off Ink. Paper text on it stands at 16.51 to 1.

### Named Rules

**The Two Jobs Rule.** Cobalt marks the cause that is most likely right now, and the one primary action on a screen. It is never an answer choice, a link, a focus ring, a chart colour or decoration. It marks the leader at every step, before the app has settled as well as after, and a tie leaves no cobalt row.

**The Reserved Yellow Rule.** Yellow appears only on a reporting notice. A screen with nothing to report has no yellow on it. The fixed line about reportable diseases is not a notice and is never yellow.

**The Permitted Pairs Rule.** Text and marks use only these pairs. On Ground, Step, Paper and Yellow: Ink. On Cobalt, Board and Ink: Paper. Note Grey sits on Ground, Step and Paper only. The pairs left out fail and are not used: Ink on Board is 1.19 to 1, Ink on Cobalt 2.40, Paper on Step 1.26, Paper on Ground 1.14, Note Grey on Board 2.77 and Note Grey on Yellow 4.16. A link is underlined in the text colour of its field: Ink on a light field, Paper on Cobalt, Board or Ink.

**The Band Word Rule.** A band is always written as its word: "Most likely", "Possible" or "Unlikely". The three fills are flat steps, cobalt, paper and step grey, never tints of one colour. Colour alone never carries a band.

**The Sunlight Rule.** Anything a person taps is marked by something that stands at least 3 to 1 from what it sits on: an ink field, an underline, or the arrow at the end of a row. A tone step separates surfaces a person reads. It never marks a control a person has to find, because Paper on Ground is 1.14 to 1 and Step on Ground is 1.11 to 1.

## Typography

**Display Font:** Literata (with serif)
**Body Font:** Literata (with serif)

**Character:** One reading face at every size, sturdy enough for 16px in glare and plain enough to carry a 64px headline without ornament. The page gets its voice from size and weight, never from a second typeface.

Literata is a variable face with an optical-size axis from 7 to 72 and weights 400, 500 and 600. The italic is loaded at 400 for emphasis inside running text only. The product serves a Latin subset from its own host. The fallback stack and the font's weight against the landing page's transfer budget are [to be resolved during implementation].

### Hierarchy

- **Display** (500, clamp(2rem, 1.3rem + 3.2vw, 4rem), line-height 1.05, tracking -0.02em): the one headline of a page. Upright, sentence case, two lines at most at the default text size.
- **Headline** (500, clamp(1.25rem, 1.1rem + 0.7vw, 1.625rem), line-height 1.25): the question being asked, and the statement that opens a section.
- **Title** (500, 1.5rem, line-height 1.1, tracking -0.02em): the name of the cause on the leading row.
- **Body** (400, clamp(1.125rem, 1.05rem + 0.3vw, 1.3125rem), line-height 1.6): running text, in a measure of about 60 characters at the default text size.
- **Label** (500 to 600, 1rem to 1.25rem, no tracking, sentence case): row text, band words, answer choices and actions. Answer choices sit at 1.25rem. Credits and side notes use 0.8125rem to 0.875rem at 400 and never go smaller.

### Named Rules

**The One Family Rule.** Literata does every job, including the record of a run. No second face and no monospace. Ranks, counts and dates use lining tabular figures so they line up down a column.

**The Upright Heading Rule.** A heading is upright, in one colour and in sentence case. No italic word, no accent word, no capitals, no letter-spaced label and no small label sitting above it.

## Layout

On a wide screen one fixed vertical axis runs through every section of a page, at 42% of the width in the sketches. Headings and side notes sit to its left and the working content to its right, so the eye learns one edge and keeps it. The two outer margins are equal (32px wide, 16px on a phone). Sections stand well apart (160px wide, 88px on a phone), and every gap inside a section is clearly smaller. Spacing steps are multiples of 4px.

Below 900px the axis folds away and the page becomes one column. The phone is the first composition, not a squeezed desktop: ranked rows run edge to edge, the question follows the ranking, and the answer choices sit in a row of three within reach of a thumb. Screens that people work in are a single column no wider than 480px in the sketches; how the consultation screen uses a wide window is [to be resolved during implementation].

Ranked rows are solid bands stacked with 4px of ground between them. A row is at least 48px tall, the leading row is taller, an answer choice is 64px tall, and no tap target is under 44px. Screens are checked at 320, 375, 414, 768 and 1440px before they are called done, and again at 320px with text enlarged to 200%.

### Named Rules

**The Rail Rule.** On the record of a run, one rail at a fixed position carries the steps as equal frames, and causes that were ruled out stay on screen. The rail's form on a phone is [to be resolved during implementation].

**The Reflow Rule.** At 320px wide, and with text enlarged to 200%, every screen is one column with no sideways scrolling, and no text is clipped, overlapped or cut short with an ellipsis. A limit stated in lines or characters holds at the default text size, at the five checked widths. A person's own text size always wins over it.

**The Status Line Rule.** One line above the ranked list says in words where the consultation stands: "Still asking", "Needs another photo", "Answer" or "Could not settle". It is Ink text on the page's own field, on every screen that shows a ranking, and it is the only thing that says whether the app has settled. The exact words are proposals.

**The Fold-flat Rule.** On a phone, each lower-ranked cause folds to a compact row that keeps its band fill and opens in place. The row wraps when it needs to. What it keeps, in order: the band word and the name, always; then the rank; then the latest change ("was 2nd"). The line of reason moves to the back of the row first.

**The Two-sides Rule.** Each cause has a front and a back. The front is its rank, its name, its band word and one line of reason. No back opens by itself: a result arrives with every row showing its front, so the whole ranking and what changed can be read before any source is opened, and the control for reporting something unusual stays in view while a back is open. The back is reached by one action and is always a Paper panel under the row, whatever the row's band. For the cause that leads an Answer, the back is the publisher's own words, with the publisher's credit and the date last checked. For every other row, and for every row before an Answer, the back is the row's reason in full: what moved it and why. A source's words never sit under a cause the app has not answered with.

**The Three States Rule.** Every screen is in one of three reporting states, worked out before anything else is decided.

- **Report.** Something should be reported. The screen leads with the yellow notice, in the authority's own words, and with what the photo shows. It carries no rank and no band word, and it says so in one line. One notice names every reason that applies.
- **Notice with result.** A notice applies and a referral does not. The same yellow block sits above the status line and the list, and the list stays below it.
- **Ordinary.** Nothing to report. The screen has no yellow on it.

Report wins over notice with result, and both win over ordinary. A question, a request for another photo, a refusal and a failure message carry their state's notice, just as a result does. In every state the screen also carries the fixed line about reportable diseases, in Ink on the page's own field, and a control for reporting something unusual. Which condition falls in which state is decided by the reporting rules, not by this file.

## Elevation & Depth

The system is flat. No surface casts a shadow at rest, nothing glows and nothing is glass. Depth is a step in tone: Step under Paper, Ground under both, Board or Ink where a page turns dark. Where text must sit on a photograph, it sits on a flat dark field over part of the picture (rgb(11 12 14 / 0.74) in the sketches), never on a gradient. If something has to float above a screen, such as a dialog, it uses the same flat field behind it; whether it takes a shadow is [to be resolved during implementation], and the default is none.

### Named Rules

**The Tone Step Rule.** Two surfaces are told apart by a step in tone and by the ground between them. No line, outlined box, shadow or gradient is drawn to separate them.

## Shapes

Every field, row, button and photograph has square corners (0px radius). There are no pills, chips, badges or outlined boxes. The only marks that are not rectangles are small and drawn as plain strokes: the arrow at the end of a row (14px, 1.75 stroke), the check on a chosen answer, and the dot that pins a note to a spot on a photograph. Photographs are cropped to the slot and never masked into a shape, framed in drawn device chrome or tinted.

## Do's and Don'ts

These guardrails come with the proposed direction. None is confirmed by the owner yet.

### Do:

- **Do** write every band as its word, on every row, at 16px or larger.
- **Do** keep cobalt to its two jobs and yellow to its one.
- **Do** make an answer choice a neutral field, all choices alike: on the grey ground that is Ink with Paper text. On Board it is Paper with Ink text. The chosen answer keeps its fill and gains a check, and the others step back to Step. A choice that has stepped back is no longer a control and is not styled as one.
- **Do** keep the photograph the largest picture on any screen that has one, with its credit and licence in words nearby. When a credit's title names the condition, the title is held back until the result, and the creator and the licence show from the start.
- **Do** show the date last checked beside every source, rule and figure.
- **Do** follow The Wake Rule: after a re-order, each moved row shows its previous rank ("was 1st") until the next step, so the change reads with motion switched off. A row whose band changes without a move shows its previous band ("was possible"). The result screen shows each row's place after the photo alone, so the whole change can be read at the end. The two are worded differently so they cannot be confused: the latest change reads "was 2nd", and the starting place reads "after the photo: 2nd".
- **Do** show only runs the rules can produce. Under the declared weights one reply cannot both reverse the order and settle it, so a run that overturns the photo shows at least two replies (design document, section 7.6). The first sketches broke this and were redrawn.
- **Do** keep "Recorded run" in the masthead of every screen that replays a stored run, in words, for as long as the screen is open. A real recording also shows its date, the version that produced it and a way to open its record. A made-up sample never carries those words: it reads "Sample, not a recording", beside the interaction itself.
- **Do** draw the focus ring at once and never animate it. It sits 2px clear of the control and has two tones, 2px of Ink and then 2px of Paper, so one of the two stands at 8 to 1 or better against every field in the system: Ink on Ground, Step, Paper and Yellow, Paper on Cobalt, Board and Ink.
- **Do** move the ranked rows as one event when a reply changes their order: transform only, about 240ms, cubic-bezier(0.77, 0, 0.175, 1), with each row taking its new fill on arrival. Press feedback is a scale to 0.97 over about 120ms with cubic-bezier(0.23, 1, 0.32, 1). A panel opening under a row fades in over about 160ms and never animates its height.
- **Do** honour reduced motion: no travel and no scale, opacity only, 150ms or less.
- **Do** give every control its full set of states before it ships: rest, hover, focus, pressed, disabled, loading, error and done. Hover styles apply only where a pointer can hover.
- **Do** show a figure on the scorecard as a count with its total, "41 of 60", before any rate, and compare ranked results as horizontal bars sorted from the top, each labelled in words, with a table beside them.

### Don't:

- **Don't** show a percentage, a probability, a score bar or a meter on the landing page, the consultation screen or the record of a run.
- **Don't** rank causes on a screen in the report state. In the notice-with-result state the list stays, under the notice.
- **Don't** rely on a row's colour to say the app has settled. Cobalt marks the current leader at every step.
- **Don't** use cobalt for an answer choice, a link, a focus ring, a chart or decoration. Links are underlined in the text colour of their field.
- **Don't** draw a connector, a ribbon or a bar whose width or length could be read as a measured amount, unless it is one.
- **Don't** draw lines, outlined boxes, shadows at rest, gradients, glass panels or rounded corners.
- **Don't** use a weather symbol, a map, a bureau's name or palette, a crest, a seal or hazard stripes. Nothing on any screen imitates an official mark.
- **Don't** stand an icon, an emoji, an illustration or a stock picture in for a plant, and don't put a place name beside a photograph that was not taken there.
- **Don't** animate anything to look like thinking: no typing dots, no spinner over recorded data and no staged delay. A live run shows the names of its real steps as they arrive.
- **Don't** set a heading in italic, capitals or two colours, number sections for decoration, or run a heading past two lines at the default text size.
- **Don't** use Note Grey for anything a person needs in order to act.
- **Don't** add a second typeface or a monospace, on any screen.
- **Don't** show an invented number, quote, logo or testimonial. A figure that has not been measured reads "not measured yet".
- **Don't** load fonts, photographs or scripts from a third-party host in the product. One exception is proposed: a bot challenge from an outside provider, loaded only on the screen that opens the own-photo lane. It never loads on the landing page or on a recorded case, and the privacy note names it.
