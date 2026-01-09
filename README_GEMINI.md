# Gas Town for Gemini

**Gas Town for Gemini** is a fork of Steve Yegge's [Gas Town](https://github.com/steveyegge/gastown), refactored to run autonomously using the [Google Gemini CLI](https://www.npmjs.com/package/@google/gemini-cli) instead of Anthropic's Claude.

Gas Town is a multi-agent system for software engineering that lives in your terminal. It orchestrates autonomous AI agents (Mayor, Deacon, Witnesses, Crews, and Polecats) to build software, manage infrastructure, and maintain codebases.

## What is this?

This is a complete port of the Gas Town runtime. It preserves the exact architecture of the original—using `tmux` for session management, `git` for state, and `beads` for work tracking—but swaps the underlying LLM engine.

**Key Changes:**
- **Engine:** Runs on `gemini` CLI.
- **Autonomy:** Uses the `-y` flag for fully autonomous execution without user prompts.
- **Defaults:** All configuration defaults now point to Gemini.

## Prerequisites

Before installing, ensure you have the following tools:

1.  **Go 1.23+**: [Download Go](https://go.dev/dl/)
2.  **tmux**: A terminal multiplexer.
    *   macOS: `brew install tmux`
    *   Linux: `sudo apt-get install tmux`
3.  **Google Gemini CLI**:
    *   Install via npm: `npm install -g @google/gemini-cli`
    *   **Important**: You must authenticate the CLI. Run `gemini auth login` or set your API key as per the CLI documentation before using Gas Town.

## Installation

1.  Clone this repository:
    ```bash
    git clone https://github.com/Midnight-Warlock/gastown-gemini.git
    cd gastown-gemini
    ```

2.  Install the `gt` binary:
    ```bash
    go install ./cmd/gt
    ```

3.  Verify installation:
    ```bash
    gt help
    ```

## Usage

Gas Town for Gemini works exactly like the original.

### 1. Initialize a Town
Create a new town (workspace) configuration:

```bash
mkdir ~/my-town
gt install ~/my-town --name "Gemini City"
```

### 2. Start the Daemon
The daemon runs in the background and orchestrates agent lifecycles:

```bash
gt daemon run
```

### 3. Spin Up Agents
You can manually spin up a "crew" (an interactive agent workspace):

```bash
gt crew add max
gt crew start max
```

Or let the autonomous system (Mayor/Deacon) take over if you have configured them.

### 4. Configuration
You can verify that Gemini is the active agent:

```bash
gt config agent list
```

It should show `gemini` as the default.

## Documentation

For deep details on the Gas Town architecture (Beads, Molecules, Patrols), please refer to the `docs/` directory included in this repository.

## Credits

*   **Original Creator:** Steve Yegge (Gas Town)
