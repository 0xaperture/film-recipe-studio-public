# Film Recipe Studio

A personal photography project by Sonny Ayran (Ayran Photography), built to organize digital film simulation recipes, explore camera color aesthetics, and carry a portable recipe book into the field.

**Current release: v1.7** · Python / Streamlit · Local-first · No AI API required

## Overview

Film Recipe Studio brings recipe management and color experimentation together. It supports multiple camera systems rather than being limited to a single manufacturer.

- Create, edit, duplicate, search and favorite recipes; manage camera inventory.
- Import labeled text, JSON or CSV; export JSON and bulk CSV.
- Record test photographs, shooting conditions and adjustments.
- Generate illustrative palettes, extract dominant photograph colors and customize reference swatches.
- Compare recipes, native camera references and target camera aesthetics using palette statistics and Delta E76.
- Publish a mobile-friendly, read-only HTML recipe book to a local or synchronized shared folder.

## Published recipe book

The v1.7 publisher creates three linked pages:

| Page | Purpose |
| --- | --- |
| `FilmRecipeBook.html` | Searchable recipes, favorites and aesthetic comparison |
| `NativeCameraReferenceLibrary.html` | Native reference palettes |
| `CameraColorScience.html` | Recipe-to-baseline comparisons |

Keep all three files together. The reference pages link back to the main book. A compatible local HTML viewer is required on mobile; OneDrive preview may not execute scripts or follow local links.

## Architecture

Python and Streamlit provide the desktop workspace; Pillow handles image processing. JSON stores recipes, camera references and compressed test images. The publisher produces standalone HTML files with relative navigation. OneDrive is optional file synchronization, not a hosted application or transactional database.

## Installation (if application files are distributed)

On Windows, install Python 3.11 or 3.12, extract the application, run `Setup.bat`, then `Launch.bat`. Open `http://localhost:8502`. Configure a dedicated data folder in Settings before creating recipes. Field Notes Studio can run on port 8501 simultaneously. See [user guide](USER_GUIDE.md) for details.

## Scientific limitations

Illustrative palettes are heuristic estimates, not calibrated camera output. Seed reference profiles are hypothetical. Photograph-derived colors depend on the scene, lighting and exposure. Delta E76 measures corresponding swatch differences, not camera emulation accuracy. Camera controls and verification labels are not automatically validated against firmware.

## Project status

This repository documentation describes v1.7. Windows runtime and mobile viewer compatibility have not been independently verified here. No promise of ongoing support is made. See [changelog](CHANGELOG.md), [security notes](SECURITY.md) and [roadmap](ROADMAP.md).

## Author

Sonny Ayran · Ayran Photography · Instagram: [@ayrans](https://www.instagram.com/ayrans/)

This documentation does not grant a license to application source code or photographs. See the repository owner's published license, if any.
