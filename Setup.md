## Prerequisites

You need two environment variables set on your session:

- `MTGA_WINE_PREFIX`, the wine prefix for MTGA install.
- `MTGA_WINE_BINARY`, the wine binary used for MTGA.

## How to find appropriate values for environment variables ?

### Lutris
| Env                | How to find                                                                                                                                                                                                                                                                            | Likely value                                                           |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| `MTGA_WINE_PREFIX` | Lutris → Select MTGA → Configure (gear icon) → Game options → Wine Prefix.                                                                                                                                                                                                             | `$HOME/Games/magic-the-gathering-arena`                                |
| `MTGA_WINE_BINARY` | Considering the likely value, you must change `tkg-unity-4.1-x86_64` with any version available at Lutris → Select MTGA → Configure (gear icon) → Runner options → Wine version. If you use a custom wine version, or the system wine version, you should change this env accordingly. | `$HOME/.local/share/lutris/runners/wine/tkg-unity-4.1-x86_64/bin/wine` |

## Wine

| Env                | How to find                                                                              | Likely value   |
|--------------------|------------------------------------------------------------------------------------------|----------------|
| `MTGA_WINE_PREFIX` | Largely depends if you use system-wide wine version, or a wrapper such as Game On Linux. | `$HOME/.wine/` |
| `MTGA_WINE_BINARY` | Largely depends if you use system-wide wine version, or a wrapper such as Game On Linux. | `wine`         |

## How to set environment variables

Either on mac or linux, you should export variables in a script that will be launch when your (user) session opens.
The instructions, given that you replace values with the ones found in previous section:

```bash
export MTGA_WINE_PREFIX="$HOME/Games/magic-the-gathering-arena"
export MTGA_WINE_BINARY="$HOME/.local/share/lutris/runners/wine/tkg-unity-4.1-x86_64/bin/wine"
```

The file in which you would put such exports depends on your shell. It is likely bash, in which case you should create a file named `.bash_profile` in your `$HOME` directory, and put those two lines there. If you don't want to logout / login again to have those variables set, just type the following in a terminal:

```
source ~/.bash_profile
```

And to test if the values are available:

```
echo $MTGA_WINE_PREFIX
```
should print the value of the variable.
