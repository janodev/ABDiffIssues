# ABDiff for coding agents

Give Codex or Claude Code a way to check a UI fix on macOS. Your agent captures the screen or renders the model. [ABDiff](https://www.abdiff.app/) compares the files locally and returns measurements, a heatmap and close-ups of the changes.

In this example, **Save** moved six pixels down. ABDiff found 1,538 changed pixels and returned one crop.

<img src="examples/ui/crop.png" width="602" alt="The reference Save button on the left sits six pixels above the current button on the right.">

[Report an ABDiff issue](https://github.com/janodev/ABDiffIssues/issues) · [Read the skill](skills/abdiff/SKILL.md) · [Download the skill and examples](https://github.com/janodev/ABDiffIssues/archive/refs/heads/main.zip)

## Set up the Mac

The examples require **ABDiff CLI 1.3.6 or later**. If the [Mac App Store](https://apps.apple.com/app/id6757188997) still offers an earlier release, wait for the update before running them.

In ABDiff choose **File → Install CLI…**. If you updated the app, install the command again in the same folder. In a new Terminal window, check which copy runs.

```sh
command -v abd
abd version
```

## Install the skill

Clone this repository once, or unpack the download and open its folder in Terminal.

```sh
git clone --depth 1 https://github.com/janodev/ABDiffIssues.git
cd ABDiffIssues
```

Choose the command for your agent. Each installs just the [skill folder](skills/abdiff) for your user account and skips an existing installation. No dependencies or agent-specific scripts are required.

**[Codex](https://developers.openai.com/codex/skills/)**

```sh
mkdir -p ~/.agents/skills
test -e ~/.agents/skills/abdiff || cp -R skills/abdiff ~/.agents/skills/
```

**[Claude Code](https://code.claude.com/docs/en/skills)**

```sh
mkdir -p ~/.claude/skills
test -e ~/.claude/skills/abdiff || cp -R skills/abdiff ~/.claude/skills/
```

For one project, copy `skills/abdiff` into its `.agents/skills/` or `.claude/skills/` directory instead. Start a fresh agent session in the repository containing the images.

## Try it on a real difference

From this checkout, ask Codex to run the following prompt. For Claude Code, replace `$abdiff` with `/abdiff`.

> $abdiff Compare examples/ui/reference.png with examples/ui/candidate.png. Show the changed area and check examples/ui/settings.html for a likely cause. Leave the files unchanged.

The [fixture](examples/ui/settings.html) renders at 640 × 249 pixels. Look for `translateY(6px)` on `#save`. To run the same check in Terminal from the repository root, use a fresh directory.

```sh
run=$(mktemp -d) || exit 3
abd image examples/ui/reference.png examples/ui/candidate.png \
  --metric absolute --threshold 0 --pixel-tolerance 0 --max-changed-percent 0 \
  --regions --crops 3 --artifact-dir "$run" --format json
```

Expect exit **1** because the images differ. Inspect `$run/crop-01.png`. For a passing control, use `examples/ui/reference.png` for both inputs and a new output directory. Expect exit **0** and zero changed pixels.

## Check a 3D model from three angles

> $abdiff Compare examples/teapot/reference and examples/teapot/candidate using alpha silhouettes and an 87% minimum overlap. Which views fail? Show the sheet and a close-up of the spout.

```sh
run=$(mktemp -d) || exit 3
abd image --batch examples/teapot/reference examples/teapot/candidate \
  --metric silhouette --mask-source alpha --threshold 0.87 \
  --crops 3 --artifact-dir "$run" --format json
```

Open `$run/sheet.png` and `$run/view-01/crop-02.png`. The profile (85.23%) and reverse (85.63%) fail. The three-quarter view (88.43%) passes. The batch returns **1**. The [render guide](skills/abdiff/references/3d-render-validation.md) explains how to set up your own views.

## Use it in your project

Add a rule to `AGENTS.md` or `CLAUDE.md` and name your screenshot command and baseline directory.

> After a UI edit, capture the same state at the same size. Use the abdiff skill to compare against the approved baseline. Explain intended changes, investigate unexpected ones and rerun after fixing them. Report the before and after counts and link the most relevant local crop. Never replace the baseline without approval.

The [MIT license](LICENSE) covers this repository's skill, documentation and examples. The ABDiff app and its CLI are distributed separately.
