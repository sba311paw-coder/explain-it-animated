# Explain it animated

An Agent Skill for Claude. Type any concept, and Claude builds **one self-contained web page** with a simple interactive animation that explains it.

Every page has a **level switch** for four audiences: young learners, middle school, high school and undergrad. All four levels sit on one scientifically true model, so the young-learner view is a simpler view of the truth, never a different story.

## What you get

- One HTML file. No install, no API key, no internet needed once it is open. Double-click it to open it in any browser.
- A live animation you can play with: sliders, Step / Play / Back, or clickable parts, depending on the concept.
- Four levels in the same page, with words, maths and depth that change by level.
- A built-in science check, so the numbers on screen come from the real model.

## Example prompts

Paste any of these into Claude once the skill is added:

1. `Explain how a pendulum works, animated, for young learners.`
2. `Make an interactive page showing photosynthesis for middle school.`
3. `Explain it animated: how a computer adds two numbers.`
4. `Show compound interest with sliders for high school students.`
5. `Animate the water cycle for a 7-year-old.`
6. `Explain gradient descent animated, undergrad level.`
7. `How does the heart pump blood? Make it interactive, all four levels.`
8. `Explain supply and demand with an interactive graph for high school.`

If Claude doesn't pick the skill up by itself, start your message with `Use the explain-it-animated skill to ...`

## Install

Custom skills don't sync between Claude apps, so add it in each place you use.

### Claude (claude.ai, desktop and mobile apps)

1. Turn on code execution: **Settings > Capabilities > Create and edit files** (on Team or Enterprise, an owner turns on Skills for the organization).
2. Zip the `skills/explain-it-animated` folder, so the ZIP holds a folder named `explain-it-animated` with `SKILL.md` inside. On a Mac: right-click the folder, then **Compress**.
3. Open **Plugins** in the sidebar (or claude.ai/plugins), click **Add**, then **Upload plugin**, and pick the ZIP. If your sidebar shows **Customize** instead, go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**.
4. Check the skill's switch is on.

### Claude Code

Copy the folder into your personal skills folder:

```bash
mkdir -p ~/.claude/skills
cp -R skills/explain-it-animated ~/.claude/skills/
```

Start a new Claude Code session. Claude uses the skill when you ask to explain something animated, or you can type `/explain-it-animated`.

To share it with a team through a project instead, put the folder in that project's `.claude/skills/` and commit it.

### Claude API

Upload the folder through the Skills API (`/v1/skills`) and use it with the code execution tool. See Anthropic's Agent Skills docs for the request format.

## Examples

The `examples` folder has five pages the skill made. Download one and double-click it:

- `pendulum.html`: a simulation with sliders for string length, gravity, starting angle and the weight of the bob.
- `how-a-computer-works.html`: a step-by-step tour of a computer adding two numbers.
- `photosynthesis.html`: a tour that zooms from a leaf into a chloroplast, plus a leaf lab with light and carbon dioxide sliders.
- `seasons.html`: why we have seasons, with Earth's tilt, the Sun's height at noon and the hours of daylight for any date and latitude.
- `sound.html`: how sound travels, with sliders for pitch and loudness and a view of the air moving as a wave.

## Folder layout

```text
skills/
  explain-it-animated/
    SKILL.md        the skill itself
examples/           pages made with the skill
LICENSE             MIT
```

## License

MIT. See `LICENSE`.
