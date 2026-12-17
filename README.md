<div align="center">

<img src="snap/gui/monocurl.png" alt="Monocurl logo" width="128" />

# Monocurl

**Create mathematical animations with live preview.**

[![monocurl](https://snapcraft.io/monocurl/badge.svg)](https://snapcraft.io/monocurl)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architecture: amd64](https://img.shields.io/badge/Architecture-amd64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Monocurl](https://github.com/monocurl/monocurl), a mathematical animation editor with LaTeX rendering.

</div>

---

## Getting Started

<a href="https://snapcraft.io/monocurl"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install monocurl
```

Open Monocurl from your app launcher. Use `monocurl --help` for command-line exports.

## Configure

There are no `snap set` options.

## Limitations

- Open scenes from visible directories in your home. For removable drives, run `sudo snap connect monocurl:removable-media`.
- LaTeX rendering uses the bundled Tectonic engine. The `--system-latex` option requires a native installation.

## Build

```bash
git clone https://github.com/sidalit/monocurl-snap.git
cd monocurl-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/monocurl-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/monocurl/monocurl/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/monocurl-snap/blob/main/LICENSE).
