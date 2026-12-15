# Trackeat — design to code

Built from the Trackeat Figma design, starting with onboarding.
Only components from the Figma file are used (status bar, 6-segment
progress, liquid-glass back/Continue buttons, choice tiles, fields,
pace rows, insight note, target card, plan-at-a-glance rows), with the
file's own icons embedded.

## Run it

With the Express server in this repo:

```bash
npm install
npm start        # http://localhost:3000 (or $PORT)
```

Or open `index.html` directly in any browser — it's a single
self-contained file (HTML/CSS/JS), no build step. On phones it goes
full-bleed (no fake device frame/status bar), respects safe areas, and
the choice tiles stretch/shrink to fit the screen height instead of
scrolling.

## Done: welcome + onboarding flow (8 screens, as framed in Figma)

A welcome screen (mascot + hero illustration, "Get started") leads
into the 8 onboarding screens, each with its own spot illustration:

1. What's your gender?
2. Your physical stats (age / height / current weight)
3. Activity level
4. Your health goal
5. Dietary preferences
6. Food allergies ("Complete Setup")
7. Target weight & pace
8. Your recommended plan (daily kcal + protein/carbs/fat, computed
   from the answers with Mifflin–St Jeor × activity, adjusted by pace)

Notes vs. the Figma frames:
- The plan frame was personalised to the persona "Marcus"; the code
  uses a generic greeting and computes targets from the user's answers
  instead of the frame's fixed 1,800 kcal.
- Current weight is kept in sync between step 2 and step 7 (the frames
  showed 83 kg and 79.4 kg).
- "Start tracking" leads to the dashboard, which is built next.

## Next screens in the Figma file

Dashboard, meals, photo logging (capture / review / meal details /
scan failed), insights, manual logging (add food & search, food
details & portion, create custom food, no results), barcode scanner +
not found, water tracker, log weight, edit nutrition targets, settings,
meal reminders, help & support, forgot password / reset email sent.

Note: the Figma MCP Starter-plan call limit was reached on 2026-12-15
while reading frames; further design-context reads may need the limit
to reset or a plan upgrade. Frame metadata already saved locally
(`metadata.xml`) covers screen inventory and copy.

## Illustrations
Custom Trackeat illustrations (plate mascot, welcome hero, and a spot
illustration for every onboarding step) are embedded in `index.html`
as transparent WebP data URIs, so the page stays self-contained.
Processed files live in `assets/illustrations/`; the full
illustration list and prompts are in `illustrations.md`.
