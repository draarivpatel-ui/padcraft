# PadCraft Devpost Submission

## Elevator pitch

PadCraft is an offline browser workstation that turns one normalized macropad configuration into inspectable PCB copper, manufacturing files, mechanical CAD, and firmware. It makes a custom RP2040 macropad understandable before a builder commits to fabrication.

## Links

- Live Demo: https://aariv.xyz/padcraft/
- Repository: https://github.com/draarivpatel-ui/padcraft

## 60-second judge demo script

- 0-8 seconds: Open the live demo and click **Run 30s Judge Demo** above the fold. The proof card loads the 48-key stress test, runs the live PCB solver and 0.2 mm DRC clearance audit, verifies the 25 artifact manifest, and shows a PASS verdict with the manifest SHA-256.
- 8-18 seconds: Hover a gold pad in the PCB canvas. The inspection line identifies its component, pad number, net, coordinates, and drill or SMD size. Click the pad to isolate that net and highlight its copper.
- 18-28 seconds: Use **Isolate net** and the **Airwires** toggle. Point to the routing meter, **Independent export checks**, and **Design rule audit**; dashed airwires honestly show connections left for KiCad rather than claiming a production pass.
- 28-38 seconds: Click **Studio control**, then edit one **Layer 0 shortcuts** cell. Open **Inspect generated source** and choose `kb.py` or `qmk/studio_control/keymaps/default/keymap.c` in the **Artifact** selector; both firmware formats regenerate from the same matrix.
- 38-48 seconds: Click **Download design bundle**. The ZIP contains a KiCad 8 board, seven Gerber layers, plated and non-plated Excellon files, closed STL, OpenSCAD source, KMK and QMK firmware, BOM, DRC, layout proof, and verification reports.
- 48-56 seconds: In **DFM and matrix scaling lab**, click **Seal current design**, then **Verify digest** and **1-unit tamper demo**. The same SHA-256 digest appears across the page and JSON, CSV, and Markdown surfaces; the one-key tamper is rejected.
- 56-60 seconds: Click **Run in-page self-tests**. The lab reports 24/24 deterministic checks passing.

## Inspiration

A custom macropad should be a small hardware project, yet its decisions spread across a PCB editor, mechanical CAD, a pin spreadsheet, manufacturing exports, and firmware. Changing the number of keys can silently desynchronize those files. PadCraft was inspired by the need for one inspectable source of truth that shows how a shortcut becomes a switch, a diode, a net, and a physical opening.

## What it does

PadCraft turns rows, columns, key pitch, switch type, rotary encoder options, sensor headers, GPIO allocation, and shortcuts into 25 coherent artifacts entirely in the browser. Four showcase buttons demonstrate the range immediately: Studio control, Sensor console, Pocket instrument, and the 48-key stress test. A one click judge demo above the fold loads the largest showcase and returns a live proof verdict for the PCB solver, DRC clearance audit, artifact manifest, and design rule audit. The canvas supports pad inspection, net isolation, layer visibility controls, keyboard navigation, and an honest routing-progress meter. A deterministic DFM lab benchmarks presets, plots matrix scaling against GPIO use, and seals proof briefs with SHA-256.

## How we built it

The core is dependency-free JavaScript shared by the browser and a Node command-line interface. One clamped configuration feeds deterministic GPIO allocation, diode topology, component placement, mechanical geometry, and every file writer. The STL mesher uses conforming slab geometry with 48-segment circular bores. Exporters write KiCad S-expressions, RS-274X Gerbers, Excellon drills, OpenSCAD, KMK, and QMK source, then parse or validate the emitted text. A small UTF-8 ZIP writer with CRC32 packages the complete project locally.

## Challenges

The hardest defects were hidden behind convincing previews. Gerber headers, pad membership, copper layer separation, drill slots, and board profiles all needed a real export model rather than visual approximation. Compact matrices exposed controller overlap and footprint-specific hole placement. Closed STL output required conforming shared boundaries and numerical volume checks. The interface also had to distinguish export validity from unfinished routing so a clean-looking board would not overclaim manufacturability.

## Accomplishments

- One live configuration produces a portable PCB, mechanical design, manufacturing bundle, and firmware project with no runtime dependency or build step. The judge demo compresses that proof into a single above the fold PASS card.
- The largest showcase generates 48 keys, 105 KiCad footprints, 396 KiCad pad instances, 300 drill and slot operations, and 4,752 closed STL triangles.
- Every showcase produces 25 artifacts, including seven Gerber layers and separate plated and non-plated drill files.
- Export round trips parse real emitted KiCad, Gerber, Excellon, STL, KMK, QMK, BOM, and verification content instead of checking only that files exist.
- The README reports 505 passing tests with zero failures and zero skips, including DOM behavior, hostile input, geometry sweeps, ZIP structure, lab verification, and print/mobile accessibility regressions.
- The DFM lab runs 24 in-page deterministic checks and detects a one-unit proof-brief tamper.

## What we learned

Generated engineering artifacts need consumer-style validation: write the file, parse it back, and compare it with the source model. We also learned that honest incomplete states build trust. Showing the remaining controller and peripheral airwires is more useful than displaying an unconditional pass, especially when the next step belongs in KiCad.

## What's next

The next engineering steps are obstacle-aware routing to the Pico, native CAD consumer validation, editable component placement, richer silkscreen labels, enclosure cable openings tied to the selected module, and a physical build that verifies switch fit, encoder feel, and manufacturing tolerances.

## AI assistance disclosure

AI pair-programming tools assisted with implementation drafting, code review, regression-test design, and documentation editing. The author directed the architecture, reviewed the changes, and retained responsibility for the final artifact and its verification.

## Local verification

Run the exact verified test command from the repository root with Node 22 or newer:

```sh
npm test
```

`package.json` expands that command to `node --test --test-reporter=spec test.js ui-test.js drc-test.js pad-lab.test.js print-craft.test.js`.
