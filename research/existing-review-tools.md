# What do existing review and annotation tools already do?

Research for [#4](https://github.com/Thekorpyo/TrackingSoftware/issues/4), feeding the stack decision in [#11](https://github.com/Thekorpyo/TrackingSoftware/issues/11).
Vocabulary follows `GLOSSARY.md`: **Track**, **Event**, **Review**, **Tracker**, **Rule**.
Researched 2026-12-02. Licences, languages and activity dates come from each repo's GitHub API metadata and LICENSE file unless noted otherwise.

## The bar we are measuring against

Our app has to do five things in one offline desktop tool:

1. Import Tracks from several Trackers. Her lab is fish, so centroid-style Trackers matter: TRex and idtracker.ai, plus pose Trackers such as DeepLabCut and SLEAP.
2. Overlay the Tracks on the video.
3. Detect Events with Rules: GUI Rule types plus a scripting escape hatch.
4. Import external Events.
5. Run the Review loop (Event list → confirm/deny/comment → Next) and export the results.

## Summary table

| Tool | (1) Tracks import | (2) Overlay on video | (3) Rule-based Events | (4) Import Events | (5) Review loop | Licence | Stack | Build on / contribute? |
|---|---|---|---|---|---|---|---|---|
| **BORIS** | No. Only plots up to 2 external time series | No. Static image overlay only | No. Plugins only analyse coded events | Yes: xlsx/ods with time, subject, code, modifier, comment | Partial: manual event log with comments, no confirm/deny queue | GPL-3.0 | Python, PySide6, libmpv | Reference for UX and export. Could act as a stop-gap Review UI. Not a base |
| **SimBA** | Yes: DLC, SLEAP, trk, DeepPoseKit, MARS… (pose) | Yes, as rendered output videos | ROI entry/dwell analysis, ML classifiers. No user Rules | Yes: BORIS, Solomon, BENTO, EthoVision, DeepEthogram, Observer | Partial: "pseudo-labelling" ticks/unticks predicted *frames* | Modified BSD, **academic/research use only** (not OSI open source) | Python, Tkinter | No. The licence and frame-wise ML model don't fit |
| **napari + movement** | Yes: DLC, SLEAP, LightningPose, Anipose, NWB, COCO, VIA-tracks. **TRex and idtracker.ai not yet merged** | Yes: points, tracks (tails) and boxes over video, plus ROI drawing | Not yet. On the roadmap ("events of interest") with open issues for proximity and ROI entry/exit | Planned (issue #1034: BORIS and others) | No | BSD-3-Clause | Python, napari (Qt), xarray | **Strongest build-on / contribute candidate** |
| **idtracker.ai validator** | Its own sessions only | Yes: contours, labels, trails, ROIs | No behaviour Events. Lists *tracking* errors (No id, Miss id, Jump, Dupl) | No | Error-list → click → fix. Closest UX analogue, but for identity errors | GPL-3.0 | Python, PyQt6 | Copy the UX. Not a base |
| **TRex** | Its own output only | Yes: its own viewer | No | No | No (manual identity assignment only) | AGPL-3.0 (commons: GPL-3.0) | C++, own GLFW GUI | No. It is a Tracker we import from |
| **SLEAP GUI** | SLEAP (+ DLC import via sleap-io) | Yes | No | No | Track proofreading (spawn-frame jumps, swap/reassign tracks) | BSD-3-Clause-Clear | Python, PySide6 | No. It is a pose labeller/proofreader |
| **DeepLabCut GUI / napari-deeplabcut** | DLC | Yes | No | No | Keypoint label refinement | LGPL-3.0 | Python, PySide6/napari | No |
| **Anipose** | DLC 2D → 3D | Visualisation of 3D poses | No | No | No | BSD-2-Clause | Python CLI | No. Out of scope (3D triangulation) |
| **JAABA** | Trajectories (its own "trx" format via converters) | Yes | ML classifiers trained from labels. No explicit Rules | No | **Ground-truthing mode**: suggested intervals, label without seeing predictions, accuracy table | GPL-3.0 | MATLAB (compiled, no-MATLAB install exists) | No (MATLAB). Steal the ground-truthing idea |
| **ethograph** (new, 2026) | DLC, SLEAP, LightningPose (via movement) | Shared timeline with video | Segmentation models (DLC2Action, …) | Yes: BORIS, Praat, Audacity… | Not documented | GPL-3.0 | Python, PyQtGraph/pygfx | Watch. Early stage, 3 stars |
| **DeepEthogram** | Raw video (no Tracks) | – | ML | – | Labelling GUI | Harvard **non-commercial, no redistribution** | Python | No (licence) |

None of these tools does (3) and (5) together on top of (1) and (2). Every tool covers at most two or three of the five capabilities. The Rule-based Event detection followed by a confirm/deny Review queue, which is the core of our app, does not exist as a finished product anywhere we looked.

## Per-tool notes

### BORIS (Behavioral Observation Research Interactive Software)
- Purpose: "event logging during video/audio coding and live observations". Runs on Linux, Windows and macOS. [user guide](https://www.boris.unito.it/user_guide/)
- External data: "select one or more external data files to be plotted synchronously with your media". The files are text with a timestamp column. "At this time, only 2 external data series can be plotted". This plots the data as a series; it does not overlay positions on the frame. Up to 8 synchronised players. [observations](https://www.boris.unito.it/user_guide/observations/)
- Overlay: `boris/image_overlay.py` adds a *static image* overlay on the video. It cannot draw Tracks. [source](https://github.com/olivierfriard/BORIS/tree/master/boris)
- Import: `import_observations.py` accepts a `.boris` project or an xlsx/ods sheet whose first row must contain `time, subject, code, modifier, comment`. [source](https://github.com/olivierfriard/BORIS/blob/master/boris/import_observations.py) Our detected Events could therefore be loaded into BORIS, with confirm/deny stored as a modifier and the note in the comment column. That makes a workable zero-code stop-gap, but there is no "Next unreviewed Event" queue.
- Plugins (Python or R) "process coded events" and return results. Nothing says they can create events, so they are not a Rule engine. [plugins](https://www.boris.unito.it/user_guide/plugins/)
- Export is very rich: tabular, aggregated, SDIS/GSEQ, Praat, JWatcher, binary tables, clips and frames around events, transition matrices. [export](https://www.boris.unito.it/user_guide/export_events/) Biologists already know these formats, so they make a good export target for us.
- Stack: PySide6, pyqtgraph, libmpv (`mpv.py`, `ipc_mpv.py`), pandas. [PyPI metadata](https://pypi.org/pypi/boris-behav-obs/json) GPL-3.0, actively maintained (pushed 2026-12-02).

### SimBA (Simple Behavioral Analysis)
- Supervised ML classifiers from pose data, plus ROI analysis. [README](https://github.com/sgoldenlab/simba) Imports DLC (csv/h5), SLEAP, trk, DeepPoseKit and others. [tutorial](https://github.com/sgoldenlab/simba/blob/master/docs/tutorial.md)
- Annotation is **frame-wise checkboxes** over extracted PNG frames. [labelling GUI](https://github.com/sgoldenlab/simba/blob/master/docs/labelling_aggression_tutorial.md) "Pseudo-labelling" pre-fills those checkboxes from classifier output above a threshold. The user then ticks or unticks frames and saves a CSV. [pseudo-labelling](https://github.com/sgoldenlab/simba/blob/master/docs/pseudoLabel.md) This is a Review of predictions, but per frame rather than per Event, and it has no comments.
- Imports third-party behaviour labels from BORIS, Solomon Coder, BENTO, EthoVision, DeepEthogram and Noldus Observer. [third-party annotations](https://github.com/sgoldenlab/simba/blob/master/docs/third_party_annot.md)
- **Licence: "BSD 3-Clause License (Modified for Academic and Research Use Only)"**. This is not an OSI open-source licence, so we cannot build an open-source app on SimBA code. [LICENSE](https://github.com/sgoldenlab/simba/blob/master/LICENSE) The GUI is Tkinter.

### napari + `movement` (Neuroinformatics Unit, SWC)
- `movement` is "a Python toolbox for analysing animal body movements across space and time", BSD-3-Clause, very active. Its napari GUI loads video (via `napari-video`) and Tracks. It shows points, tracks with adjustable tails and heads, and boxes, all synced to a frame slider. You can draw ROIs and save them as GeoJSON, and correct keypoints. [GUI guide](https://movement.neuroinformatics.dev/latest/user_guide/gui.html)
- Loaders registered in source: `DeepLabCut, SLEAP, LightningPose, Anipose, NWB, VIA-tracks, COCO, movement`. [load.py](https://github.com/neuroinformatics-unit/movement/blob/main/movement/io/load.py) **Not TRex or idtracker.ai.** Issue [#308](https://github.com/neuroinformatics-unit/movement/issues/308) "Implement loaders for centroid tracking formats" has been open since 2024-09. A TRex loader PR, [#400](https://github.com/neuroinformatics-unit/movement/pull/400), was closed unmerged. The idtracker loader PR [#944](https://github.com/neuroinformatics-unit/movement/pull/944) is open.
- The roadmap overlaps our app directly: "Annotate time by defining events of interest programmatically and via our GUI", ROI annotation, and "manually correcting predictions". [roadmaps](https://movement.neuroinformatics.dev/latest/community/roadmaps.html) Open issues match our Rule types almost exactly:
  - [#225](https://github.com/neuroinformatics-unit/movement/issues/225) "find frames in which the animal centroids are closer than a certain threshold"
  - [#879](https://github.com/neuroinformatics-unit/movement/issues/879) ROI entry/exit events
  - [#418](https://github.com/neuroinformatics-unit/movement/issues/418) "condition"/event arrays
  - [#1034](https://github.com/neuroinformatics-unit/movement/issues/1034) loading BORIS/Datavyu labels
  - [#550](https://github.com/neuroinformatics-unit/movement/issues/550) "movement GUI plugins" (custom napari widgets)
- Sister package [`ethology`](https://github.com/neuroinformatics-unit/ethology) ("Manage annotation data for your animal behaviour analysis", BSD-3) is about image and bounding-box annotation datasets, not Event Review.
- Gaps for us: no Event model yet, no Review queue, no comments, and no centroid Trackers. napari is an n-D image viewer, so video playback goes through a third-party reader plugin rather than a media player.

### idtracker.ai validator
- Opens an idtracker.ai session and shows "the current video frame with the blob information on top (contours, labels, trails…)". It keeps a **List of errors** of four types (`No id`, `Miss id`, `Jump` with a speed threshold slider, and `Dupl`). "Click an error to show it in the video player", then fix it by interpolating, removing a centroid or reassigning an identity, and save the corrected trajectories. [validator docs](https://idtracker.ai/latest/user_guide/validator.html)
- This is the closest *interaction* model to our Review loop: a generated list, jump to the frame, act. But it works on tracking errors, not behaviour Events, and it has no verdict or comment.
- GPL-3.0 ([GitLab](https://gitlab.com/polavieja_lab/idtrackerai)). PyQt6, qtpy and superqt. [PyPI](https://pypi.org/pypi/idtrackerai/json) It only opens its own sessions, and not sessions saved with `data_policy='trajectories'`.

### TRex
- A Tracker with its own GUI on Windows, macOS and Linux, installed via conda. It renders with GLFW. [install](https://trex.run/docs/install.html) It exports NPZ, CSV and videos. [docs](https://trex.run/docs/) It supports manual identity assignment but has no behaviour Events and no import of other Trackers' Tracks.
- AGPL-3.0, plus GPL-3.0 for `Application/src/commons`. [LICENSE](https://github.com/mooch443/trex/blob/main/LICENSE) In C++. For us it is an input, not a base.

### SLEAP GUI and DeepLabCut GUI
- SLEAP's GUI handles pose labelling and **track proofreading**: "Next Track Spawn Frame", swapping and reassigning tracks with propagation, and a Label QC panel. [proofreading guide](https://sleap.ai/guides/proofreading.html) BSD-3-Clause-Clear, PySide6. [PyPI](https://pypi.org/pypi/sleap/json)
- DeepLabCut: [napari-deeplabcut](https://deeplabcut.github.io/DeepLabCut/docs/napari_GUI.html) handles keypoint annotation and refinement. LGPL-3.0.
- Neither has any notion of behaviour Events. Both are Trackers we import from (sleap-io, BSD-3, already reads many pose formats).

### Anipose
- 3D triangulation of DLC output from multiple cameras, driven from the CLI. BSD-2-Clause. [repo](https://github.com/lambdaloop/anipose) It is not relevant to Review. The repo was last pushed 2026-06.

### JAABA
- Learns behaviour classifiers from labelled frames of trajectory data. [repo](https://github.com/kristinbranson/JAABA), GPL-3.0, MATLAB with a "(No MATLAB)" compiled install. [homepage](https://jaaba.sourceforge.net/)
- **Ground-truthing mode** is worth borrowing as a feature idea. It suggests Random or "Balanced Random" intervals and hides predictions by default "so that they don't bias the users labeling". It then computes a confusion table of manual labels against predictions. [ground-truthing](https://jaaba.sourceforge.net/GroundTruthing.html) This is how you measure a Rule's precision and recall from Reviews.

### Others noted
- **ethograph** ([repo](https://github.com/Akseli-Ilmanen/ethograph), GPL-3.0, created 2026-03): a multimodal timeline GUI (video, pose, audio, ephys) with behaviour segmentation. It imports BORIS, Praat and Audacity labels. "Still in development."
- **BehaviorScope-X** ([repo](https://github.com/farhanaugustine/BehaviorScope-X), AGPL-3.0, 2026): a Qt app for annotating behaviour spans for classifiers. Early stage.
- **DeepEthogram**: Harvard licence forbids redistribution and commercial use. [LICENSE](https://github.com/jbohnslav/deepethogram/blob/master/LICENSE)
- **Generic labelling platforms** (CVAT, MIT; Label Studio, Apache-2.0) are web or server tools with no Tracks import or Rules. They conflict with "offline desktop".

## Verdict: build on, contribute, or start from scratch?

**Build our own app, but reuse open, permissively licensed libraries instead of forking any existing GUI.**

- **No existing application to fork.** BORIS (GPL, event-coding-centric, no Track overlay) and SimBA (non-OSI licence, frame-wise ML) are the closest end-user apps. Both would need their core data model rebuilt around Rule-detected Events and a Review queue.
- **napari + `movement` is the one ecosystem where contributing is realistic.** It is BSD-3, already loads most pose Trackers, already overlays Tracks on video, and its maintainers have open issues for exactly our proximity and ROI Rules, event arrays, BORIS import and GUI plugins. There are two options:
  - (a) Build our app as a napari/`movement` GUI plugin. This is cheapest if we accept napari's image-viewer UX and Python/Qt.
  - (b) Use `movement` (and/or sleap-io) as our I/O and kinematics layer underneath our own UI, and upstream the TRex and idtracker.ai loaders (#308, #944) and the Rule primitives (#225, #879).

  Option (b) keeps the Review UX ours while sharing the hard, commodity part.
- **UX to borrow:** the idtracker.ai validator's error list → click → frame model, JAABA's unbiased ground-truthing and accuracy table, and BORIS's export formats and spreadsheet event import.
- **Licence note for #11:** BSD-3 or MIT dependencies keep every licence option open for us. Reusing code from BORIS, idtracker.ai, JAABA or ethograph forces GPL-3.0, and reusing code from TRex forces AGPL-3.0. Do not copy code from SimBA or DeepEthogram.

## Open questions surfaced
- Do we commit to Python/Qt (napari ecosystem) to make contribution possible, or pick another stack and use `movement` only via file formats? This belongs in #11.
- Should we talk to the `movement` maintainers (e.g. on Zulip or in #418/#550) before building? They may welcome a "Review" plugin, or already have an Event data model in progress.
- TRex and idtracker.ai import is unsolved upstream. We may have to write those loaders ourselves, and upstreaming them would make sense.
- How good is napari video playback for long fish videos (seek speed, real-time play) compared with an mpv-based player like BORIS's? This needs a prototype.
- As an interim, could the biologist start Reviewing with BORIS today, using spreadsheet-imported Events and modifiers for confirm/deny?
