

<p align="center">
  <img src="assets/tayf-header.svg" alt="TAYF" />
</p>

![TAYF screenshot](assets/TAYF_Scene.png)

> [!WARNING]
> **TAYF is in alpha.** The ray-trace engine has been cross-validated with trusted ray tracers such as Zemax OpticStudio, but I do not recommend using TAYF for academic work or real-world engineering problems yet.

## Introduction

TAYF is an early-stage, non-sequential optical system design program. You build a scene from sources, optics and detectors, trace rays through it, and read the results off the detectors.

Its capabilities are still limited. If you are designing an optical system, use a mature program such as Zemax. If you only need the output of an already defined system, for example the divergence of a collimated beam, TAYF can do that. It is also a good tool for learning ray optics, because you can change the scene and watch the rays respond.

## What TAYF can do

**Ray tracing**
- Non-sequential Monte Carlo ray tracing with Sobol sampling, ray splitting, Fresnel losses and polarization.
- Thin-film coatings, surface scattering and diffraction gratings.
- Glass dispersion from bundled glass catalogs (Schott-style AGF data from CDGM, Corning, Heraeus, Hoya, Nikon-Hikari and others).

**Objects**
- Lenses: standard, aspheric, toroidal and paraxial.
- Sources: point, rectangle, diode, and ray-file sources (Zemax `.DAT` ray files).
- Elements: rectangular and spherical diffraction gratings, polarizers, annular stops.
- Detectors: rectangle, surface, volume, divergence and continuous detectors.

**Analysis**
- Ray count, power, flux density, intensity, divergence, mean wavelength and polarization on detectors.
- A detector viewer with color maps, cross-section cuts, probes, statistics and export.

**Catalogs and CAD**
- Import stock lenses from vendor catalogs (`.ZMF`), such as Thorlabs, Edmund Optics and Newport.
- A 3D layout with basic CAD modelling: sketches, extrusions, cuts, holes, fillets, chamfers, shells and patterns.
- STEP import, and STEP and STL export.

**Application**
- Native desktop UI with a 3D viewport, a section view and a command palette.
- Projects are saved as `.tayf` files, with autosave.

### What TAYF cannot do

- TAYF has no optimization tools yet, so it cannot optimize a system.
- TAYF cannot run a tolerance analysis.



## Install

TAYF runs natively on:

| OS | Architectures |
| --- | --- |
| macOS | Apple silicon, Intel |
| Windows | x64, ARM64 |
| Linux | x64, ARM64 |

It is developed and mostly tested on macOS. TAYF is written mainly in Rust and tested on other OS, so I do not expect major platform-specific errors.

TAYF is shared as a ready-to-run package, not as source code. Download the one for your system:

<!-- Download links point to the ALPHA-0.0.1 GitHub release in MehmetKutsalSarsu/TAYF. -->

| OS | Architecture | Download | How to run |
| --- | --- | --- | --- |
| macOS | Apple silicon | [TAYF-0.0.1-macos-arm64.zip](https://github.com/MehmetKutsalSarsu/TAYF/releases/download/ALPHA-0.0.1/TAYF-0.0.1-macos-arm64.zip) | Unzip and open `TAYF.app` |
| Windows | x64 | [TAYF-0.0.1-windows-x64.zip](https://github.com/MehmetKutsalSarsu/TAYF/releases/download/ALPHA-0.0.1/TAYF-0.0.1-windows-x64.zip) | Unzip and run `Tayf.exe` |
| Windows | ARM64 | [TAYF-0.0.1-windows-arm64.zip](https://github.com/MehmetKutsalSarsu/TAYF/releases/download/ALPHA-0.0.1/TAYF-0.0.1-windows-arm64.zip) | Unzip and run `Tayf.exe` |
| Linux | x64 | [TAYF-0.0.1-linux-x64.tar.gz](https://github.com/MehmetKutsalSarsu/TAYF/releases/download/ALPHA-0.0.1/TAYF-0.0.1-linux-x64.tar.gz) | Extract and run `Tayf` |
| Linux | ARM64 | [TAYF-0.0.1-linux-arm64.tar.gz](https://github.com/MehmetKutsalSarsu/TAYF/releases/download/ALPHA-0.0.1/TAYF-0.0.1-linux-arm64.tar.gz) | Extract and run `Tayf` |

 Find all releases on the [Releases page](https://github.com/MehmetKutsalSarsu/TAYF/releases).

## Open sourcing

TAYF is developed by a second-year physics student who is trying to use LLMs responsibly. Maintaining a large codebase in a language as demanding as Rust takes a lot of time. The project is also not mature, and some of its systems need a complete rewrite. I am not a senior programmer: I am learning with this project, making a lot of mistakes, and learning from them the hard way.

To sum up, the project is not ready to be open source and **does not accept contributions**. I still want to share the program for anyone who would like to try it.

## Roadmap

### Features

- [ ] Object drawing generator
- [x] CAD import (STEP)
- [ ] System-wide plotting

### Optimization

- [ ] Optimization system
- [ ] Variables and operands
- [ ] Local optimization tools
- [ ] Global optimization tools
- [ ] Script-based operands
- [ ] Source sampling for optimization
- [ ] Generative random spawning of the variable space
