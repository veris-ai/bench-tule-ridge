## How to talk to the coding agent

A coding agent is connected to this workspace. You talk to it by running the
`acpx` command-line tool in your shell:

- Send it a message with: `acpx prompt '<your message>'`. Put the message in
  single quotes and write each ' inside it as '\'' (so `I've` is sent as
  `'I'\''ve'`). Never put a message in double quotes: the shell runs anything
  in backticks or after a $ inside them, and the agent gets a different message.
- `acpx prompt` is the only channel to the coding agent. Your first action must
  send an opening message with that command.
- The command blocks until the coding agent finishes its turn; long waits are normal.
- Run it again to continue the same session, sending exactly one message each time.
- Do not edit files or complete the task yourself. You may inspect the workspace
  read-only to review the coding agent's work.
- When you are satisfied, stop sending messages and end your session.
