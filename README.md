<div align="center">

<img src="assets/logo.svg" width="160" height="160" alt="Runtime Recovery Kit logo">

# Runtime Recovery Kit

**Recovery notes and small tools for agent startup, tool discovery, terminal input modes and interrupted tasks: find the failed layer, keep the original task, verify the repair.**

[![Synthetic recovery checks](https://github.com/lzhs1995/runtime-recovery-kit/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/lzhs1995/runtime-recovery-kit/actions/workflows/checks.yml)
![Python 3.11 · 3.14 in CI](https://img.shields.io/badge/Python-3.11_%C2%B7_3.14_in_CI-356484)
![Bash · Zsh](https://img.shields.io/badge/shell-Bash_%C2%B7_Zsh-555)

English · [繁體中文](README.zh-TW.md)

[Watch the demo](#demo) · [Start](#start) · [Diagnose and verify](#diagnose-and-verify) · [Verification](#verification) · [Changelog](#changelog) · [Citation](#citation) · [Star History](#star-history)

</div>

[Agent entry](AGENTS.md) · [Skill](SKILL.md)

Practical recovery notes for agent startup, tool discovery, terminal input modes and interrupted tasks. Diagnose the failed layer, retain the original task and verify the actual operation after a repair.

This kit contains portable Markdown, terminal recovery functions and adapters, a Codex writer-lock observer, package diagnostics, an explicit-layout client manager, startup launcher, configured dispatcher and DSH terminal adapter. It does not bundle Codex, Herdr, a DSH SDK, model providers, private configuration or session records. Automatic session recovery is outside this edition.

## Features

![Three terminal views show a hidden cursor and enabled focus reporting, the mode readback after reset, and a missing-runtime diagnostic](assets/features.png)

*Figure 1. Frames from the [published demonstration](https://www.youtube.com/watch?v=S-13Qtys5m4). A dedicated xterm on a virtual display ran the public terminal reset function and the toolchain doctor at commit `906c1f1`; `scripts/` is unchanged on `main` since that commit. The doctor used a synthetic configuration with an empty application candidate list.*

### 1. Inspect the fault

The first panel shows xterm's answers to two mode queries. Mode 25 is reset, so the cursor is hidden. Mode 1004 is set, so the terminal reports focus changes. These observations identify a terminal input-mode problem.

### 2. Verify the reset

After the function runs, xterm reports mode 25 set and mode 1004 reset. The first five input characters read back as `READY`. Together these checks verify the cursor setting, the focus-reporting setting and the input observed in this terminal.

### 3. Diagnose a missing runtime

Given zero application candidates, the doctor reports `NEEDS_REPAIR` with `OFFICIAL_CUA_RUNTIME_MISSING`. The application call count is zero and the doctor exits with code 1. This fixture demonstrates how to recognize the missing prerequisite.

## Architecture

![Independent routes for terminal mode recovery, writer-lock observation, package diagnosis, CLI startup and explicit package management](assets/architecture.png)

*Figure 2. Solid arrows show actions. Dashed arrows show observations. The terminal, operating system and configured agent CLI are external to the kit.*

- **Terminal and session checks.** The shell function writes its control sequences to the current terminal. The separate writer observer checks the original thread's history header and native writer lock. An idle result records the instant of the check; the external client must acquire its own lock when resuming. [Terminal integration](references/terminal-integration.md) · [Writer observation](references/writer-observation.md)
- **Diagnosis and launch.** The doctor checks an explicit layout and reports what it found. On ordinary startup the launcher runs the configured terminal helper when both streams are TTYs, runs the startup doctor, then replaces itself with the specified CLI using the original arguments. Startup diagnosis can fail while launch still proceeds. [Launcher](references/toolchain-launch.md)
- **Package changes.** The client manager builds a plan for the selected package action. Its apply path validates the plan digest, layout and action before changing the package. [Client management](references/codex-client.md)

## Start

Get the complete repository from [lzhs1995/runtime-recovery-kit](https://github.com/lzhs1995/runtime-recovery-kit). Ask your agent to read `AGENTS.md` and `SKILL.md`; they link the same workflow for Codex, Claude Code, Gemini CLI and other Markdown-capable agents. Automatic discovery differs by client. There is no installer. The skill in `SKILL.md` is named `agent-toolchain-recovery`, not after the repository.

> Read AGENTS.md and SKILL.md in my runtime-recovery-kit checkout. My terminal lost its cursor after an agent crashed: tell me which recovery layer to check first and the exact command, and do not send anything into another agent's input.

The documents are platform independent. The terminal function requires Bash or Zsh and a compatible terminal emulator; the command uses Bash and the optional prompt hook uses Zsh. The observer requires POSIX Python and a Codex version with the matching native lock contract; see [writer observation](references/writer-observation.md). Native Windows is outside these scripts' scope. macOS signing and native applications require separate tools.

## Terminal input-mode recovery

<a id="demo"></a>

<a href="https://www.youtube.com/watch?v=S-13Qtys5m4"><img src="https://i.ytimg.com/vi/S-13Qtys5m4/maxresdefault.jpg" alt="Watch the recovery demo" width="560"></a>
<br><sub>Runtime Recovery Kit: verifying that a terminal has recovered (1:24) · English / 繁體中文 captions</sub>

[Watch the recovery demo](https://www.youtube.com/watch?v=S-13Qtys5m4) to see how a scratch terminal reports its cursor and focus-event modes before and after reset, then read the package diagnostic.

At an interactive shell prompt after the affected program has returned terminal control, run from this directory:

```sh
. ./scripts/terminal_modes.sh
if [ -t 0 ] && [ -t 1 ]; then
    codex_toolchain_reset_terminal_modes
fi
```

Sourcing the file only defines the function. Calling it writes escape sequences to reset mouse, focus, bracketed-paste and keyboard input modes and show the cursor. It does not erase the screen, history or input buffer. Do not run it repeatedly inside a live TUI or inject it into another agent's input. It does not reset all terminal attributes or repair a crashed application.

For the manual command and an optional Zsh prompt integration, read [terminal integration](references/terminal-integration.md). Both adapters load the included function from their own directory; no machine-specific installation path is required. The Zsh hook retains its original interactive TTY and `CMUX_SURFACE_ID` conditions. Its presence marker is not identity authentication.

The [package helper layout library](references/package-layout.md) checks that the helper selected from explicit package and entry paths is the same file as the package helper. This is one extracted client-management function; it does not verify signatures or provide the full client updater.

The [doctor with explicit layout](references/doctor-layout.md) checks supplied configuration, package-helper paths and macOS signatures. It has no implicit installation paths; cache and report files are written only when their paths are selected. `--startup` retains the original nonblocking, potentially pending signature result.

The optional [Codex client manager](references/codex-client.md) separates configuration validation, native status inspection, action planning and explicit application. Its original signed-package update transaction is limited to the supported macOS Apple Silicon package. Supply every installation path and the free-space threshold through a private layout; applying an update downloads, switches aliases and may retire the exact previous owned package. A saved plan performs none of those checks or changes.

## Diagnose and verify

Read [recovery layers](references/recovery-layers.md) for the shortest check at each layer, and [source scope](references/source-scope.md) for included and deferred modules. Preserve existing task authorization and the original controller, session, attempt and result. Unknown results need reconciliation before retrying.

A configuration file parsing, a tool being installed, a client loading it and a successful task are separate outcomes. Report the observed outcome and the still-unverified boundary. Do not call application access or a completed model stream scientific acceptance.

## Verification

The original function and observer remain byte-for-byte unchanged. Their 11 synthetic tests and fixed-commit CI evidence remain the baseline. Two terminal adapters change only the function source path to a package-relative path. Separate adapter tests cover relocated directories, non-TTY silence, command errors, prompt-hook deduplication and exit-status preservation; see [the fixture boundaries](references/validation.md). These tests use pipes and temporary directories, with no live history, real terminal reset, client, application or model. Run `python3 -B -m unittest discover -s tests -v` from the root.

The [GitHub Actions workflow](https://github.com/lzhs1995/runtime-recovery-kit/actions/workflows/checks.yml) runs the fixture suite on Linux/macOS with Python 3.11/3.14. Follow the workflow link for the actual results of each commit. On 2026-12-05, at `41f9106`, the Python suite ran 75 tests and the Node fixtures ran 12 tests locally, all passing.

No universal agent or native-platform support is claimed. The original modules had no license declaration; this edition adds no new license and redistributes no third-party binary.

## Configured adapter dispatch

The optional [adapter dispatcher](references/agent-dispatch.md) replaces itself with an argv selected from your explicit private configuration. It forwards arguments unchanged and preserves an inherited `HERDR_AGENT` unless an exact label is configured. It launches the configured program; no agent CLI, model, profile or session is bundled.

## Startup launcher with explicit layout

The optional [startup launcher](references/toolchain-launch.md) runs the supplied doctor and finally replaces itself with the configured CLI, preserving the original arguments and PID. Supply all paths in a private layout file. It writes the selected doctor report and calls terminal recovery only when stdin and stdout are both TTYs. Startup-check failure still permits the CLI to run; continuing is not proof of repair. No CLI binary, session choice or model default is bundled.

## DSH terminal adapter

The optional [DSH adapter](references/dsh-adapter.md) starts an explicitly configured external DSH binary and profile. It retains the original session events, shutdown behavior and name-only handshake; Herdr reporting is disabled or configured through a private env view. The source survey's npm `0.2.1-rc.2` and wire `0.0.1` are separate static observations, not a real initialize result. No SDK, model/provider configuration or session is bundled. Run its new Node fixtures separately with `node --test tests/test_herdr_dsh.mjs`.

## Changelog

| Date | Changes | Pull request |
| --- | --- | --- |
| 2026-12-09 | Added Features, Architecture and Related projects sections to the README. | [#4](https://github.com/lzhs1995/runtime-recovery-kit/pull/4) |
| 2026-12-06 | Refreshed the README front page and verification counts. | [#3](https://github.com/lzhs1995/runtime-recovery-kit/pull/3) |
| 2026-12-01 | Linked the project video in English and Traditional Chinese. | [#2](https://github.com/lzhs1995/runtime-recovery-kit/pull/2) |
| 2026-11-10 | Corrected the bilingual CI validation status. | [#1](https://github.com/lzhs1995/runtime-recovery-kit/pull/1) |

No tagged releases yet. Full history: [CHANGELOG.md](CHANGELOG.md) and [merged pull requests](https://github.com/lzhs1995/runtime-recovery-kit/pulls?q=is%3Apr+is%3Amerged).

## Related projects

![Figure 3. Runtime Recovery Kit checks the local writer lock. A separate launcher can start the configured Codex client.](assets/related-projects.png)

Checked on 2026-12-09 at 02:05 Taipei time. GitHub lists this kit and all five repositories below as non-forks.

### External client

| Project | Role | Stars | SPDX | Latest `main` commit (UTC) |
| --- | --- | ---: | --- | --- |
| [openai/codex](https://github.com/openai/codex) | Codex handles session selection and resumption. The kit can inspect the local state for that client and launch the separately installed executable. [Source](https://github.com/openai/codex/blob/0078bdfe14582e0648eafc0fdf27b0d968d5cfb1/codex-rs/cli/src/main.rs#L2679-L2687) | 137,644 | Apache-2.0 | [2026-12-08 17:36:39](https://github.com/openai/codex/commit/0078bdfe14582e0648eafc0fdf27b0d968d5cfb1) |

**Shared task.** Both work with the identity of an existing Codex thread. **Different roles.** Codex resumes the selected session. The kit checks the original history and writer lock. Its separate launcher starts the executable named in the local layout. The lock check alone never launches an agent. [Lock check](https://github.com/lzhs1995/runtime-recovery-kit/blob/7911727fb68884fd94eae4c3ab23fb36ac6f272e/scripts/resume_check.py#L38-L64) · [Launcher](https://github.com/lzhs1995/runtime-recovery-kit/blob/7911727fb68884fd94eae4c3ab23fb36ac6f272e/scripts/toolchain_launch.py#L60-L65)

This documentation update uses no Codex source code.

### Related tools by the same maintainer

| Project | Role | Stars | SPDX | Latest `main` commit (UTC) |
| --- | --- | ---: | --- | --- |
| [ccc](https://github.com/lzhs1995/ccc) | Continues a stalled Codex or Claude Code session in its original terminal. [Source](https://github.com/lzhs1995/ccc/blob/719b3ca9f5be710c4f3ab915fda2f9a99b46352b/cmux_codex_watch.py#L4654-L4661) | 0 | MIT | [2026-12-01 09:21:16](https://github.com/lzhs1995/ccc/commit/719b3ca9f5be710c4f3ab915fda2f9a99b46352b) |
| [agent-ops-skills-public](https://github.com/lzhs1995/agent-ops-skills-public) | Checks Baidu Netdisk transfers and previews local disk maintenance. [Source](https://github.com/lzhs1995/agent-ops-skills-public/blob/f80dd10d6fe0bec9664c2c44601f9c313c134e1d/agentops/netdisk.py#L526-L529) | 0 | Unspecified | [2026-12-08 17:52:57](https://github.com/lzhs1995/agent-ops-skills-public/commit/f80dd10d6fe0bec9664c2c44601f9c313c134e1d) |
| [multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration) | Coordinates assignments and evidence-based handoffs between agent sessions. [Source](https://github.com/lzhs1995/multi-agent-collaboration/blob/992b4482785d07379706237338619053c01349d7/scripts/collaboration_profile.py#L40-L49) | 0 | MIT | [2026-12-08 12:59:46](https://github.com/lzhs1995/multi-agent-collaboration/commit/992b4482785d07379706237338619053c01349d7) |
| [cross-device-remote](https://github.com/lzhs1995/cross-device-remote) | Sends authorized work from a Mac to Windows and returns the result for verification. [Source](https://github.com/lzhs1995/cross-device-remote/blob/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f/scripts/wbagent.py#L396-L407) | 0 | MIT | [2026-12-05 20:52:36](https://github.com/lzhs1995/cross-device-remote/commit/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f) |

## Citation

If Runtime Recovery Kit contributes to published work, please cite it:

```text
Lu, R. Runtime Recovery Kit [Computer software]. https://github.com/lzhs1995/runtime-recovery-kit
```

```bibtex
@software{Lu_Runtime_Recovery_Kit,
author = {Lu, Ruipeng},
title = {{Runtime Recovery Kit}},
url = {https://github.com/lzhs1995/runtime-recovery-kit}
}
```

GitHub's "Cite this repository" button in the sidebar produces the same APA and BibTeX entries from [CITATION.cff](CITATION.cff).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=lzhs1995/runtime-recovery-kit&type=Date)](https://star-history.com/#lzhs1995/runtime-recovery-kit&Date)
