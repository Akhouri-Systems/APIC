<div align="center">

<img src="assets/readme/hero.svg" alt="APIC - Advanced Image Processing Center" width="100%">

<br><br>

<a href="#"><img src="assets/readme/download.svg" alt="Download APIC for Windows" width="640"></a>

<br>

<a href="https://github.com/Akhouri-Systems/APIC/stargazers"><img src="https://img.shields.io/github/stars/Akhouri-Systems/APIC?style=for-the-badge&label=STARS&labelColor=000000&color=ffffff" alt="Stars"></a>
<a href="https://github.com/Akhouri-Systems/APIC/forks"><img src="https://img.shields.io/github/forks/Akhouri-Systems/APIC?style=for-the-badge&label=FORKS&labelColor=000000&color=ffffff" alt="Forks"></a>
<a href="https://github.com/Akhouri-Systems/APIC/releases"><img src="https://img.shields.io/github/downloads/Akhouri-Systems/APIC/total?style=for-the-badge&label=DOWNLOADS&labelColor=000000&color=ffffff" alt="Total downloads"></a>
<img src="https://img.shields.io/badge/PLATFORM-WINDOWS-000000?style=for-the-badge&labelColor=000000&color=ffffff" alt="Windows">
<img src="https://img.shields.io/badge/BUILT%20WITH-PYTHON%20%2B%20PYQT6-000000?style=for-the-badge&labelColor=000000&color=ffffff" alt="Python and PyQt6">

<br><br>

**[Why APIC](#why-apic)** &nbsp;·&nbsp; **[Colour](#colour-science)** &nbsp;·&nbsp; **[Editing](#editing-suite)** &nbsp;·&nbsp; **[Formats](#develop--formats)** &nbsp;·&nbsp; **[Export](#export--privacy)** &nbsp;·&nbsp; **[Batch](#batch--search)** &nbsp;·&nbsp; **[Engine](#engine)** &nbsp;·&nbsp; **[Specs](#spec-sheet)** &nbsp;·&nbsp; **[Build](#build-from-source)**

</div>

<br>

<img src="assets/readme/stats.svg" alt="APIC by the numbers" width="100%">

<br>

<img src="assets/readme/app.svg" alt="APIC editor interface" width="100%">

<br>

<img src="assets/readme/h01.svg" alt="01 Why APIC" width="100%" id="why-apic">

<img src="assets/readme/bento.svg" alt="Six ideas APIC is built around" width="100%">

<br>

<img src="assets/readme/h02.svg" alt="02 Colour science" width="100%" id="colour-science">

APIC treats colour as a first-class citizen. Pixels stay in floating point from the moment a file opens until the single, final quantisation on export, and every profile you open is kept, not flattened.

| | |
|:--|:--|
| **16-bit float pipeline** | All adjustments run in float maths with one rounding step at export. Smooth gradients stay smooth. |
| **Real ICC profiles** | Adobe RGB, Display P3, ProPhoto and Rec.2020 are generated as proper ICC profiles, alongside sRGB and any embedded or custom profile you load. |
| **Convert or Assign** | Convert between spaces with rendering intent control, or assign a profile to untagged images. Two different jobs, two different tools. |
| **Soft proofing** | Preview how an image will look on another device or paper, with a gamut warning for colours that will not survive the trip. `Ctrl+Shift+Y` |
| **CMYK export** | Output CMYK to JPEG and TIFF for print workflows. |
| **Monitor-aware display** | Set your display profile and see colour the way it will actually land. `Ctrl+Shift+K` |
| **Deep-colour saves** | 16 bits per channel is preserved on export to formats that can hold it. |

<br>

<img src="assets/readme/h03.svg" alt="03 Editing suite" width="100%" id="editing-suite">

| | |
|:--|:--|
| **Layers** | Pixel layers with **18 blend modes**: Normal, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Colour Dodge, Colour Burn, Linear Burn, Linear Dodge, Difference, Exclusion, Hue, Saturation, Colour and Luminosity. |
| **Masks & selections** | Layer masks and selections with adjustable feather, plus select all, deselect and invert from the keyboard. |
| **Curves** | Full RGB and per-channel curve editor. |
| **HSL mixer** | **8-band** hue, saturation and luminance control for surgical colour work. |
| **Tone & light** | Exposure, brightness, contrast, gamma, levels, highlights and shadows, vibrance, saturation, temperature. |
| **Retouching** | Clone, heal, spot heal, red-eye removal and liquify, as brush strokes you can undo. |
| **Detail** | Gaussian blur, unsharp mask, denoise, pixelate, vignette and lens tools. |
| **Text & overlays** | Text overlay, image overlay and borders, composited on layers. |
| **Geometry** | Crop, rotate with selectable resampling (nearest, bilinear, bicubic, Lanczos), flip and resize. |
| **Auto Enhance** | One click applies levels, white balance and vibrance as ordinary editable steps. Nothing is baked in. |
| **Split view** | Drag a divider across the canvas and compare before and after on the same image. |
| **Undo and redo** | Step back and forward through your edits. `Ctrl+Z` / `Ctrl+Shift+Z` |

Nothing is destructive. Your original file is never written to unless you tell it to be.

<br>

<img src="assets/readme/h04.svg" alt="04 Develop and formats" width="100%" id="develop--formats">

| Group | Formats |
|:--|:--|
| **Everyday** | PNG, JPEG, WebP, BMP, GIF, ICO |
| **Pro & print** | TIFF, JPEG 2000, TGA, DDS |
| **Next-gen** | AVIF, HEIC / HEIF, JPEG XL |
| **Camera RAW** | Develop straight from the sensor data with white balance, exposure, highlight recovery and noise reduction |
| **Photoshop** | PSD and PSB, with layers |
| **Projects** | `.apic` project files that keep layers, masks, text and edit history, protected by an integrity hash |

Open formats are detected at startup, so the app only offers what your machine can really read and write.

<br>

<img src="assets/readme/h05.svg" alt="05 Export and privacy" width="100%" id="export--privacy">

### Smart Export and Format Advisor

Stop guessing quality sliders. Smart Export encodes the real file in the background and shows you the result next to the original, with the exact size on disk.

- **Format Advisor** measures PSNR for each candidate format and recommends the smallest file that still looks identical.
- **Target size** mode finds the best quality that fits under a byte budget, handy for upload limits.
- **Presets** for Web, Social media, Email attachment and more, shared with Batch Studio.
- Control over chroma subsampling, lossless modes, longest-side limits (never upscales) and metadata stripping.

### Privacy Inspector

Before a photo leaves your machine, APIC shows you what it is carrying: GPS coordinates, camera make and serial number, owner name, software and timestamps. One switch removes it all on export, including from RAW-derived files.

<br>

<img src="assets/readme/h06.svg" alt="06 Batch and search" width="100%" id="batch--search">

### Batch Studio `Ctrl+3`

Apply a preset, resize, convert, rename with templates and strip metadata across a whole folder in a single pass. Runs on parallel workers with live progress, handles name conflicts safely (rename, skip or overwrite, never your source) and can be cancelled at any moment.

### Search `Ctrl+4`

Scan a folder tree, recursively if you like, and browse every image as a thumbnail with its size and dimensions. Send results straight into the editor or into a batch.

### Command palette `Ctrl+K`

Every action in APIC is one keystroke away. Type what you want to do and press Enter.

<br>

<img src="assets/readme/h07.svg" alt="07 Engine" width="100%" id="engine">

APIC ships with two interchangeable processing engines that are tested against each other.

| | |
|:--|:--|
| **OpenCL GPU engine** | Every operation has a kernel. Runs on NVIDIA, AMD and Intel GPUs. |
| **CPU reference engine** | NumPy-based, bit-for-bit comparable. It is the ground truth the GPU path is tested against. |
| **Automatic fallback** | If an image does not fit in VRAM, or the driver throws any error, APIC switches to the CPU engine instantly and keeps going. You never see a crash dialog for it. |
| **Large images** | A default safety ceiling of **250 megapixels** protects against decompression bombs while still opening serious panoramas. |
| **Smart caching** | Re-renders only what changed so sliders stay live. |
| **Crash-safe** | Atomic file writes, autosave and session recovery. |
| **Responsive UI** | Heavy work runs on background workers; the interface never freezes. |
| **Tested** | **314 automated tests** across **16,000+ lines** of Python. |

<br>

<img src="assets/readme/h08.svg" alt="08 Spec sheet" width="100%" id="spec-sheet">

| Category | Specification |
|:--|:--|
| **Processing precision** | 16-bit per channel, float pipeline |
| **Colour management** | ICC profiles for sRGB, Adobe RGB, Display P3, ProPhoto, Rec.2020 and custom; convert, assign, soft proof, gamut warning, CMYK |
| **Acceleration** | OpenCL (NVIDIA / AMD / Intel) with automatic CPU fallback |
| **Maximum image size** | 250 MP (default ceiling) |
| **Layers** | Pixel layers, masks, 18 blend modes |
| **Colour tools** | RGB and per-channel curves, 8-band HSL, levels, temperature, vibrance |
| **Retouching** | Clone, heal, spot heal, red-eye, liquify |
| **Input formats** | PNG, JPEG, WebP, BMP, GIF, ICO, TIFF, JPEG 2000, TGA, DDS, AVIF, HEIC/HEIF, JPEG XL, PSD/PSB, Camera RAW |
| **Output formats** | Everything your installed codecs can write, plus CMYK JPEG and TIFF |
| **Export tools** | Smart Export, Format Advisor (PSNR), target file size, presets, Batch Studio |
| **Privacy** | Metadata inspector and one-click stripping, zero telemetry, no network access, no accounts |
| **Projects** | `.apic` with layers, masks, text and history, hash-verified |
| **Reliability** | Atomic writes, autosave, crash recovery, cancellable batch jobs |
| **Interface** | Black and white UI, command palette, split view, histogram, full keyboard control |
| **Codebase** | Python, PyQt6, NumPy, Pillow, OpenCL |
| **Quality** | 314 tests |

<details>
<summary><b>Keyboard shortcuts</b></summary>

<br>

| Action | Shortcut | Action | Shortcut |
|:--|:--|:--|:--|
| Open | `Ctrl+O` | Command palette | `Ctrl+K` |
| Save project | `Ctrl+S` | Export | `Ctrl+E` |
| Save as | `Ctrl+Shift+S` | Batch Studio | `Ctrl+3` |
| Undo | `Ctrl+Z` | Search | `Ctrl+4` |
| Redo | `Ctrl+Shift+Z` / `Ctrl+Y` | Fit to window | `Ctrl+0` |
| Select all | `Ctrl+A` | Zoom in / out | `Ctrl+=` / `Ctrl+-` |
| Deselect | `Ctrl+D` | Soft proof | `Ctrl+Shift+Y` |
| Invert selection | `Ctrl+Shift+I` | Display profile | `Ctrl+Shift+K` |

</details>

<br>

<img src="assets/readme/h09.svg" alt="09 Platforms" width="100%" id="platforms">

<img src="assets/readme/platforms.svg" alt="Windows available, Linux in development, macOS planned" width="100%">

<br>

<img src="assets/readme/h10.svg" alt="10 Build from source" width="100%" id="build-from-source">

```bash
git clone https://github.com/Akhouri-Systems/APIC.git
cd APIC
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
python main.py
```

Optional codecs unlock more formats: `pillow-heif` for HEIC/HEIF, `pillow-avif-plugin` for AVIF and `pillow-jxl-plugin` for JPEG XL. GPU acceleration needs `pyopencl` and a working OpenCL driver; without them APIC simply runs on the CPU engine.

```bash
python -m pytest              # run the test suite
pyinstaller apic.spec         # package a standalone build
```

<br>

<div align="center">

<a href="https://github.com/Akhouri-Systems/APIC"><img src="assets/readme/badge-most-downloaded.svg" alt="Most downloaded product of Akhouri Systems" width="560"></a>

<br>

<a href="https://github.com/Akhouri-Systems/APIC/releases"><img src="https://img.shields.io/github/downloads/Akhouri-Systems/APIC/total?style=for-the-badge&label=TOTAL%20DOWNLOADS&labelColor=000000&color=ffffff" alt="Total downloads"></a>
<a href="https://github.com/Akhouri-Systems/APIC/stargazers"><img src="https://img.shields.io/github/stars/Akhouri-Systems/APIC?style=for-the-badge&label=STARS&labelColor=000000&color=ffffff" alt="Stars"></a>
<a href="https://github.com/Akhouri-Systems/APIC/forks"><img src="https://img.shields.io/github/forks/Akhouri-Systems/APIC?style=for-the-badge&label=FORKS&labelColor=000000&color=ffffff" alt="Forks"></a>

</div>

<br>

<img src="assets/readme/footer.svg" alt="An Akhouri Systems product" width="100%">
