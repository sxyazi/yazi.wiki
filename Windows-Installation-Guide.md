Windows has been supported since Yazi v0.1.4, but it's still in the early stage, so if you encounter any bugs, please file an issue.


## Requirements

Yazi relies on `file(1)` to detect the `mime-type` of the file, and the easiest and most reliable way to get it on Windows is to install Git for Windows and use the `file(1)` that comes with it.

1. Install Git for Windows by running the installer from here: https://git-scm.com/download/win, or install it with scoop with `scoop install git`.
2. To allow Yazi to find `file(1)`, add the Git for Windows `/usr/bin/` directory to the Windows path (not the `bash` path). Git for Windows' `/usr/bin/` directory differs depending on how you installed Git.

 - If you installed Git with the installer, add `C:\Program Files\Git\usr\bin` to the Windows path. Again, note that this directory depends on where you installed Git.
 - If you installed Git with scoop, add `C:\Users\USERNAME\scoop\apps\git\current\usr\bin` to the Windows path.

To check if you've done this properly, open a new `cmd` or `powershell` instance and enter `file`. You should see output similar to this:

```
C:\Users\USERNAME>file
Usage: file [-bcCdEhikLlNnprsSvzZ0] [--apple] [--extension] [--mime-encoding]
            [--mime-type] [-e <testname>] [-F <separator>]  [-f <namefile>]
            [-m <magicfiles>] [-P <parameter=value>] [--exclude-quiet]
            <file> ...
       file -C [-m <magicfiles>]
       file [--help]

```

This is currently the only method we recommend. We do NOT recommend `scoop install file`, since Scoop's `file` cannot handle Unicode file names properly, such as `pexels-oliver-sjöström-1433052.jpg`.

** For help on how to add a directory to the Windows path see: https://www.c-sharpcorner.com/article/add-a-directory-to-path-environment-variable-in-windows-10/.

** Note that adding this directory to the Windows path will make accessible to `cmd` and `powershell` other linux programs like `cat`, `ls`, and `vim` that come from `/usr/bin/`.

## Installation
Install scoop: https://scoop.sh/. Then, in a new `powershell` instance, enter:

```sh
scoop install yazi
```

Yazi of Scoop is maintained by community contributors and may not always be the latest. You may need to download the latest binary from: https://github.com/sxyazi/yazi/releases

## Configuration

See https://yazi-rs.github.io/docs/configuration/overview.

## Additional features

If you want to take the experience a step further, you can use `scoop` to install the following dependencies:

```sh
scoop install unar jq poppler fd ripgrep fzf zoxide
```

## Image Previews

Currently, only WezTerm and Mintty (i.e., Git Bash, which comes with Git for Windows) support images, and [Yazi has adapted them](https://github.com/sxyazi/yazi#image-preview) to work right out of the box!
Windows Terminal does not yet support images. See https://github.com/microsoft/terminal/issues/5746.
