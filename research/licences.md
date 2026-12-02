# Which licences constrain what we reuse or bundle?

Research for issue #12. Checked 2026-12-02 against each project's LICENSE file, README, packaging metadata and official licence pages. Not legal advice.

## Question

We're building an open-source (public GitHub), offline desktop app. It imports Tracks from Trackers, overlays them on video, detects Events with Rules, and lets a biologist Review them. We may later build our own Tracker. Which licences limit what we can reuse, and which licence should our app use?

## Three ways to use another tool

- **Bundle**: copy their source into our repo, or ship their code inside our installer as part of our program.
- **Link / import**: `import` their Python package or link their library, so it runs in our process.
- **Separate process**: start their program with `subprocess`/CLI, or ask the user to run it, then read the files it writes.

The GPL FAQ says that separate programs talking over exec, pipes or files are usually *separate works*. Code in the same address space, such as a Python `import`, is "almost surely" one combined program ([GPL FAQ #MereAggregation](https://www.gnu.org/licenses/gpl-faq.html#MereAggregation)). Reading a Tracker's **output files** (CSV, HDF5, `.slp`, `.npz`) does not put their code into our app at all. That is the safest way to integrate.

## Findings

| Tool | Licence (primary source) | Bundle / import into our code | Separate process / read its files | Notes |
|---|---|---|---|---|
| **idtracker.ai** | GPL-3.0-or-later. The LICENSE is the GPLv3 text; `pyproject.toml` classifier says "GPLv3 or later" ([GitLab LICENSE](https://gitlab.com/polavieja_lab/idtrackerai/-/blob/master/LICENSE)) | Yes, if our app is GPL-3.0-compatible (GPL-3.0 or AGPL-3.0) | Yes, no conditions | GitLab's metadata shows "v3.0 only". The packaging says "or later". Either way, GPLv3 works for us. |
| **TRex** | **AGPL-3.0-or-later** since 2025-10-20. The `Application/src/commons` subtree is GPL-3.0 ([LICENSE](https://github.com/mooch443/trex/blob/main/LICENSE), [NOTICE](https://github.com/mooch443/trex/blob/main/NOTICE), [LICENSING.md](https://github.com/mooch443/trex/blob/main/LICENSING.md)) | Only if the combined work follows AGPL-3.0 | Yes | **The earlier note that TRex has no licence is out of date.** LICENSING.md also says "Company use requires a paid commercial license". That condition is extra to the AGPL. See open questions. |
| **DeepLabCut** | LGPL-3.0 ([LICENSE](https://github.com/DeepLabCut/DeepLabCut/blob/main/LICENSE)). The README says it is "primarily" LGPL | Import: yes, from any licence. Copying or modifying their code keeps those files LGPL | Yes | README: "SuperAnimal models are provided for research use only (non-commercial use)". The logo and images are copyrighted. Do not bundle SuperAnimal weights. |
| **SLEAP** | BSD-3-Clause-Clear ([LICENSE](https://github.com/talmolab/sleap/blob/develop/LICENSE)). `sleap-io` is BSD-3-Clause ([repo](https://github.com/talmolab/sleap-io)) | Yes. Keep the notice. Clear BSD gives **no patent licence** | Yes | The README has a commented-out line that says "research/academic use only". It is not part of the current terms. `sleap-io` is the obvious library for reading `.slp` Tracks. |
| **BehaveAI** | AGPL-3.0 ([LICENSE](https://github.com/troscianko/BehaveAI/blob/main/LICENSE)) | Only if the combined work follows AGPL-3.0 | Yes | Built on Ultralytics YOLO, which is also AGPL. |
| **SAM** (segment-anything) | Apache-2.0, for code and model ([LICENSE](https://github.com/facebookresearch/segment-anything/blob/main/LICENSE)) | Yes. Keep LICENSE/NOTICE. Compatible with GPLv3, but not GPLv2 | Yes | The SA-1B dataset has a separate research licence. That only matters if we train on it. |
| **SAM 2** | Apache-2.0, for code **and checkpoints** ([LICENSE](https://github.com/facebookresearch/sam2/blob/main/LICENSE), README "License") | Yes, as for SAM | Yes | Optional `cc_torch` code has its own licence (`LICENSE_cctorch`). Demo fonts are OFL-1.1. |
| **Ultralytics YOLO** | AGPL-3.0, or a paid Enterprise licence ([LICENSE](https://github.com/ultralytics/ultralytics/blob/main/LICENSE), [ultralytics.com/license](https://www.ultralytics.com/license)) | Only if the combined work follows AGPL-3.0 | Yes, as a separate program | Ultralytics says that **trained models** fall under AGPL too, "even if you train your own model from scratch". That is their reading, not settled law, but plan around it. |
| **BORIS** | **GPL-3.0-only** (`pyproject.toml`: `license = "GPL-3.0-only"`, [LICENSE.TXT](https://github.com/olivierfriard/BORIS/blob/master/LICENSE.TXT)) | Only if the combined work can be distributed under GPLv3 | Yes. Reading or writing BORIS project/export files is fine | "Only" means a future GPLv4 could not cover BORIS code. That does not matter for a GPLv3 app. |
| **SimBA** | LGPL-3.0 ([LICENSE](https://github.com/sronilsson/SimBA/blob/master/LICENSE)) | Import: yes, from any licence. Copied or modified files stay LGPL | Yes | The weights are on OSF. Check their terms before bundling them. |
| **napari** | BSD-3-Clause ([LICENSE](https://github.com/napari/napari/blob/main/LICENSE)) | Yes. Keep the notice | Yes | Most permissive in this list. |

### Compatibility rules used

- Permissive (BSD, Apache-2.0, MIT) → can go into an app under any licence. Apache-2.0 fits GPLv3, not GPLv2 ([GPL FAQ #AllCompatibility](https://www.gnu.org/licenses/gpl-faq.html#AllCompatibility)).
- LGPL-3.0 → can be imported or linked from any licence. Changes to the LGPL library itself stay LGPL.
- GPL-3.0 → in-process use makes the whole combined app GPL-3.0.
- AGPL-3.0 → GPLv3 §13 and AGPLv3 §13 explicitly allow combining GPLv3 and AGPLv3 code. The AGPL parts keep their terms, including §13: offer source to *network* users. For an offline desktop app, §13 has almost no practical effect. The real obligation is the same as GPL: ship the source.
- Separate process + file exchange → any licence, including AGPL and non-commercial terms on someone else's tool. We just don't redistribute it.

## Recommendation: GPL-3.0-or-later

- It lets us **import or bundle** everything on the list: GPL code from idtracker.ai and BORIS, LGPL from DLC and SimBA, permissive code from SLEAP, SAM and napari. If needed, it can also be combined with AGPL code from TRex, Ultralytics and BehaveAI.
- It costs us nothing we care about. The app is already public and open source.
- **Default integration:** read Tracker output files, or call Trackers as separate processes. This keeps our licence choice independent of each Tracker. It also avoids pulling AGPL code or non-commercial weights into our installer.
- If we **build our own Tracker on Ultralytics YOLO**, keep it as a separate package or plugin under AGPL-3.0. That keeps the AGPL obligations, including Ultralytics' claim over trained weights, out of the main app. Another option is a permissive detector, such as a SAM 2 (Apache-2.0) based approach.
- Alternatives considered:
  - **MIT/BSD** would let more people reuse *our* code. But then we could not bundle or import GPL code from idtracker.ai or BORIS.
  - **AGPL-3.0** for the whole app adds nothing for an offline tool and would put off some reusers.

## Open questions

1. **TRex's "company use requires a paid commercial license"** clashes with AGPL §7/§10, which forbid adding further restrictions. It probably limits *how they sell support*, not what the AGPL grants. Still, don't promise TRex integration to company users without checking with a@trex.run.
2. **Non-commercial model weights**: DLC SuperAnimal (research-only) and SimBA weights on OSF. Users can download them themselves; we should not bundle them.
3. **Qt bindings**: PySide6 (LGPL) works with any licence. PyQt6 (GPL/commercial) works with GPL-3.0. Choose this in the desktop-stack research.
4. **Ultralytics' claim over trained weights** decides whether a user's own YOLO-trained model must be AGPL. That matters for the "own Tracker" learning project, not for the main app.
