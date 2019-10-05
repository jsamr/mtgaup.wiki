Open a terminal, and type `mtgaup`. You should see an installation window inviting you to install the patch after some time:

![Screenshot](https://github.com/jsamr/mtgaup/raw/master/images/mtgaup.png)

```
Usage: mtgaup 
This program, when called with no argument, will do the following:

1. Scratch the content of a community forum post containing URLs pointing to msp (or msi) binaries.
2. Download, given user provided options, the preferred binary.
3. Install the chosen binary with `wine msiexec'.

Note that environment MTGA_WINE_PREFIX and MTGA_WINE_BINARY must be set.

Options:
  -V, --version                   output the version number
  -I, --info                      just show available binaries.
  -D, --download                  just download executable.
  -p, --patch                     prefer MSP patch to MSI install, if available (default).
  -i, --install                   prefer MSI install to MSP patch, if available.
  -d, --download-folder <folder>  specify where you wish to download binaries. Defaults to CWD.
  -h, --help                      output usage information

```