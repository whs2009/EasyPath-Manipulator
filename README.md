# EasyPath Manipulator

EasyPath Manipulator is a desktop tool for manually aligning serial whole-slide sections. Place an H&E section on the basal layer, align an IHC or GMS section in a second frame, and export both at the same coordinates. You can also bring PAS and PAS-D sections together, or lay several matched tissue fragments side by side. The originals remain unchanged. No EasyPath Server or Python installation is required to run a packaged download.

## Download the General edition

Download the latest tested General build from [Releases](https://github.com/whs2009/EasyPath-Manipulator/releases/latest). Verify the package with [SHA256SUMS](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/SHA256SUMS). The source archive is not a standalone executable.

| Platform | Release asset |
| --- | --- |
| Windows x86-64 | [EasyPath-Slide-Manipulator-windows-x64.exe](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-windows-x64.exe) |
| macOS Apple silicon | [EasyPath-Slide-Manipulator-macos-arm64.dmg](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-macos-arm64.dmg) |
| macOS Intel | [EasyPath-Slide-Manipulator-macos-x64.dmg](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-macos-x64.dmg) |
| Ubuntu x86-64 | [EasyPath-Slide-Manipulator-ubuntu-x64.AppImage](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-ubuntu-x64.AppImage) |
| Ubuntu ARM64 | [EasyPath-Slide-Manipulator-ubuntu-arm64.AppImage](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-ubuntu-arm64.AppImage) |
| CentOS Stream 9 x86-64 | [EasyPath-Slide-Manipulator-centos-stream9-x64.AppImage](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-centos-stream9-x64.AppImage) ([SHA-256](https://github.com/whs2009/EasyPath-Manipulator/releases/latest/download/EasyPath-Slide-Manipulator-centos-stream9-x64.AppImage.sha256)) |

Use the SHA-256 file in the CentOS row to verify that AppImage, or use the checksum list for the complete release.

Open the executable on Windows, make the AppImage executable on Ubuntu or CentOS, or open the DMG and copy the app to Applications on macOS. Follow your institution's software installation policy.

## What the program creates

Think of a **frame** as a page on a common canvas. Put different stains in separate frames when you want to toggle between corresponding tissue regions. Put multiple fragments in the same frame when you want a single composite layout. Display opacity helps you align the sections; it is not an instruction to bake the preview blend into the output.

| Item | What it contains | What to send |
|---|---|---|
| Source slide | Original scan and its companion files | Keep the complete source set for further editing |
| Project (`.epmap`) | References, crops and geometric placements | Send the project **and** accessible source files to another editor |
| Generated EP or TIFF | Rendered frames on the common canvas | Send the finished output for independent review |
| Generated DICOM WSI | Microscopy instances with required section metadata | Transfer the entire output directory, not one instance |

## Before aligning a case

- Choose a reference section with identifiable landmarks distributed across the tissue. Start with a low-magnification overview, then compare structures at the edges as well as the center.
- Confirm slide orientation, selected planes, scale and color assumptions. A visually plausible central overlap can still leave a distant edge displaced.
- Use a new project and output name for each revision. Project paths may contain sensitive information; do not post real projects or patient screenshots in public issues.

## Verify and share

Reopen the generated stack in [Viewer](https://github.com/whs2009/EasyPath-Viewer), choose a distinctive landmark, and alternate frames with **Shift+Page Up/Down**. Repeat in several regions and inspect clipped borders. Check that each output frame represents the intended section and that its orientation is correct. If only the first section appears, confirm that you added a second **frame**, not another placement on the same frame.

For an editable handoff, reopen the saved project while the original inputs are still accessible. A standalone output is not a substitute for the project. For independent file-by-file format conversion without registration, use [Converter](https://github.com/whs2009/EasyPath-Converter).

## Worked example: align H&E with IHC

1. In **Input**, select both slides. Keep companion files beside the originals, for example the data folder of an MRXS slide. For a supported stack, choose the source plane in the layer tab.
2. Name the **Basal layer** H&E. Choose **Add whole slide**, or **Open** the source and trace a fragment with **Shift+Z**. **Shift+S** saves the crop; **Add segmented region** places it. These polygons are mapping masks, not annotations.
3. Choose **Add frame**, name it IHC, and place the corresponding section. Open **Open manipulation**. Start with the basal overlay at 0.3 and the active frame at 0.5. Drag a shared tissue landmark into position, rotate using the center dot, and check a second landmark away from the first. Right-drag horizontally to scale; double-click a placement to flip horizontally or vertically. Mirror only when the section orientation warrants it.
4. Inspect the same landmarks at higher zoom. The tab preview is read-only; editing happens in the opened manipulation window. The opacity sliders help with alignment and do not blend stains into the exported planes. Adjacent tissue sections need not have the same structures at every location. The tool does not perform deformable registration or establish cell-to-cell correspondence.
5. Repeat with further frames as needed. For H&E/GMS, place GMS in its own frame. For PAS/PAS-D, use PAS as basal and PAS-D as the corresponding frame. Frame order determines output plane order; optional frame distances are project metadata, not verified acquisition spacing.
6. In **Output** there is one **Merged slide**, not a list of independent layers. Open it to inspect the frames and draw a region that covers the tissue of interest. Add the whole merged slide or one or more crops and arrange them. Moving a crop in Output moves all its frames together. Uncovered areas are white. If the underlying bounds change, reset the output layout and select the crops again.
7. **Save project** keeps paths, crops, frame order and placements in an `.epmap` file. It does not embed the pixels. **Generate slide** writes a new output. Reopen it and compare the same landmark across frames before sharing the result.

**Parallel generate** is on by default for EP. It uses the logical CPUs available to the process, reserving six where possible. Turning it off limits generation to two threads. At least one is always used. Both modes verify the finished tiles before publishing. TIFF and DICOM are unchanged. In a project export request, set `"parallel_generate": false` to turn it off.

## Output and input support

| Output | When to choose it |
| --- | --- |
| EasyPath `.ep` | Multi-frame WSI with selectable precision and compression. Defaults: 8 bits/channel, maximum 5% error, JPEG XL distance 4. Use 8 bits and 0% for lossless encoding of the rendered pixels. |
| Pyramidal `.tiff` | Losslessly encoded frames in display order. Suitable for registered crops and montages. |
| DICOM WSI `.dcm` directory | Separate physical-section WSI instances. Supply verified output pixel spacing and each section's acquisition and specimen details. Do not substitute a guessed focal position for a differently stained section. See the [user guide](tools/slide_manipulator/USER-GUIDE.md) for restrictions. |

General reads supported SVS, NDPI, MRXS, BIF, SCN, EP and supported pyramidal/focal TIFF files. Scanner support depends on the specific file and reader. Recognized NDPI can open through OpenSlide; **Philips PixelEngine and Hamamatsu NDP.read are not included**. Native iSyntax input is not provided by General. Recipients with appropriate vendor authorization may contact the **EasyPath core team** through their institutional channel about the separate Hospital Research edition for Windows or Ubuntu x86-64. No Hospital binaries are distributed in this repository.

**Annotations:** Standalone Manipulator maps slide pixels only. It neither edits original annotation sidecars nor transfers them to the output. Use **Manipulate mapping in EasyPath Server** for frame-specific annotation routing, copying, merging, clipping or replacing annotations.

## The four standalone tools

| Task | Application | Result |
|---|---|---|
| Inspect a slide, stack, signal, table or movie | [Viewer](https://github.com/whs2009/EasyPath-Viewer) | Local display and review |
| Mark regions or record observations | [Annotator](https://github.com/whs2009/EasyPath-Annotator) | Companion files beside the source |
| Change a slide's storage format | [Converter](https://github.com/whs2009/EasyPath-Converter) | A new EP, pyramidal TIFF or DICOM WSI output |
| Align serial sections or arrange fragments | [Manipulator](https://github.com/whs2009/EasyPath-Manipulator) | A registered multi-frame slide or montage |

Download the **application** for your operating system, not GitHub's source ZIP. Each packaged tool runs locally without an EasyPath account. Keep originals and companion files together. Use a writable destination for outputs, and treat images, metadata, annotations and exported views as sensitive data.

## Build and verify

The [General workflow](.github/workflows/general.yml) builds the C++17/FLTK UI natively on each target. Run `python packaging/prepare.py` to materialize the pinned public [Viewer](https://github.com/whs2009/EasyPath-Viewer) reader and [Converter](https://github.com/whs2009/EasyPath-Converter) writer; install the pinned build requirements in an isolated Python 3.12 environment, then run `python packaging/build.py` (use Xvfb on headless Ubuntu). Tests use synthetic slides, reopen generated files, compare pixels across frames, and check that existing outputs cannot be overwritten.

EasyPath-authored public code is licensed under [Apache-2.0](LICENSE). Third-party libraries retain their own licenses and notices. This license does not apply to the private server or proprietary scanner SDKs.
