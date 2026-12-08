# Day 21 — G01 submission

## Re-run the data checks

Run these commands from the repository root. They use the cleaned annotation-only ZIPs and the submitted manifest. The checker flags are review prompts, not ground truth.

```sh
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/overlap --out work/overlap
python -m dms_lab compare --ref work/before --pred work/overlap --intersect --out submission/qc/agreement.json
python -m dms_lab demo rehearse --mode offline
```

`dms_lab` version: **1.1.0**. Guideline: **dms-lab-v1.1**. CVAT versions recorded in handoff notes differ: **2.74.1** for A and **2.83.0** for C; the c2 and overlap export versions were not recorded. Offline rehearsal uses synthetic fixtures and is not a live CVAT result.

## Contributions

| Member code | Contribution |
|---|---|
| A | Annotated c1 state and landmark data; self-checked c1 exports. |
| B | Annotated c2 state and landmark data; supplied the c2 export pair for group QC. |
| C | Annotated c3 state and landmark data; self-checked c3 exports. |
| D | Created the independent c1-r2 overlap annotation for comparison. |
| Quang | Prepared the group manifest, normalized and checked the merged exports, and coordinated reviewer decisions and QC records. |

The completed QC form and checked-sample decision are in `qc/qc_form.csv` and `qc/qc_summary.json`. See `report.md` for the sample scope, adjudications, and limits of the decision.
