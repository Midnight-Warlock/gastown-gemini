# Gas Town for Gemini - Changelog

This document details the modifications made to fork Gas Town for the Google Gemini CLI.

## Refactor Summary

The primary goal of this refactor was to replace the Anthropic `claude` CLI dependency with Google's `gemini` CLI. This involved updating configuration defaults, command generation logic, and process detection mechanisms to ensure autonomous agents (Mayor, Deacon, Crews, Polecats) launch using Gemini.

### Modified Files

#### Configuration & Defaults
- **`internal/config/agents.go`**:
  - Updated `AgentClaude` preset to use `Command: "gemini"` and `Args: ["-y"]`.
  - Updated `AgentGemini` preset to use `Args: ["-y"]` (replacing YOLO mode flags).
  - *Rationale*: Maps the default agent preset to the Gemini binary and ensures the auto-confirm flag (`-y`) is passed for autonomous operation.

- **`internal/config/types.go`**:
  - Changed `DefaultAgent` from `"claude"` to `"gemini"`.
  - Updated `DefaultRuntimeConfig` to return `gemini` and `["-y"]`.
  - *Rationale*: Sets the system-wide default to Gemini.

- **`internal/config/loader.go`**:
  - Updated configuration loading logic to fallback to `gemini` instead of `claude` when no agent is specified.
  - Updated `fillRuntimeDefaults` to inject `gemini` and `-y` if fields are missing.
  - *Rationale*: Ensures that even with empty configs, the system defaults to Gemini.

- **`internal/beads/fields.go`**:
  - Changed default `StartCommand` constant to `"exec gemini -y"`.
  - *Rationale*: Updates the command string used when generating new role beads.

#### Command Execution & Session Management
- **`internal/cmd/seance.go`**:
  - Swapped `exec.Command("claude")` for `exec.Command("gemini")`.
  - Removed `--fork-session` and `--resume` flags as they are not currently supported by the Gemini CLI.
  - Forced `-y` flag for non-interactive execution.
  - *Rationale*: Enables "Seance" (talking to predecessor sessions) to work with Gemini, albeit starting fresh sessions due to API limitations.

- **`internal/cmd/config.go`**:
  - Updated help text and output messages to display `gemini` as the default agent.
  - *Rationale*: Reflects the new default in the CLI UX.

#### Process Detection & Health Checks
- **`internal/tmux/tmux.go`**:
  - Updated `IsClaudeRunning` to check for `gemini` processes in addition to `node` (legacy Claude).
  - *Rationale*: Ensures `gt` can correctly detect if a Gemini agent is active in a tmux pane.

- **`internal/doctor/orphan_check.go`**:
  - Updated `findClaudeProcesses` to search for `gemini` processes.
  - Renamed internal references and UI descriptions from "Claude" to "Agent" to be generic.
  - *Rationale*: Allows `gt doctor` to correctly identify and clean up orphaned Gemini processes.

- **`internal/cmd/doctor.go`**:
  - Updated check descriptions to refer to "Agent" settings instead of "Claude" settings.
  - *Rationale*: Documentation consistency.

#### Tests
- **`internal/config/agents_test.go`**: Updated assertions to expect `gemini` and `-y` flags for default presets.
- **`internal/config/loader_test.go`**: Updated command generation tests to expect `gemini -y` output.
- **`internal/beads/beads_test.go`**: Updated expected start commands in role configuration tests.
- **`internal/polecat/session_manager_test.go`**: Updated expected shell command exports for polecat sessions.
- **`internal/cmd/config_test.go`**: Updated default agent assertions.

### Limitations
- **Session Resumption**: The Gemini CLI does not currently support the equivalent of `--fork-session` or `--resume` with a specific ID. Features relying on deep context resumption (like specific Seance lookups) start a fresh session context.
