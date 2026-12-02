---
title: Quick test: does your page survive a forced colour change?
description: A five-minute check with forced-colours emulation, the four places colour carries meaning, and the smallest fix for each.
category: Quick tip
author: Owen Zhang
date: 2026-12-04
---

Quick test: does your page survive a forced colour change?

Some visitors browse with high contrast mode, forced dark mode, or a browser extension that flips colours. Windows High Contrast Mode replaces author colours outright. Forced dark mode in Chrome and Edge rewrites light backgrounds. If a page depends on its own palette to stay readable, it can fall apart in an environment you never see while testing.

This is a five-minute check you can run on any page, followed by what usually breaks and the smallest fix for each. It sits in the "Quick tests" family: short, no tooling required, and useful before a page ships.

What you need: the page, a browser with a forced-colours mode or a contrast extension, and five minutes.

Step 1: turn the colours off, not down

In Chrome or Edge, open DevTools, then Rendering, then "Emulate CSS media feature forced-colors". On Windows, turn on High Contrast Mode and reload. On a Mac, use a contrast extension that overrides author colours.

Ask one question: is anything now invisible, or unreadable? Missing text, a button that vanished into its background, an icon that turned into a blank square — each of these is the page leaning on colour alone.

Step 2: check the four places colour usually carries meaning

Links inside paragraphs. If a link is distinguished from body text only by hue, it disappears when hue is removed. Browsers solve this with an underline; authors often remove it. Keep the underline, or add a non-colour cue such as bold weight or a visible border on hover and focus.

Form field borders. A one-pixel grey border on a white field is a common default, and high contrast mode may drop the field's fill, leaving a white box on white. Give inputs a visible border that survives, and never rely on a placeholder as a label.

Focus indicators. Tab through the page. If you cannot see where focus is after the colours change, the outline was probably removed in CSS. Restore a visible focus style, and test it in the forced mode, not only in the default theme.

Charts and status. A green dot and a red dot for pass and fail stop working when both become the same tone. Add a shape, a pattern, or a text label. The same applies to form errors: an error shown only as a red border is invisible to some visitors.

Step 3: check images that carry text

A screenshot of a pricing table or a chart embedded as a PNG does not change when the page is inverted. On a dark background it may turn into a bright rectangle, or lose contrast entirely. The fix is either a text alternative that carries the same information, or a version of the image that works in both themes.

Step 4: check that overrides are allowed

Some styles are deliberately set so that a reader's own colours win: `forced-color-adjust: auto` is the default, and removing it is usually a mistake. If a component sets `forced-color-adjust: none` to preserve a brand colour, confirm the result is still readable — the property exists for a reason, but it turns off the safety net.

Step 5: write down what you tested

A one-line note in the pull request — "checked with forced-colors emulation, fixed two invisible focus rings" — is worth more than a promise to test later. It also tells the next person which environments are covered.

Why this matters more than it used to

Colour contrast is covered by WCAG success criterion 1.4.3 for text and 1.4.11 for non-text elements, and forced-colours support is described in the CSS Color Adjust specification. Neither requires your page to be beautiful in every mode; both require that information still be available.

The failure this test catches is not a contrast ratio. It is a page that assumed its own palette would survive, and did not ask what happens when the reader's palette wins.

If you only do one step, do step 2. Links, field borders, focus rings and status colours carry almost all of the meaning that vanishes, and each has a fix that costs a line or two of CSS.
