# EVREN CV Dataset Quality Auditor (`ssyz-evren-veri-seti-kalite-denetimi`)

Production data-engineering toolkit used to audit, sanitize, and maintain **390 Grade-A open Turkish Computer Vision datasets (2.524.337 images · 26.507.682 annotations)** and **250 PRODUCTION multi-architecture (YOLO, DETR) models** on [EVREN (`evren.ssyz.org.tr`)](https://evren.ssyz.org.tr/users/u19979974710e).

## Key Engineering Features

1. **`Errno 36` Filename Sanitizer (`sanitize_filename`)**: Deterministic SHA-256 truncation for Roboflow / open-source filenames exceeding the 255-byte Linux `ext4` limit.
2. **Validation Zero-Instance Class Filter (`select_nonempty_val_classes`)**: Automatically generates `selected_class_ids` before object detection training so classes with `0` validation boxes do not penalize macro `mAP@50`.
3. **Bounding-Box Geometry Auditor (`audit_yolo_boxes`)**: Flags out-of-bounds coordinates, sub-pixel noise boxes, and extreme aspect-ratio outliers.
4. **Health Score Calculator (`compute_health_score`)**: Computes 0–100 dataset health scores (`Grade A`).

## Quickstart

```bash
pip install -e .
pytest -q
evren-audit --labeled-ratio 1.0 --unique-ratio 1.0 --valid-box-ratio 0.99
```

## Links

- **EVREN Profile:** [Oğuzhan Şimşek (`@u19979974710e`)](https://evren.ssyz.org.tr/users/u19979974710e)
