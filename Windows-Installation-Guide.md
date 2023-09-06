Windows has been supported since Yazi v0.1.4, but it's still in the early stage, so if you encounter any bugs, please file an issue.


## Requirements

Yazi relies on `file(1)` to detect the `mime-type` of the file, and the easiest and most reliable way to get it on Windows is to install Git:

1. Download Git from https://git-scm.com/download/win 
2. Append `C:\Program Files\Git\usr\bin` to the `PATH` environment variable, note that depends on your Git installation path.

## Installation

```powershell
scoop install yazi
```

Or download Yazi binary from: https://github.com/sxyazi/yazi/releases

## Configuration

You can copy [the preset configs](https://github.com/sxyazi/yazi/tree/main/config/preset) as `C:\Users\YourName\AppData\Roaming\yazi\config` to use your own configs on Windows.

## Additional

If you want to take the experience a step further, you can use `winget` to install the following dependencies:

```powershell
winget install jqlang.jq sharkdp.fd BurntSushi.ripgrep.GNU junegunn.fzf ajeetdsouza.zoxide 
```

For `unar`, `poppler`, you need to download and install them manually:

- https://theunarchiver.com/command-line
- https://github.com/oschwartz10612/poppler-windows

and make sure they are available on the command line to call.

## Image Preview

Currently, only two terminal on Windows, WezTerm and Mintty (Git Bash), support images, and [Yazi has adapted them](https://github.com/sxyazi/yazi#image-preview) to work right out of the box!
