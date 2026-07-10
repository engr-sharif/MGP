# Bakersfield MGP Field Hub — publish guide

**This folder IS the repo.** `index.html` (the hub) + `files/` (60 field documents: figures, COCs r2, labels,
air forms/SOPs, cal certs, soil trackers, waste manifests, stormwater forms, H&S templates) + this README.

## One-time publish with Claude Code (from this folder)
```
# in  ...\PG&E Bakersfield MGP Remediation\16_Field_Website
rmdir /s /q .git        # delete the stray .git if present (it's broken - created through a sandbox mount)
git init -b main
git add -A
git commit -m "Bakersfield Field Hub"
gh repo create bakersfield-field-hub --private --source . --push
```
Then enable Pages: repo Settings -> Pages -> Deploy from branch -> main / root.
NOTE: Pages on a **private** repo needs a paid GitHub plan; on a free plan the repo must be public —
this contains project info, so prefer private (paid) or skip hosting and sideload (below).

## No-hosting option (works today)
Copy this whole folder (index.html + files/) to your phone, or email yourself `index.html` alone —
the page works offline; the embedded "Offline quick set" downloads always work, and the full Library
links work whenever the files/ folder is alongside.

## What's inside the hub
Home (pre-mob checklist, contacts, POs) · Soil (P&Q 31 rows + RCRA 37, r2 COC refs) · Confirm (ID builder,
50 bottom + 29 sidewall, C-004 map) · Air (Aeroqual action levels, PAH/lead sorbent procedures, shipping,
air-form quick links) · Log (interactive sorbent field log -> m3 for the COC, print-to-PDF) · N&V (85 dBA,
0.5 in/sec) · Waste (routing, manifest routine) · Docs (full 60-file searchable library + embedded set).

## Known flag (7/9/26 PM)
ASET043 r2 is missing the two SB-72 rows — hand-add `SB72-01-202607` / `SB72-04-202607` on the printed
COC until Mark issues the fix. The r1 COC PDFs in files/coc_labels are stamped SUPERSEDED on purpose.

## Updating
Data lives in `outputs/gen_site.py` + `gen_site_data.py` in the Claude session, or just ask Claude in the
"PG&E Project in Bakersfield" project: "update the Field Hub" — it regenerates and re-verifies everything.
