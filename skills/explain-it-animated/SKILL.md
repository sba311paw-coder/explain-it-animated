---
name: explain-it-animated
description: Builds one self-contained, offline HTML page that explains any concept (science, maths, computing, economics, how a machine or a living thing works) with a simple interactive animation, a step-by-step tour that can zoom from everyday size down into the tiny parts that do the work, and a switch for four levels (young learners, middle school, high school, undergrad) that all sit on one scientifically true model. Use this skill whenever the user asks to explain, teach, animate, visualize or simulate how something works, says "explain X animated" or "show me how X works", wants an interactive lesson or explorable explainer, or names an age, grade or school level ("for middle school", "for my 8-year-old"), even if they never say page, HTML or this skill's name. Prefer it to a ready-made built-in animation when the user wants a level switch, a page to keep, share or host, or a topic no ready-made animation covers. Not for videos (Manim or film tools) or a static diagram inside a document.
---

# Explain it animated

You make one web page that teaches one concept by letting the learner play with it. The same page serves a 7-year-old and a university student: a level switch changes the words, the maths, the number of controls and the depth, while the picture and the science underneath stay the same.

Two ideas carry the whole skill:

- **One true model, four views.** Build the real science once, at the deepest level, then make each level a view of it. The hard part (animation and correctness) is built once, every level stays correct, and the young-learner view is a simplification of the truth, never a different story.
- **Correct before pretty.** A beautiful page that teaches something false does harm. Every number on screen comes from the model, and the science check (below) runs before you hand anything over.

## Inputs

- **Concept** (needed): what to explain, e.g. "pendulum", "how a computer works", "photosynthesis", "compound interest".
- **Level** (optional): young learners, middle school, high school, undergrad, or "all four" (the default). With one level named, build all four anyway and open the page at that level, because the switch costs little and the learner may need a step up or down. Hide the switch only if they ask for one level alone.

If the concept is too broad to draw one picture of ("science", "the body"), pick the most teachable core, say which in one line, and carry on. Ask only when two readings would give completely different pages.

## Workflow

### 1. Pick the shape of the concept

Most concepts fit one of four shapes. The shape decides what "the true model" is and which animation fits.

| Shape | Examples | True model | Animation |
| --- | --- | --- | --- |
| Simulation | pendulum, orbits, waves, diffusion, predator and prey | real equations, stepped in time (RK4 or another stable method, small steps) | live motion with sliders for the real parameters |
| Process tour | how a computer works, digestion, how a bill becomes law, DNA to protein | an ordered trace of real events, each changing a small state | Step / Play / Back through the trace, with a moving token |
| Structure map | parts of a cell, layers of the Earth, the internet's layers | parts, what each does, how they connect | a clickable map; click a part for one sentence at the current level |
| Maths or data | functions, probability, compound interest, sorting | the formula or algorithm, computed live | drag or slide inputs, see the result and a graph update |

A page can mix shapes (a process tour with a clickable parts map), but one shape leads.

**Zoom ladder.** Many concepts happen at a size nobody can see (photosynthesis in chloroplasts, a computer in transistors, breathing in air sacs). Give those a ladder of sizes, each rung a picture of its own: leaf, leaf cells, chloroplast, thylakoid membrane, photosystem. A zoom shows the rung above as a small picture with a box round the part being entered and dashed lines from that box to the big picture, so the learner always knows where they are. Each rung carries a rough size ("a chloroplast is about 5 micrometres long, rough"). Higher levels go further down the ladder; the young-learner view stops at the first rung that shows the "doer" (cells with green parts), and every level starts from the size the learner knows.

### 2. Write the true model first

Before any HTML, write short working notes (not on the page) at undergrad depth:

- the state (what changes: angle and speed, register values and memory, amounts of money);
- the rules (equations, the order of events, the formula);
- real numbers with units, and where they come from;
- every simplification, named ("toy computer with 8 memory cells", "no air resistance").

Facts that change over time, or that you are not sure of, get looked up when you have a search tool; otherwise label them "rough" on the page. Generate the process trace or the simulation from code (a function of the inputs), never as hand-typed frames, so that every level and every control setting reads from the same source.

### 3. Plan the four views

Use this table to decide what each level shows. Write all per-level text in one object (see the skeleton) so the levels are easy to compare and keep in step.

| | Young learners (about 5 to 10) | Middle school (about 11 to 14) | High school (about 14 to 18) | Undergrad |
| --- | --- | --- | --- | --- |
| Words | short words, a little story, everyday things | everyday words, each new word explained before it is used | proper science terms | technical terms, used freely |
| Maths | none, only counting (dots, whole numbers) | simple numbers with units | formulas with symbols | equations, approximations and their error |
| Controls | 1 or 2 big, simple ones | about 3 | about 4, plus a compare | all controls plus extra views (graphs, gate-level, phase plots) |
| Depth | what happens | what happens and a simple why | why, with the formula and where it stops working | how it really works, edge cases, where the simple model breaks |
| Steps (tours) | 3 big steps | about 5 | every real step | every step plus the hidden detail |
| Zoom depth | everyday size plus one rung in | down to the part that does the work | one rung more, with the two halves of the process | molecules and machinery |

The test for a young-learner sentence: it must still be true. "The brain of the computer" is fine as a named comparison; "the ball swings forever" is false (it slows down) unless the page says there's no friction.

### 4. Build the page

Follow the page rules below and start from the skeleton. Keep it one file.

### 5. Run the science check

Go through the checklist below and fix what fails. Do this before showing the page, every time.

### 6. Test it like a learner

Give the page a small `selfCheck()` that runs the model against known answers (every input pair for a small toy, or a few settings for a simulation) and logs one pass or fail line to the console; it costs a few lines and catches a broken model before anyone sees it.

If you have a browser tool, open the page and check: no console errors; each of the four levels by clicking the switch and by its link (#young-learners etc.); every control at its minimum and maximum (no NaN, no blank picture, nothing off the edge); a phone width of about 380 px; and with reduced motion on, nothing moves by itself. Without a browser (cloud containers often have none), run the page in Node with jsdom: give it `matchMedia` and `TextEncoder`, collect console errors, click through every step of every level (by Next, by the step bar, by the "Your turn" tap and by the recap cards) and every control at its minimum and maximum, and scan the visible text (not the script) for `undefined`, `NaN`, `null` or `[object`. Then re-read each level's text against what the picture does at that step. jsdom does not draw, so say in your report that the look itself (overlaps, spacing, phone width) was not seen.

### 7. Deliver

Save the page as `<concept-in-kebab-case>.html` where the user keeps their work. If a tool to publish a private page is available, publish it and give the link. Report in a few lines (see "Report").

## Page rules

### Self-contained and free

- One HTML file with inline CSS and JavaScript. No external scripts, fonts, images, CDNs, API keys or AI calls, so it opens offline, costs nothing to run, and can be shared or hosted anywhere. Use system fonts (`system-ui`) and draw pictures with canvas or inline SVG.
- No tracking, no storage of anything personal. The URL hash may hold the level.

### Layout

- Top: a plain title naming the concept ("How a pendulum swings"), a one- or two-sentence lead that changes with the level, then the level switch labelled "Who is this for?".
- Main area: the picture large on the left (or top on phones), with the readout and controls beside it. Below: a "say" line that reacts to what the learner just did, then 3 or 4 short fact cards for the level, then a small footer (formula at high school and undergrad, simplifications named).
- Text sits right next to the picture it explains, never far away.

### The level switch

- Four buttons: Young learners, Middle school, High school, Undergrad. Open at middle school unless a level was asked for.
- Each level has a link: `#young-learners`, `#middle-school`, `#high-school`, `#undergrad`. Read the hash on load and update it with `history.replaceState` on a switch.
- Switching level changes text, controls and extra views, but keeps the learner's place where it still makes sense (same inputs). In a tour, keep the step only when both levels use the same step list; when the steps are grouped differently (3 steps for young learners, 17 for undergrad), start the tour again rather than land on a step that means something else. If a level allows a smaller range (young learners add 1 to 5), bring the inputs back into that range. Reset controls that the new level hides to their default, so a hidden slider can't leave the picture in a state the learner can't see or undo.
- Hide and show parts with a `data-lv="m h u"` attribute listing the levels that see them.

### Animation and controls

- Simulations run live; tours move only when the learner presses Step or Play. Always give Pause (or Back) and a way to start again.
- One new thing at a time: in a tour, each step moves one token or changes one part, and the active part is highlighted while the old ones calm down.
- Labels sit beside what they name (above a flat arrow, right of an upright one), never crossed by a line. All arrowheads one size. Every arrow that means a choice carries a label.
- When a picture has several parts to name, use numbered callouts: a small numbered circle on the part (with a short leader line if the part is tiny) and a numbered key in HTML right under the picture. At most 3 callouts per step. The key stays readable on a phone, where words inside a shrunken picture would not.
- Controls change the real model parameters, with units shown from middle school up. Young learners get words instead of numbers ("long string", "the Moon").
- Respect `prefers-reduced-motion`: start paused, and in tours jump instead of gliding.
- In a tour, build the steps from the model as a list of events (the trace), and let each level group those events into its own steps. Back rebuilds the state by replaying the model up to the step before, so Back can never show a state the model would not reach. Pressing Step during a glide finishes the glide at once.
- Tour controls: Back, Play/Pause and Next, then a segmented step bar (one segment per step of the current level, each a button that jumps there). Under the picture, one caption line per step that says exactly what the picture shows now; it is the narration.
- Give each tour one "Your turn" step: the learner taps or drags something to make the next thing happen (tap the chloroplast to zoom in; drag the sun onto the leaf). Say what to do in the caption, accept keyboard too, and let Next or Play skip it, so nobody gets stuck.
- End a tour with a recap: one small card per step with its short title; a card jumps back to that step.
- Read-aloud is optional and starts off. Use the browser's own speech (`speechSynthesis`) with a voice that runs on the device (`voice.localService`); if none is found, hide the button. Captions always stay on screen, so the page works muted.
- Separate the tour from any live model: a tour shows the standard case ("on a sunny day"), and the sliders live in their own lab panel, so a slider can never make a tour caption false.

### Words

- Explain a word before you use it as a label. The "say" line reacts to the controls ("A long string means a long trip, so each swing takes longer").
- Sentences under about 20 words; young learners under about 12.
- Simplifications are stated, not hidden: the footer at high school and undergrad names what the model leaves out.

### Colour

- Few colours, each with one meaning across the page, said once in words where it first matters (for example blue = the moving thing, orange = time or "happening now", green = the answer or energy). Light and dark themes both work: use CSS variables with `light-dark()` and read canvas colours from CSS, never hard-coded.

### Accessibility and phones

- Buttons and sliders reachable by keyboard, with a visible focus ring; touch targets at least 40 px tall.
- The canvas or SVG has an `aria-label`; the main readout has `aria-live="polite"`. Clickable SVG parts get `role="button"`, `tabindex="0"` and respond to Enter and Space.
- Text at least 14 px; contrast readable in both themes.
- Layout stacks to one column under about 860 px and still fits at 380 px; no sideways scrolling.
- A wide diagram shrunk onto a phone makes its labels too small to read. When the picture has many labelled parts, give it a second, taller arrangement for narrow screens (switch with a `ResizeObserver` on the picture's box) instead of only scaling it down.
- Text inside SVG boxes does not wrap. Check the longest label each level puts in each box, in the narrow layout too, and shorten the words ("get number 1", not "get the first number") before shrinking the font.

## Skeleton

Use this shape; fill in the model and the views. It is a pattern, not a finished page.

```html
<!doctype html><html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>How X works</title>
<style>
:root{color-scheme:light dark;--bg:light-dark(#fff,#0e1117);--ink:light-dark(#14161a,#eef0f4);--soft:light-dark(#5b6170,#a3a9b8);
 --line:light-dark(#e3e5ea,#262b36);--panel:light-dark(#f4f6fa,#161a23);--blue:light-dark(#2346ff,#6f86ff);--orange:light-dark(#c2410c,#ff8a4a);--green:light-dark(#0f7a45,#3fd08a)}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 system-ui,sans-serif}
button:focus-visible,input:focus-visible{outline:2px solid var(--blue);outline-offset:2px}
button.on{background:var(--blue);color:#fff}
</style>
<h1>How X works</h1><p id="lede"></p>
<div id="levels" role="group" aria-label="Who is this for"></div>
<!-- picture, readout (aria-live), controls; parts seen only at some levels carry data-lv="m h u" -->
<p id="say"></p><div id="facts"></div><div id="foot"></div>
<script>
{
const LV={ y:{name:"Young learners",lede:"…",facts:[["Title","One true sentence"]],foot:""},
           m:{name:"Middle school",…}, h:{name:"High school",…}, u:{name:"Undergrad",…} };
const st={lv:"m" /* + model state */};
function model(inputs){ /* the one true model: equations or a generated trace */ }
function setLevel(k,push){
  st.lv=k;
  document.querySelectorAll('[data-lv]').forEach(el=>el.hidden=!el.dataset.lv.split(' ').includes(k));
  /* write LV[k] text, reset controls the level hides, redraw */
  if(push) history.replaceState(null,'','#'+LV[k].name.toLowerCase().replace(/ /g,'-'));
}
const fromHash={'#young-learners':'y','#middle-school':'m','#high-school':'h','#undergrad':'u'}[location.hash];
if(matchMedia('(prefers-reduced-motion: reduce)').matches){/* start paused, no gliding */}
setLevel(fromHash||'m',false);
}
</script></html>
```

## Science check

Tick each before delivering. If one fails, fix the page or the words, then check again.

1. **Numbers come from the model.** Nothing on screen is typed in by hand that the model computes (swing time, sums, codes, counts).
2. **Matches a known answer.** Compare the model at two or more settings with a closed form, a textbook value or a direct calculation (e.g. measured period against the exact formula; binary sum against normal adding; character code against the real encoding). Note the result in your report.
3. **Invariants hold.** What should stay constant does (energy without friction, total mass, money in = money out), within a small error.
4. **Edges are safe.** Every control at its minimum and maximum gives sensible output: no NaN, no division by zero, nothing drawn off screen.
5. **Units and orders of magnitude.** Units shown from middle school up and correct; rough figures labelled "rough" and given as a range when they vary.
6. **Every level's words are true.** Simplified, never false. A comparison ("like a desk") is named as a comparison.
7. **Words match the picture.** Each step's text describes what the animation shows at that moment, in the same order.
8. **Simplifications named.** High school and undergrad footers say what the model leaves out.
9. **Sizes in order.** Each zoom rung's size is right to within a factor of a few, and each rung is smaller than the one above.

## Report

Tell the user, in a few short lines: what the page shows at each level (one line each), the link or file name, what the science check compared and found, and anything you could not check (for example rough figures you had no source for).
