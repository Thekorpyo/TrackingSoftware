# How hard would it be to build our own Tracker?

Research for [#3](https://github.com/Thekorpyo/TrackingSoftware/issues/3). It feeds the decision "Do we build our own Tracker?" ([#10](https://github.com/Thekorpyo/TrackingSoftware/issues/10)).
Vocabulary follows `GLOSSARY.md`: a **Tracker** turns video into **Tracks**, and **Rules** detect **Events** from those Tracks for a researcher's **Review**.

## Short answer

How hard it is depends on whether identity must hold through crossings.

- **Getting Tracks that are right between crossings is easy.** A hobbyist can build that in days to a few weeks from OpenCV, or from YOLO plus ByteTrack.
- **Keeping each fish's identity through crossings and occlusions is hard, research-grade work.** This is what an Event like "fish A touched fish B" depends on. The open-source state of the art is idtracker.ai v6, which reports about 99.8% accuracy even with crossings included. Matching that would take months.

As a learning project, a Tracker is a good fit. As a way to beat existing Trackers on accuracy, it is not, unless the biologist's videos break their assumptions: reflections, uneven backgrounds, or heavy occlusion.

## What a multi-animal fish Tracker involves

Every mature Tracker breaks the job into the same stages:

1. **Detection or segmentation.** Find each fish in each frame as a blob, box or mask.
   - TRex uses a static background model (min/max, mode or mean of sampled frames) or user-supplied masks [TRex paper]. It now also accepts YOLOv8 detect, segment and pose models for harder scenes [TRex docs].
   - idtracker.ai segments blobs by intensity, optionally with background subtraction [idtracker.ai docs, 2019 paper].
2. **Frame-to-frame association.** Link the detections in one frame to the Tracks from the previous frame.
   - TRex predicts position and speed, then uses tree-based matching with a Hungarian-method fallback [TRex paper].
   - ByteTrack uses a Kalman filter and IoU matching with no appearance model. It recovers occluded objects by also matching low-score boxes [ByteTrack; Ultralytics docs].
3. **Crossing handling.** When fish touch or overlap, the blobs merge.
   - idtracker.ai classifies each blob as either an individual or a crossing. It cuts each Track into *fragments* between crossings [idtracker.ai v6].
   - TRex tries to split overlapping animals by thresholding the background-difference image [TRex paper].
4. **Identity.** Decide which fragment belongs to which fish. This is the hard part.
   - **Motion only:** you get identity switches whenever fish cross. In TRex, tracking alone made about 80% correct decisions with 100 individuals, which is why it adds visual identification [TRex paper]. SLEAP's flow-shift tracking is also motion-based. Its identity switches "propagate over time" and must be proofread by hand [SLEAP].
   - **Appearance:** a network learns what each individual looks like and re-assigns fragments, even for unmarked animals.
     - TRex trains a CNN, using its "uniqueness" score to pick training segments [TRex paper].
     - idtracker.ai v6 uses contrastive learning. It trains a grayscale ResNet18 to an 8-D embedding, with positive pairs from the same fragment and negative pairs from fragments that coexist in time. It then runs K-means into N clusters, assigns each fragment one identity, and resolves crossings afterwards from the identities before and after them [idtracker.ai v6].
5. **Body points (optional).**
   - TRex extracts an outline, a midline and head/tail for bilateral animals [TRex paper].
   - Full keypoints come from pose Trackers. SLEAP reaches about 90% accuracy with about 200 labeled frames [SLEAP]. DeepLabCut's multi-animal mode labeled 5 keypoints on fish [DLC multi-animal].
6. **Export and proofreading.** Write Tracks to CSV or NPZ and fix identity switches in a GUI. Every tool ships one.

## Open building blocks

| Block | What it gives you | Licence | Notes |
|---|---|---|---|
| OpenCV (background subtraction, contours) | Detection on a uniform background | Apache-2.0 | Enough for clean lab tanks |
| Ultralytics YOLO + `model.track()` | Detection, segmentation or pose, plus ByteTrack, BoT-SORT, OC-SORT and others in about 3 lines | **AGPL-3.0** | BoT-SORT's ReID is off by default and its encoders are ONNX-only. ReID training is "under development" [Ultralytics docs]. The AGPL matters for our app's licence |
| ByteTrack / BoT-SORT | Motion-based association | MIT (upstream repos, not verified here) | No identity memory: a swap at a crossing stays swapped |
| SAM 2 | Promptable video masks | Apache-2.0 (code) | The authors say it "can lose track of or confuse objects in crowded scenes" and with "nearby objects with similar appearance". Each object is tracked separately, "without inter-object communication". It runs at 30–44 FPS on an A100 [SAM 2]. Good for labeling data, poor as an identity Tracker for identical fish |
| idtracker.ai v6 internals | Fragments, contrastive identity, crossing resolution | Open source (GitLab; licence not verified here) | The best reference design to study or reuse |
| TRex internals | Fast segmentation, tracking, visual ID, posture | Licence not asserted in the GitHub API | Up to about 256 individuals at 60 Hz without posture. Visual ID handles up to about 100 [TRex paper] |
| SLEAP / DeepLabCut | Keypoints and multi-animal pose | BSD-3-Clause-Clear / LGPL-3.0 | Reuse these rather than build pose estimation |

## Difficulty tiers for a hobbyist

Effort estimates are our own judgment, for one person learning as they go, part-time.

| Tier | What you build | Rough effort | What you get |
|---|---|---|---|
| **0. Wrap** | Run TRex or idtracker.ai and import their Tracks | Days | Their accuracy. Our effort goes into the Review app |
| **1. Classic CV** | Background subtraction, contours, centroids, Kalman filter, Hungarian matching | 1–3 weekends | Good Tracks for a few fish that rarely touch. Identity is lost at every crossing |
| **2. Learned detector + MOT** | Label a few hundred frames, fine-tune YOLO-seg, add ByteTrack or BoT-SORT | 2–6 weeks | Handles messy backgrounds and reflections, if reflections are labeled as negatives. Identity still swaps at crossings |
| **3. Identity through crossings** | Fragments, crossing classifier, contrastive embedding, clustering to N, fragment assignment, crossing resolution | 2–6+ months | Research-grade. Following the idtracker.ai v6 recipe is feasible. Reaching about 99.8% accuracy is not guaranteed |
| **4. Pose** | Keypoints per fish | Reuse SLEAP or DLC | Building our own is out of scope |

A plausible learning path runs from tier 1 to 2 to 3, and each tier produces usable Tracks. Two GLOSSARY concepts help at tier 3:
- A **Rule** could flag likely identity swaps, such as two Tracks meeting and diverging.
- The researcher could **Review** those flagged swaps in the same app.

## Where existing Trackers fail on fish

These are the gaps that would make our own Tracker worth building:

- **Crossings and occlusions.**
  - idtracker.ai v6 degrades when there are fewer than 0.25(N−1) coexisting fragments, roughly when under a quarter of the arena is visible, and it flags this condition. Accuracy with crossings is slightly lower than without (99.78% vs 99.92%) [idtracker.ai v6].
  - An eLife reviewer criticized headline numbers that were reported "without crossings" [eLife reviews].
  - TRex's overlap splitting fails when objects are too small or differ too much in size [TRex paper].
- **Schooling and 3D clutter.** DeepLabCut's authors describe a 14-fish silverside school, with fish hiding each other and leaving the frame. They say "the schooling fish is not a solved problem". Their re-identification added up to 10% MOTA on that dataset [DLC multi-animal]. The 3D-ZeF zebrafish benchmark baseline reached at most 77.6% MOTA [3D-ZeF].
- **Reflections.** idtracker.ai warns that wall reflections "could be mistaken for an actual individual". Its suggested fixes are matte walls, diffuse light, water on both sides of transparent walls, or regions of interest [idtracker.ai video guidelines].
- **Background and lighting assumptions.**
  - Background-model Trackers need a uniform, high-contrast background, even lighting, no shadows, and a constant animal size in pixels [idtracker.ai video guidelines].
  - Backlighting can hide the features that identity depends on [idtracker.ai video guidelines].
  - TRex added YOLO models for exactly these harder scenes [TRex docs].
- **Look-alike objects in foundation models.** SAM 2 confuses nearby objects with similar appearance [SAM 2].
- **Long runtimes.** These have largely been solved. The original idtracker.ai sometimes took days, and one video took nearly two weeks. v6 is on average 44× faster, and 3.9× faster than TRex [idtracker.ai v6].

So the gap where our own Tracker would win is narrow. It is **videos that break the setup assumptions** (reflective tanks, uneven light or background, heavy occlusion), together with **tight integration with Review** so identity swaps get confirmed or denied by a human.

## Open questions

- What do the biologist's videos actually look like? We need the species, the number of fish, the tank and background, reflections, and how often fish touch. This decides whether tier 0 is enough.
- Should "possible identity swap" be a first-class Event type that the researcher Reviews, whatever Tracker produced the Tracks?
- Licences: Ultralytics is AGPL-3.0. idtracker.ai's and TRex's licences still need verifying before any code reuse.

## Sources

- [TRex paper] Walter & Couzin, "TRex, a fast multi-animal tracking system with markerless identification…", eLife 2021;10:e64000. Preprint read: https://www.biorxiv.org/content/10.1101/2020.10.14.338996v1.full
- [TRex docs] https://trex.run/docs/
- [idtracker.ai v6] Torrents, Costa & de Polavieja, "New idtracker.ai: rethinking multi-animal tracking as a representation learning problem…", bioRxiv 10.1101/2025.05.30.657023 (https://www.biorxiv.org/content/10.1101/2025.05.30.657023v1.full); eLife 107602 (https://elifesciences.org/reviewed-preprints/107602)
- [eLife reviews] https://elifesciences.org/reviewed-preprints/107602v1/reviews
- [idtracker.ai docs] https://idtracker.ai/latest/ ; 2019 paper: Romero-Ferrero et al., Nature Methods, https://doi.org/10.1038/s41592-018-0295-5
- [idtracker.ai video guidelines] https://idtracker.ai/en/latest/good_videos/video_conditions.html
- [SLEAP] Pereira et al., Nature Methods 19, 486–495 (2022), https://pmc.ncbi.nlm.nih.gov/articles/PMC9007740/
- [DLC multi-animal] Lauer et al., Nature Methods 19, 496–504 (2022), https://pmc.ncbi.nlm.nih.gov/articles/PMC9007739/
- [SAM 2] Ravi et al., "SAM 2: Segment Anything in Images and Videos" (2024), https://arxiv.org/abs/2408.00714 (Appendix: Limitations)
- [ByteTrack] Zhang et al. (2021), https://arxiv.org/abs/2110.06864
- [Ultralytics docs] https://docs.ultralytics.com/modes/track/
- [3D-ZeF] Pedersen et al., CVPR 2020, https://arxiv.org/abs/2006.08466
- Licences: GitHub API `repos/{owner}/{repo}` licence field (ultralytics/ultralytics, facebookresearch/sam2, talmolab/sleap, DeepLabCut/DeepLabCut, mooch443/trex), checked 2026-12-02.
