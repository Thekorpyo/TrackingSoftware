# TrackingSoftware

Software for checking animal-tracking data against the video it came from: import tracks, detect behavioural events, and have a researcher confirm or deny each one.

## Language

**Track**:
The positions of one tracked animal over the frames of a video.
_Avoid_: Trajectory, path, raw data

**Event**:
One detected occurrence of a behaviour of interest over a span of frames, involving one or more animals and optionally an object or zone (e.g. fish–fish contact, fish approaching an object, fish entering a region).
_Avoid_: Impact, interaction (too narrow: not every Event involves two animals)

**Review**:
A researcher's verdict on one Event (confirmed or denied), with an optional comment.
_Avoid_: Validation, annotation

**Tracker**:
Software that turns video into Tracks (e.g. TRex, idtracker.ai, DeepLabCut, or our own).
_Avoid_: Tracking software (ambiguous with this project)

**Rule**:
A user-configurable definition of a behaviour that detects Events from Tracks (e.g. "two animals closer than X for at least N frames").
_Avoid_: Filter, detector, script
