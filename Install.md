## With NPM

[![](https://img.shields.io/npm/v/mtgaup?style=flat-square)](https://www.npmjs.com/package/mtgaup)

*Note: you can update to latest with the same command*

```
npm install -g mtgaup
```

## Build and install from source

**You must have `node` and `npm` installed on your system.**

```
git clone https://github.com/jsamr/mtgaup.git
cd mtgaup
make
make install
```

## How to install node and npm (for newbies)

Open a terminal, and type:

```
whereis node
```

If the result is `node:`, you must install node. Otherwise, you should see the path of the binary.
Repeat the same for `npm`.

Installing `node` and `npm` largely varies on your package manager which is distro-dependant:

- On mac, install it with [`brew`](https://brew.sh).
- On Debian and derivatives (steamos, ubuntu), `sudo apt-get install node npm`.
- On Arch Linux and derivatives (Majaro), `sudo pacman -S node npm`.
- On other Linux distros, find your package manager and install commands.