To enable Yazi's image preview to work correctly in tmux, add the following 3 options to your `tmux.conf`:

```bash
set -g allow-passthrough on

set -ga update-environment TERM
set -ga update-environment TERM_PROGRAM
```

Then restart tmux (important):

```bash
tmux kill-server && tmux || tmux
```

Now you should be able to enjoy with the image preview.

Note: If you're using Kitty, it's not recommended to use it with tmux, as it may not quite work for the image preview.