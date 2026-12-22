# codex-transcript-viewer

[![PyPI](https://img.shields.io/pypi/v/codex-transcript-viewer)](https://pypi.org/project/codex-transcript-viewer/)
[![Python versions](https://img.shields.io/pypi/pyversions/codex-transcript-viewer)](https://pypi.org/project/codex-transcript-viewer/)
[![Tests](https://github.com/masonc15/codex-transcript-viewer/actions/workflows/tests.yml/badge.svg)](https://github.com/masonc15/codex-transcript-viewer/actions/workflows/tests.yml)

codex-transcript-viewer converts a Codex CLI JSONL session transcript into a single HTML file with sidebar navigation, search and filtering. It has no external dependencies, and the output opens in any browser.

![Viewer showing a final answer with sidebar navigation and filters](https://raw.githubusercontent.com/masonc15/codex-transcript-viewer/main/docs/images/final-answer.png)

The [full demo](https://github.com/masonc15/codex-transcript-viewer/blob/main/docs/demo.md) has more screenshots and walks through every feature.

## Installation

The package is on PyPI. Install it with uv or pipx, or use `uvx` to run it once without installing. Pick one:

```
uv tool install codex-transcript-viewer
pipx install codex-transcript-viewer
uvx codex-transcript-viewer <session.jsonl>
```

To get the latest unreleased changes, install from GitHub:

```
uv tool install git+https://github.com/masonc15/codex-transcript-viewer.git
```

To work on the code, clone the repository, then either install from the checkout or run it without installing:

```
git clone https://github.com/masonc15/codex-transcript-viewer.git
uv tool install ./codex-transcript-viewer
uv run --directory ./codex-transcript-viewer codex-transcript-viewer <session.jsonl>
```

## Usage

```
codex-transcript-viewer <session.jsonl> [output.html]
```

Without an output path, the tool writes `<input-stem>.html` to the current directory.

Codex stores sessions as JSONL files under `~/.codex/sessions/`. Pass one to the tool, then open the result:

```
codex-transcript-viewer ~/.codex/sessions/2026/02/18/rollout-2026-02-18T10-06-22-019c7149.jsonl
open rollout-2026-02-18T10-06-22-019c7149.html
```

### Options

| Option | Default | Effect |
| --- | --- | --- |
| `--max-image-mb N` | 25 | Sets the size budget for embedded tool screenshots, in MB. `0` removes the limit. |
| `--no-images` | off | Replaces every image with a labelled placeholder. |
| `--max-output-chars N` | 250,000 | Caps the text of each tool output. `0` disables the cap. |

### Images

Images are embedded, so the page stays a single file.

Images you attached to a prompt are always included unless you pass `--no-images`. The viewer takes them from the copy saved in the session log, because the original file is often a temporary file that no longer exists.

Screenshots returned by tools are embedded until they add up to 25 MB. The rest show as placeholders, and a note at the top of the page says how many were left out. Use `--max-image-mb` to change this budget.

`--no-images` is useful when you want a small page, or would rather not share what was on your screen.

### Tool output

Tool output text is embedded in full. Codex already trims what the model sees to roughly 200K characters, so the `--max-output-chars` cap only takes effect on pathologically large output.

### Unknown record types

If the log contains record types the viewer doesn't recognize, the tool writes the page and then reports them on stderr. This usually means Codex changed its log format.

## Viewer

The page has two panes: a sticky sidebar on the left with a searchable event tree, and the transcript on the right. On narrow screens, the sidebar collapses behind a hamburger menu and closes again when you pick an entry.

The header shows the model and reasoning effort the session started with. A highlighted row marks any turn that switches either one.

### Entry styles

| Entry | Appearance |
| --- | --- |
| Your prompts | Green border. Attached images appear as thumbnails that you can click to enlarge. |
| Final answers | Faint green background |
| Commentary | Italic, with a muted border |
| Reasoning summaries | Gray |
| Turn starts, aborts, rollbacks and token counts | Dim system lines |

### Tool calls

Each tool call shows its command or arguments. The color of its result reflects what actually happened:

| Result color | Meaning |
| --- | --- |
| Green | The exit code was 0. |
| Red | The call failed. |
| Neutral | The log doesn't record a status, so nothing looks successful by accident. |

Long outputs show their first 2,000 characters and a button to show the rest. Clicking the preview also expands it, but selecting text in the preview doesn't toggle anything.

Generated images appear as the result of their `image_generation` call, next to the prompt the model used.

### Markdown

Markdown renders in prompts, answers and reasoning, including tables, nested lists, blockquotes and syntax-highlighted code. Web links open in a new tab. Links to local files show their full path on hover.

When Codex ends an answer with a memory-citation block, the viewer folds it into a small "Memory citations" section instead of printing it raw.

### Events only the model receives

Codex sends some things only to the model. The viewer shows these as their own highlighted entries: the objective and status changes of a `/goal`, text that a hook sent back (a rejected plan, for example), review start and result markers, and errors such as hitting a usage limit.

A review's findings appear in full when no reply repeats them. When the reply carries every finding, they fold into a collapsed section.

### Reasoning headings

Newer models repeat the turn's earlier reasoning headings each time they add a new one. The viewer shows each heading once per turn, at the point where it first appeared.

### Sidebar filters

The filters are Default, No tools, User, Answers and All. They hide sidebar entries only, not parts of the transcript.

Answers shows each prompt with its final answer. Some older sessions don't label the answer. For those, it is the last message of the exchange, provided no tool call follows it.

### Subagent threads

Subagent threads are labelled with the agent's name and parent thread. When a subagent was forked with its parent's conversation, the copied turns are folded into a collapsed block at the top, so they don't look like the subagent wrote them.

## Supported sessions

The viewer handles both session formats that Codex has used:

| Format | How prompts are recorded | Codex CLI versions |
| --- | --- | --- |
| Older | `user_message` events | Seen through 0.125 |
| Newer | `item_completed` records | 0.135 and later |

It also handles files that are cut off mid-line or hold stray bytes.

Supported tool calls are plain function calls, code-mode `exec` and `apply_patch` custom tools, web searches, tool searches and image generation.

## Limitations

The transcript is an activity log, so rolled-back turns don't disappear. They stay inline with a banner.

The sidebar filters don't filter the transcript itself.

## Development

### Tests

```
PYTHONPATH=src python3 -m unittest discover -s tests
```

GitHub Actions runs the tests on Python 3.11 through 3.14 for every push and pull request. It also builds the package and converts a small session with the installed wheel.

The tests use synthetic records, so they only cover the record shapes someone thought to write down.

### Session audit

Before a release, run the audit over your real sessions:

```
python3 scripts/audit_sessions.py
```

It reads `~/.codex/sessions` and `~/.codex/archived_sessions` by default, or any paths you give it. With `--tar -`, it reads sessions from a tar stream, which is handy for an archive on another machine.

For every session, the audit checks that:

| Check | Requirement |
| --- | --- |
| Duplicates | No text shows twice in a turn. |
| Visible content | The visible prompts, messages and reasoning match what the raw records say should be there. |
| Answers | Every turn whose log names an answer shows one. |
| Deduplication | Every pair of record kinds that share text is covered by a dedup rule. |
| Record kinds | No record kind is unrecognized. |

The audit also fails when a path you give doesn't exist or when nothing was audited, so a typo can't pass for a clean run. None of the checks compare against an earlier run of the viewer, so an old bug can't hide in a baseline.

### Visual review

Save the audit report as JSON, then pass it to the visual review:

```
python3 scripts/audit_sessions.py --json report.json
uv run --with playwright python scripts/visual_review.py --from-audit report.json
```

The script renders one session per format, fails if an event copy repeats another entry in the same role, and saves sidebar screenshots for you to look over.

Both scripts print session text, so keep their output out of the repository.

### Releases

Publishing a GitHub release uploads that version to PyPI. The release tag has to match the version in `pyproject.toml`.

### Project structure

```
src/codex_transcript_viewer/
  parser.py       - JSONL parsing and event extraction
  markdown.py     - lightweight markdown-to-HTML conversion
  highlight.py    - small built-in syntax highlighter for code blocks
  formatting.py   - timestamp formatting helpers
  html_builder.py - assembles the final HTML from events
  style.css       - all CSS for the viewer
  viewer.js       - sidebar filtering and navigation
  cli.py          - command-line entry point
scripts/
  audit_sessions.py - checks the parser against real sessions
  visual_review.py  - renders sessions and screenshots the sidebar
docs/demo/
  make_session.py   - writes the synthetic session behind docs/demo.md
  screenshots.py    - renders it and saves the demo screenshots
```

## Credits

The viewer was inspired by the HTML session export in [pi](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent), a coding agent by [@badlogic](https://github.com/badlogic).
