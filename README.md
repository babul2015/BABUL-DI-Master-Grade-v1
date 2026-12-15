# DI Master Grade v1 - Calibrated 65³ Digital Intermediate 3D LUT

**DI Master Grade v1** (`BABUL-DI-Master-Grade-v1.cube`) is a finishing-grade **65×65×65 (`274,625`-node) 3D Lookup Table** engineered for Digital Intermediate (DI) color finishing, color-managed AI imaging pipelines, and theatrical/commercial NLE workflows.

> **Direct Download:** Click [`BABUL-DI-Master-Grade-v1.cube`](BABUL-DI-Master-Grade-v1.cube) (or use the **Raw** button on the file page) to download the full-precision `65³` 3D LUT.

![Empirical Calibration Verification](lut_preview_check.png)
*Empirical validation on reference frame `babul_004`: **Left:** Unprocessed Raw source | **Center:** `BABUL-DI-Master-Grade-v1.cube` applied | **Right:** Ground-truth DI finishing target.*

---

## Colorimetric Intent & Finishing Behavior

In DI finishing, accurate color balance rarely relies on aggressive stylization. **DI Master Grade v1** introduces controlled, perceptually linear shifts across neutral axes, dermal tones, and specular highlights:

- **Neutral Gamut Recovery:** Removes warm/amber color casts from matte plaster walls, ceilings, and architectural surfaces without introducing cyan contamination into skin tones.
- **Dermal-to-Background Separation:** Separates warm skin pigments from surrounding midtones for cleaner depth separation under mixed or natural window lighting.
- **Controlled Highlight Roll-Off:** Preserves specular sheen and micro-surface texture while maintaining midtone density and shadow integrity.
- **Zero Gamut Banding:** Enforces $C^2$ smoothness across unobserved regions of the RGB cube, preventing posterization or hue tearing during extreme exposure adjustments.

---

## Mathematical Calibration & Color-Science Architecture

Unlike conventional LUTs built from heuristic S-curves or single-frame histogram matching, **DI Master Grade v1** was solved as a **regularized 3D lattice inverse problem** across a multi-frame calibrated dataset:

1. **10-Bit Color-Space Aggregation (`1024³` Bins):** Pixel correspondences across 50 matched `Raw` / `Final` finishing pairs (`7,398,400` total pixels) were quantized into `5,286,524` unique 10-bit RGB nodes prior to 32-bit float lattice reconstruction.
2. **Huber Iteratively Reweighted Least Squares (IRLS):** Spatial micro-offsets and localized retouching differences were suppressed via Huber residual weighting ($\delta = 0.04$), ensuring the 3D lattice captures pure global colorimetric transformation.
3. **3D Discrete Biharmonic (Thin-Plate) Regularization:** Second-order finite differences across all three RGB axes were minimized simultaneously with trilinear basis regression, guaranteeing smooth interpolation in sparse shadow and highlight corners.

---

## Quantitative Calibration Specifications

| Parameter | Specification / Measured Value |
| :--- | :--- |
| **LUT File** | `BABUL-DI-Master-Grade-v1.cube` |
| **Lattice Resolution** | `65 × 65 × 65` (`274,625` 3D grid vertices, 32-bit float precision) |
| **Domain & Format** | Adobe / Iridas `.cube` (`DOMAIN_MIN 0.0 0.0 0.0`, `DOMAIN_MAX 1.0 1.0 1.0`) |
| **Calibration Sample Coverage** | `50` reference pairs (`7,398,400` pixels / `5,286,524` unique 10-bit RGB nodes) |
| **Weighted RGB RMSE (Before LUT)** | `0.06696` |
| **Weighted RGB RMSE (After LUT)** | `0.01937` (**71.1% colorimetric error reduction**) |

---

## Integration & Recommended Intensity

`BABUL-DI-Master-Grade-v1.cube` adheres strictly to the standard 3D `.cube` specification and operates natively in Rec.709 / sRGB `[0.0, 1.0]` workflows:

- **DaVinci Resolve:** Copy `BABUL-DI-Master-Grade-v1.cube` into your Resolve `LUT` directory, refresh lists in *Project Settings → Color Management*, and apply via a **3D LUT** node (`0.75–1.00` key output gain).
- **Adobe Premiere Pro & After Effects:** Load via *Lumetri Color → Creative → Look → Browse* (`75%–100%` intensity).
- **ComfyUI:** Place `BABUL-DI-Master-Grade-v1.cube` inside `ComfyUI/models/luts/` and apply at the end of your image or video generation graph using any standard `Apply LUT` node (`strength: 0.80–1.00`).
- **Foundry Nuke, Baselight & Assimilate Scratch:** Load directly via standard `Vectorfield` / `3D LUT` operators.

---

## License

Released under the **MIT License** by **BABUL**. Free for commercial post-production, film/video finishing, and AI imaging workflows.
