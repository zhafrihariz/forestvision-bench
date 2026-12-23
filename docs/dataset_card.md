# Dataset Card: CanopyRS/SelvaBox

## 1. Provenance & Links
- **Source:** [CanopyRS/SelvaBox](https://huggingface.co/datasets/CanopyRS/SelvaBox) (Hugging Face)
- **Paper:** *SelvaBox: A high-resolution dataset for tropical tree crown detection* (ICLR 2026, arXiv:2507.00170)
- **Related Code:** `hugobaudchon/CanopyRS` (benchmark/training) and `hugobaudchon/geodataset` (tiling/preprocessing)
- **Task & Modality:** Binary aerial tree crown object detection (no species/taxonomic labels). Images are PIL TIFFs with COCO-format annotations.
- **Geographic Scope:** Tropical rainforests of Central and South America.

## 2. Licensing & Redistribution
- **License:** CC BY 4.0 (permissive; attribution required).
- **Redistribution Policy:** Raw imagery is **not** committed to this repository. Scripts load/stream directly from Hugging Face (`CanopyRS/SelvaBox`) so anyone can reproduce results without private data access.

## 3. Official Split Strategy & Spatial Leakage Prevention
- Each source orthomosaic is split by geographic Areas of Interest (AOIs), provided as `.gpkg` GeoPackages in a separate branch on Hugging Face.
- Because tiles overlap to keep large crowns (>50 m) intact in at least one tile, **raw annotation counts exceed unique trees** (~83k unique annotations). Use geographic area percentages rather than tile counts when reporting split balance:

| Split | Tile Size (px) | Spatial Extent | Overlap | # Tiles | # Annotations (incl. overlap) | Geographic Area (%) |
| --- | --- | --- | --- | --- | --- | --- |
| Train | 3555 × 3555 | 160 m | 50% | 585 | 232,071 | ~74% |
| Valid | 1777 × 1777 | 80 m | 50% | 387 | 38,651 | ~13% |
| Test | 1777 × 1777 | 80 m | 75% | 1,477 | 161,188 | ~13% |

- **Leakage Guardrail in This Benchmark:**
  - Never re-shuffle tiles randomly across train/val/test.
  - Keep evaluation strictly on the official `test` AOIs, and apply NMS/deduplication across overlapping tiles when computing scene-level metrics.
  - If creating a smaller fast-iteration subset (e.g., for CI smoke tests), sample only from the `train` split and record the exact tile names and random seed in `configs/`.

## 4. Known Limitations & Biomes Covered
- Single-class (`tree`) labels only; no species classification or canopy height.
- Dense tropical canopy focus — performance may shift on urban, temperate, or sparse dryland imagery.
- Large TIFF tile sizes require streaming or tiled loading on low-RAM machines.

## 5. Streaming Row Schema (`CanopyRS/SelvaBox`)
Verified via `datasets.load_dataset("CanopyRS/SelvaBox", split="train", streaming=True)`:

| Field | Role in `forestvision-bench` |
| --- | --- |
| `image` | High-resolution RGB TIFF tile (`height` × `width` px) |
| `height`, `width` | Tile dimensions (3555 px train; 1777 px val/test) |
| `annotations` | Tree crown bounding boxes (COCO format, binary `tree` class) |
| `fold` | Official split identifier |
| `raster_name` | Source orthomosaic identifier (grouping key to check for leakage) |
| `location` | Geographic site identifier |
| `tile_name` | Unique tile ID (use for deterministic fast-iteration subsets) |
| `tile_metadata` | Geospatial tile metadata (useful for deduplicating overlapping tiles during scene-level eval) |
