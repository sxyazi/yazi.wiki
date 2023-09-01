Yazi has `nerd-fonts` enabled by default, because it looks really cool.

If you don't want to use it and want things to be calm, sure, you can modify these icons as much as you want in `theme.toml`:

```toml
[status]
separator = { opening = "", closing = "" }
```

and

```toml
[icons]
"Desktop/"   = ""
"Documents/" = ""
"Downloads/" = ""
# ...
```

The above code changed all icons to `""`, and the whole world went quiet, nice!