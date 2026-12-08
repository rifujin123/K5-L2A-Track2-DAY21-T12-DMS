# G01 annotation and QC report

## Scope and results

The package contains before and after state/landmark exports for c1, c2 and c3, plus an independent c1-r2 overlap export. The complete after set normalized to 1,440 state frames, 4 events, 12 faces and 600 landmark points with no normalization issues. The after checker found 3 review flags and no blockers or errors: one partial event at the end of c1 and two c2r eye visibility clusters. These flags were reviewed; they are not automatically confirmed annotation errors.

Before-to-after comparison found 40 differing state frames out of 1,440 and 26 differing landmark points out of 600 (NME 0.0009295). Three events matched (F1 1.0); one pending boundary event was excluded. These are change/agreement measures, not accuracy against gold. The c2 update from `unknown` to `road` accounts for 25 of the state differences from the prior after export; the other after labels are unchanged.

For the c1/c1-r2 overlap, 429 of 480 frames had at least one state difference. The matched eye-closure events had F1 1.0. Six of 150 landmark points exceeded the comparison tolerance (NME 0.0088). Agreement does not establish correctness.

## Cases reviewed

- **c1 clip end:** eyes remain closed through frames 468–479, but the 12-frame event is cut by the clip boundary. It remains partial/pending and is not counted as a positive event.
- **c2r sunglasses:** the two brow clusters are marked `outside` with reason `sunglasses`. Quang reports that some eye contour remains visible through the lenses, so estimable eye points remain `occluded`; the two `VISIBILITY_MIN` flags are recorded as false positives.
- **c2 gaze, frames 55–79:** all 25 frames were reviewed locally. Eyes remain open and forward-facing throughout, so after is set to `gaze=road`, `review_reason=none`, and `can_review=false`.
- **c1-r2 mouth, frames 71–109:** the two annotators use `talk` and `other_open`. The group adjudication convention is visual-only: use `talk` for repeated speech-like mouth articulation across a sequence; use `other_open` for an open pose without repeated articulation; keep sustained yawns under `yawn`. Frames 71, 80, 90, 100 and 109 show repeated changing mouth shapes, so `talk` is the selected reference. This describes visible motion and makes no claim about audio. The independent r2 ZIP remains unchanged for agreement evidence.
- **c1-r2 inner-lip points:** for six differing points across three anchors, c1 was selected because those coordinates sit on the inner lip contour; r2 falls toward the outer lip edge.
- **c3 yawn:** the reviewed event spans frames 282–311, exactly 30 frames at 30 fps.

## QC status and limits

The reviewer log has 38 entries: 31 `confirmed`, 4 `fixed`, 3 `false_positive` and 0 `unresolved`. Confirmed entries refer to reviewed before/overlap issues; they do not describe the final after sample. The QC sample covered 71 video frames (including all 25 c2 gaze frames), all 12 landmark anchors / 600 points, and all 4 events. Before had 25 confirmed state-frame errors and 10 landmark-point errors in this flag-focused sample, so its decision is **Rework (batch)**. After had 0 confirmed errors in every layer, so its decision is **Release on the checked sample**. The sample is targeted at flagged intervals and is not a population accuracy estimate.

Before/after/overlap ZIPs were checked after removing CVAT task/job IDs and local URLs from their metadata; normalized labels and coordinates are unchanged apart from the requested c2 gaze correction. The original handoff exports were left untouched. The filled 54-row QC form and machine-readable decisions are in `submission/qc/qc_form.csv` and `submission/qc/qc_summary.json`.

The result is a reviewer decision for this checked sample only. The offline rehearsal is a synthetic pipeline check, not a live CVAT result or an accuracy claim. The c2 and overlap CVAT source versions were not recorded in the handoff notes and are marked as unknown in the README.
