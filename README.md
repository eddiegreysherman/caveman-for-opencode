# caveman-for-opencode

Caveman skill pack for [OpenCode](https://opencode.ai) — ~75% token reduction while keeping full technical accuracy.

## What's inside

- `caveman` — Ultra-compressed communication mode
- `caveman-commit` — Terse Conventional Commits messages
- `caveman-review` — One-line code review comments
- `caveman-compress` — Compress memory files into caveman-speak

## Install

```bash
cd your-project
opencode
```

OpenCode auto-discovers skills from `.opencode/skills/` in your project.

Or copy the `.opencode/` folder into an existing project.

## Usage

Activate caveman mode:

- `/caveman`
- "talk like caveman"
- "less tokens please"

Switch intensity:

- `/caveman lite` — professional but tight
- `/caveman full` — default caveman
- `/caveman ultra` — maximum compression

Stop with: "stop caveman" or "normal mode"

## Example

**Normal (69 tokens):**
> "The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle..."

**Caveman (19 tokens):**
> "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."

## Credits

Based on [caveman](https://github.com/JuliusBrussee/caveman) by JuliusBrussee.

MIT License.