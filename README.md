# Condensed Matter Paper Reproduction Skill

This repository packages a Codex skill for reproducing, re-deriving, or numerically validating condensed matter theory papers with a gated multi-step workflow.

The workflow is designed to prevent premature coding. Before any code is written, the agent must create a Markdown physics plan that records the physical principle, calculation procedure, and key ingredients for the current target, then get approval on the current step artifacts before advancing.

## Repository Layout

- `.agents/skills/condensed-matter-paper-reproduction/SKILL.md`: main skill instructions
- `.agents/skills/condensed-matter-paper-reproduction/references/`: reusable templates and checklists used by the skill

## Install For Codex CLI

Codex loads user-installed skills from `${CODEX_HOME:-$HOME/.codex}/skills`. Copy the entire skill directory, including `references/`.

```bash
git clone <REPO_URL> /tmp/condensed-matter-paper-reproduction
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
mkdir -p "$CODEX_HOME/skills"

if [ -e "$CODEX_HOME/skills/condensed-matter-paper-reproduction" ]; then
  echo "Skill already installed at $CODEX_HOME/skills/condensed-matter-paper-reproduction"
  echo "Remove or rename the existing directory, then rerun the install steps."
  exit 1
fi

cp -R \
  /tmp/condensed-matter-paper-reproduction/.agents/skills/condensed-matter-paper-reproduction \
  "$CODEX_HOME/skills/"
```

After installation, restart Codex so it reloads the new skill.

## Quick Verification

Confirm the files landed in the expected place:

```bash
test -f "$CODEX_HOME/skills/condensed-matter-paper-reproduction/SKILL.md"
test -f "$CODEX_HOME/skills/condensed-matter-paper-reproduction/references/physics-plan-template.md"
```

Then restart Codex and ask it to use `condensed-matter-paper-reproduction` for a paper-reproduction task.

## What The Skill Enforces

- dependency and paper-input checks before analysis
- an authoritative notation source before step execution
- a pre-coding physics plan containing physical principle, calculation procedure, and key ingredients
- explicit approval gates for step plans, derivations, and pseudocode
- step-by-step progression with reports and a final validation checklist

## Expected Workspace Outputs

The skill guides the agent to create a paper-specific workspace with:

- `paper/`
- `notes/physics-plan.md`
- `notes/reproduction-step-plan.md`
- `notes/steps/step-XX/plan.md`
- `notes/steps/step-XX/derivation.md` or `notes/steps/step-XX/pseudocode.md`
- `notes/steps/step-XX/report.md`
- `validation/reproduction-checklist.md`
