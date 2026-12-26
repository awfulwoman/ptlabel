# ptlabel

A CLI that batch-prints CSV rows and images to Brother PT-E550W/P750W
label printers as **one job**, with labels joined by half-cuts so no space
is wasted on a leader between labels. Built on the `ptouch` PyPI package
for tape geometry and rasterising; adds the multi-label job sequence
verified on real hardware, the `/dev/usb/lp0` connection, status reading,
CSV text rendering and image dithering.

## Key facts
- Python with uv; installed as a tool with
  `uv tool install git+https://github.com/awfulwoman/ptlabel`.
- The printer appears as `/dev/usb/lp0` (requires the `lp` group, and the
  `usblp` kernel module loaded). Real prints always use the tape the
  printer reports.
- Dry runs need no hardware: `--output FILE` writes the raster job,
  `--preview DIR` saves each label as a PNG, `--tape MM` sets dry-run tape
  width.
- Real prints must keep at least a 2 mm margin either side of each label.

## Commands
```bash
uv sync
uv run pytest
uv run ptlabel status                     # model, tape width, errors
uv run ptlabel csv items.csv --preview .   # dry run
```

## Context docs
- `docs/` holds hardware photos; usage options are documented in the
  README tables.
