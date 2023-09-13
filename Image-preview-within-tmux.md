To enable Yazi's image preview to work correctly in tmux, add the following 3 options to your `tmux.conf`:

```bash
set -g allow-passthrough on

set -g update-environment TERM
set -g update-environment TERM_PROGRAM
```

Then restart tmux (important):

```bash
tmux kill-server && tmux || tmux
```

Now you should be able to enjoy with the image preview.