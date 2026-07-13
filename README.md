# Ian Xiaohei Illustrations

Codex skill for generating Chinese article illustrations in the Ian hand-drawn style.

This version uses the recurring IP character **Moro**: a black, scruffy hand-drawn crow with a gray-white long beak, white belly, a small black crown, one yellow eye accent, exactly two thin legs, and exactly two visible claws. Moro is designed for emotional observation, relationship narration, late-night replies, and quiet human-behavior commentary.

## Install

Copy this folder into your Codex skills directory:

```bash
cp -R ian-xiaohei-illustrations ~/.codex/skills/
```

Then start a new Codex thread or reload skills.

## Usage

```text
Use $ian-xiaohei-illustrations 为这篇文章生成 4 张 Moro 怪诞正文配图。
```

## Contents

- `SKILL.md`: main workflow and trigger description.
- `references/moro-ip.md`: IP character definition.
- `references/style-dna.md`: visual style rules.
- `references/composition-patterns.md`: composition patterns and metaphor rules.
- `references/prompt-template.md`: image generation prompt template.
- `references/qa-checklist.md`: quality checks and regeneration signals.
- `assets/reference/`: Moro character sheets and expression reference images.
- `assets/examples/`: legacy examples for low-frequency visual calibration only.

## Notes

The skill name stays `ian-xiaohei-illustrations` for compatibility with existing calls, but the default IP has been updated to Moro.

Do not copy prior examples directly. Use them only to calibrate line density, blank space, and restrained color. Use `assets/reference/` as the primary Moro shape reference.
