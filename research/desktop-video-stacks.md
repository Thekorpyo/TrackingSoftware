# Desktop stacks for video + Track overlays + frame-accurate seeking

Research for issue #5. It feeds #11 (which tech stack to build v1 on) and #9 (how the Review loop behaves).
Vocabulary follows `GLOSSARY.md`: Track, Event, Review, Tracker, Rule.
Sources were read on 2026-12-02. Claims marked _(assessment)_ are my judgement, not a cited source.

## Short answer

In every stack, **frame-accurate seeking is a decoder problem, not a GUI problem.**
No stock "media player" widget promises to land on frame N: not Qt's `QMediaPlayer`, not the HTML `<video>` element, and not OpenCV's `VideoCapture.set`.
Whatever we pick, we have to own a small decode layer that does three things:

1. builds a frame/keyframe index when a video is opened,
2. seeks to the keyframe before the target and decodes forward to the exact frame,
3. caches decoded frames around the playhead.

Given that, the leaning is **Python + PySide6 (Qt Widgets, overlays drawn with QPainter/QGraphicsView) with PyAV doing the decoding.**
Optionally, add **libmpv** later for smooth real-time playback.
This stack hosts a Python Rule escape hatch for free, can call R through `Rscript`, and has a working precedent in the field: BORIS, the behaviour-coding tool biologists already use, is built on PySide6 + mpv.

## Pitfalls that apply to every stack

| Pitfall | What the primary source says |
|---|---|
| **Seeks land on keyframes** | PyAV's `seek()` defaults to `any_frame=False`. The docs note that "to properly decode video frames you need to start from the previous keyframe", so you seek, then demux and decode forward to the target ([PyAV 19 container API](https://pyav.basswood.io/docs/stable/api/container.html)). mpv's precise seeks "require decoding video from the previous keyframe up to the target position and so can take some time" ([mpv `--hr-seek`](https://github.com/mpv-player/mpv/blob/master/DOCS/man/options.rst)). |
| **Variable frame rate (VFR)** | mpv: "if the video is VFR, framestepping using seeks will probably not work correctly except for the `-1` case" ([mpv `frame-step`](https://github.com/mpv-player/mpv/blob/master/DOCS/man/input.rst)). OpenCV's seek bug is attributed to the fact that "it assumes the video has a constant frame rate" ([opencv#9053](https://github.com/opencv/opencv/issues/9053)). TorchCodec's "approximate" mode is only as accurate as "exact" mode when the video has no VFR and its metadata is correct. Exact mode guarantees "requesting frame i will always return frame i" at the cost of an initial scan of the file ([TorchCodec VideoDecoder docs](https://docs.pytorch.org/torchcodec/0.2/generated/torchcodec.decoders.VideoDecoder.html)). |
| **Frame number ≠ time / fps** | mpv's own `estimated-frame-number` "is only an estimate. (It's computed from two unreliable quantities: fps and possibly rounded timestamps.)" ([mpv input.rst](https://github.com/mpv-player/mpv/blob/master/DOCS/man/input.rst)). Trackers write Tracks keyed by frame index, so the app must map frame index ↔ PTS from a real index, not from fps arithmetic. |
| **B-frames / odd timestamps** | Reports in [opencv#9053](https://github.com/opencv/opencv/issues/9053) (open since 2017, priority: low) tie wrong-frame seeks to B-frames and to negative early DTS (e.g. DaVinci Resolve MP4s). |
| **Long GOPs make stepping backwards slow** | Every backward step re-decodes from the previous keyframe. mpv: backstepping "will perform very expensive work". _(assessment)_ A decoded-frame ring cache is mandatory. Offering an optional "make review proxy" transcode (constant frame rate, short GOP or all-intra) is the robust fallback for pathological files. |

**Consequence for #9 (Review loop):** "jump to Event start" and "step ±1 frame" should go through our indexed decoder, never a time-based player seek.
An Event's frame span is authoritative, and its display time is derived from it.

## Candidate stacks

### 1. Python + PySide6 (Qt) with PyAV (recommended)

- **Video:** Don't use `QMediaPlayer` for review. Its `position`/`setPosition` are "expressed in milliseconds", the class has no frame-step API, and negative playback rates are unsupported ([QMediaPlayer docs](https://doc.qt.io/qt-6/qmediaplayer.html)). Users workaround with ms offsets and report imprecise seeks, e.g. on macOS ([Qt forum](https://forum.qt.io/post/556418)). Instead, decode with PyAV (FFmpeg bindings, explicit keyframe-aware seeking) and paint frames plus Track overlays ourselves with QPainter or QGraphicsView. Avoid OpenCV `VideoCapture` for seeking ([opencv#9053](https://github.com/opencv/opencv/issues/9053)).
- **Optional smooth playback:** Use libmpv. It has a real `frame-step`/`frame-back-step` and `--hr-seek=yes` ([mpv input.rst](https://github.com/mpv-player/mpv/blob/master/DOCS/man/input.rst)). BORIS embeds mpv in PySide6, both via `python-mpv` and via an IPC subprocess (`boris/mpv2.py`, `boris/ipc_mpv.py` in [BORIS](https://github.com/olivierfriard/BORIS); `pyproject.toml` pins `pyside6>=6.10`). License caveat: mpv is GPLv2+ by default and LGPLv2.1+ only if built with `-Dgpl=false` ([mpv Copyright](https://github.com/mpv-player/mpv/blob/master/Copyright)).
- **Many animals:** _(assessment)_ Drawing a few hundred points and lines per frame with QPainter is cheap. The cost is decode, not overlay, and that is handled by the cache. pyqtgraph is an option if plots are needed (BORIS depends on it).
- **Rules escape hatch:** Python Rules run in-process (the existing detection code is Python). R Rules can run as an `Rscript` subprocess with a file contract: Tracks in as CSV/Parquet, Events out. rpy2 is the in-process alternative, but its docs give build guidance only for Linux and macOS, and say "development is done on UNIX-like operating systems" ([rpy2 overview](https://rpy2.github.io/doc/latest/html/overview.html)). BORIS treats rpy2 as an optional extra. _(assessment)_ The subprocess is the safer default on lab Windows machines.
- **Packaging:** Qt lists pyside6-deploy (Nuitka), PyInstaller, cx_Freeze, briefcase and fbs. Only "fbs, cx_Freeze, briefcase, and PyInstaller meet our cross-platform requirement", and "these tools don't offer a mechanism to update your application packages" ([Qt for Python deployment](https://doc.qt.io/qtforpython-6/deployment/index.html)). PyInstaller: "you must install PyInstaller on each platform and bundle your app separately on each". Build on the oldest OS you support. UPX-compressed files can't be code-signed ([PyInstaller usage](https://pyinstaller.org/en/stable/usage.html)). This means a CI matrix with one runner per OS.
- **Risk:** Python startup and bundle size, and the Python decode loop. _(assessment)_ PyAV does decoding in C, so the per-frame Python overhead is small at lab frame rates.

### 2. napari (Python, plugin)

- Its Tracks layer fits Tracks natively: data is `track_id, t, (z), y, x` with a fading tail ([napari Tracks layer](https://napari.org/stable/howtos/layers/tracks.html)).
- Video comes from `napari-video`, which "uses opencv as a backend" via pyvideoreader ([napari-video](https://github.com/janclemenslab/napari-video)), so it inherits the OpenCV seek problem.
- _(assessment)_ napari is an n-D image viewer, not an app shell. An Event list, confirm/deny/comment, and Next would be custom Qt docks inside someone else's app. It's good for prototyping overlays, but a poor fit for a non-technical Review tool. It is also Qt/Python underneath, so it brings no advantage over option 1.

### 3. Tauri (Rust + system webview) or Electron (Chromium) with web video

- **Frame accuracy:** `HTMLMediaElement.currentTime` is time-based. The W3C issue on frame-accurate seeking is still open (status "needs editor"). Commenters report that rVFC improves accuracy but "isn't always perfect", and WebCodecs is named as the route to frame-accurate apps ([w3c/media-and-entertainment#4](https://github.com/w3c/media-and-entertainment/issues/4)). WebCodecs is still a Working Draft (19 Nov 2026) and "does not specify or require any particular codec" ([WebCodecs](https://www.w3.org/TR/webcodecs/)). It decodes only, so we would also have to write or ship a JS demuxer and our own index. That is the same decode layer as option 1, but in a browser sandbox.
- **Tauri's webview differs per OS:** WebView2 on Windows, WKWebView on macOS (frozen on unsupported macOS versions), and WebKitGTK on Linux, where "it is very hard to compile accurate information" ([Tauri webview versions](https://v2.tauri.app/reference/webview-versions/)). On Linux, H.264 playback depends on the user's GStreamer plugins (e.g. gst-libav; [WebKit bug 162133](https://bugs.webkit.org/show_bug.cgi?id=162133)). Seeking large local files through the asset protocol has hung or crashed on files over ~3.5 GiB ([tauri-asset-bug repro](https://github.com/mauritzn/tauri-asset-bug), [tauri#4133](https://github.com/tauri-apps/tauri/issues/4133)). Workarounds are a custom range-aware protocol, or decoding in Rust and pushing frames to the webview.
- **Electron** builds with `proprietary_codecs = true` by default (`build/args/all.gn`). The separate Chromium-branded ffmpeg build has it set to `false` (`build/args/ffmpeg.gn`) ([electron/electron](https://github.com/electron/electron/tree/main/build/args)). So H.264 MP4 plays consistently, but frame accuracy still has the HTML-video problem.
- **Rules:** JS in-process. Python or R would have to run as sidecars ([Tauri sidecar docs](https://v2.tauri.app/develop/sidecar/): one binary per target triple, plus explicit shell permissions).
- _(assessment)_ This route has the best UI tooling, but the worst fit for the core requirement. Frame-accurate review ends up being native decoding behind a web UI, which is two stacks.

### 4. Rust + egui (immediate mode)

- The video crates are thin. `egui-video` requires ffmpeg 6/7, and the project's own notes say seeking can be slow on large streams and "can fail and mess up playback" ([egui-video](https://github.com/n00kii/egui-video)). In practice we would write our own decoder on `ffmpeg-next`, or use a libmpv binding (e.g. egui_sharkplayer).
- Overlays are trivial and fast (immediate-mode painting every frame). It ships as a single native binary per OS, with FFmpeg bundled.
- **Rules:** _(assessment)_ An embedded script language (Rhai/Lua) is foreign to an R user, and embedding Python (pyo3) brings back Python packaging. R would again be a subprocess.
- _(assessment)_ This is the most performant option and the most from-scratch. It's a good learning project, but slower to reach a usable v1.

### 5. Others considered briefly

- **C++ / Qt Quick:** The same Qt caveats as option 1 apply: the FFmpeg backend is the default on desktop and is dynamically linked ([Qt Multimedia](https://doc.qt.io/qt-6/qtmultimedia-index.html)), with no frame-step API. _(assessment)_ It's harder to script, and the biologist's colleagues can't read it.
- **R Shiny desktop:** _(assessment)_ Not pursued. It has the same browser-video limits as option 3, with weaker desktop packaging.

## Comparison

| | Frame-accurate seek/step | Overlay perf (many animals) | Rule scripting | Packaging for a lab | Effort to v1 |
|---|---|---|---|---|---|
| **PySide6 + PyAV (+libmpv)** | Yes, with our indexed decoder | Good | Python native, R via Rscript | PyInstaller/Nuitka per OS, sizeable bundle | Low–medium |
| napari + plugin | No (OpenCV backend) unless replaced | Good (Tracks layer) | Python | Heavy, viewer-shaped | Medium (fighting the shell) |
| Tauri / Electron | No with `<video>`; yes only via WebCodecs + own demuxer, or native decode | Good (canvas/WebGL) | JS; Python/R as sidecars | Good installers; Tauri codec variance on Linux/macOS | Medium–high |
| Rust + egui | Yes, with our own decoder | Excellent | Weak fit for an R user | Single binary + FFmpeg | High |

## Open questions surfaced

1. **What codec, container and GOP do her lab videos use, and is any of it VFR?** This decides whether we need a proxy-transcode step. We need a sample file run through `ffprobe -show_frames`.
2. **Do the Trackers she uses (TRex, idtracker.ai, ...) number frames from decode order with all frames kept, or do they drop or duplicate any?** Frame-index alignment between Tracks and our decoder must be verified per Tracker.
3. **Licensing:** a GPL app (simplest if we bundle GPL mpv/FFmpeg builds) or LGPL-clean builds? This matters for the open-source licence choice.
4. **macOS signing/notarization** needs an Apple developer account. Who pays, and is an unsigned app acceptable to the lab?
5. **R Rule contract:** what file format and columns go in and out of an `Rscript` Rule, and is Parquet (arrow) available on her machine, or should we use CSV?
