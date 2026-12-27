# AgriLens rebuild

This branch is a rebuild of AgriLens from a clean start. It is at the design stage, so nothing here runs yet. The other branches hold the earlier version.

The aim is a plant-health triage tool for home gardeners. You photograph a sick leaf. The tool ranks the likely causes in plain words, asks a question when one would narrow them down, shows what a named source says, and says when a problem should be reported.

## What is here

- `DESIGN.md` is the proposed interface design system: colour, type, components and rules. It is not final. In places it refers to a longer engineering design document, which is not in this branch yet.
- `docs/design-sketches/` holds static sketches of two visual directions. They use sample content and are not a working product. Photo credits are in `docs/design-sketches/CREDITS.md`.
- `.impeccable/mocks/decision/` holds the HTML pages the sketches were rendered from.

## About the sketches

The sketches were drawn before some of the rules in `DESIGN.md` were written, and they break a few of them. Two things in particular are out of date. They label made-up sample content "Recorded run", and the rules now keep that label for real recordings. Their headline says the tool asks before it answers, when some runs answer or refer without asking. They show a visual direction and will be redrawn once one is chosen.

## Credit

The earlier version of AgriLens was based on [LensFleur-Flora.AI](https://github.com/diksha-ashkid/LensFleur-Flora.AI) by diksha-ashkid, released under the MIT licence.
