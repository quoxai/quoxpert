---
description: "Back to Quoxon from an attached Quox session (/session exit)"
argument-hint: exit
allowed-tools: Bash(test:*), Bash(tmux display-message:*), Bash(grep:*), Bash(tmux switch-client:*), Bash(tmux detach-client:*), Bash(echo:*)
disable-model-invocation: true
---
Result: !`if test "$ARGUMENTS" != "exit"; then echo "Usage: /session exit (back to Quoxon)"; elif test -n "$TMUX" && tmux display-message -p '#S' | grep -q '^quox-'; then tmux switch-client -l 2>/dev/null || tmux detach-client; echo "Back to Quoxon. This session keeps running."; else echo "Not inside an attached Quox session."; fi`

Reply with the Result line above, word for word, and nothing else.
