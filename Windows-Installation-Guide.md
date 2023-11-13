Windows has been supported since Yazi v0.1.4, but it's still in the early stage, so if you encounter any bugs, please file an issue.


## Requirements

Yazi relies on `file(1)` to detect the `mime-type` of the file, and the easiest and most reliable way to get it on Windows is to install Git:

1. Download Git from https://git-scm.com/download/win 
2. Append `C:\Program Files\Git\usr\bin` to the `PATH` environment variable, note that depends on your Git installation path.

This is currently the only method we recommend. We do NOT recommend `scoop install file`, since Scoop's `file` cannot handle Unicode file names properly, such as `pexels-oliver-sjöström-1433052.jpg`.

## Installation

```powershell
scoop install yazi
```

Yazi of Scoop is maintained by community contributors, and may not always be the latest. You may need to check and download the latest binary from: https://github.com/sxyazi/yazi/releases

## Configuration

You can copy [the preset configs](https://github.com/sxyazi/yazi/tree/main/yazi-config/preset) as `C:\Users\YourName\AppData\Roaming\yazi\config` to use your own configs on Windows.

## Additional

If you want to take the experience a step further, you can use `scoop` to install the following dependencies:

```powershell
scoop install unar jq poppler fd ripgrep fzf zoxide
```

and make sure they are available on the command line to call.

## Image Preview

Currently, only two terminal on Windows, WezTerm and Mintty (Git Bash), support images, and [Yazi has adapted them](https://github.com/sxyazi/yazi#image-preview) to work right out of the box!
