## What it does?

This program, when called with no argument, will do the following:

1. Fetch a WOTC endpoint containing URLs pointing to latest msp (or msi) binaries.
2. Download, given user provided options, the preferred binary.
3. Install the chosen binary with `wine msiexec`.

## Launching

Open a terminal, and type `mtgaup`. You should see an installation window inviting you to install the patch after some time:

![Screenshot](https://github.com/jsamr/mtgaup/raw/master/images/mtgaup.png)

## Options

```
  -V, --version                   output the version number
  -I, --info                      scrap binaries available for download
  -E, --env-info                  print environment variables information
  -D, --download                  scrap binaries and download the preferred one
  -p, --patch                     prefer MSP patch to MSI install, if available (default)
  -i, --install                   prefer MSI install to MSP patch, if available
  -d, --download-folder <folder>  specify where you wish to download binaries. Defaults to CWD
  -h, --help                      output usage information
```