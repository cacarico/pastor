### Fixed

- A task no longer fails when a new pane's shell is slow to start: pastor
  retries `agent.start` until `agent_ready_timeout` while herdr answers
  `agent_pane_busy` or `agent_start_input_failed`, which herdr 0.9.4 and newer
  answers to a long command line sent before the prompt is up. On macOS, older
  versions of herdr cut that line at 1024 bytes and the agent never started.
- A task whose agent was not ready within `agent_ready_timeout` no longer
  leaves its pane and agent behind: pastor closes the pane at once, also with
  `close_failed_after = "never"`, and logs its last lines. Its worktree and
  branch stay, so `task retry` goes back to them. A task with `keep_pane` or
  `remove_worktree` keeps the pane.
