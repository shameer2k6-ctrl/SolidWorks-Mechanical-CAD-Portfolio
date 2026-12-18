# SolidWorks Mechanical CAD Portfolio

![CAD](https://img.shields.io/badge/CAD-SolidWorks%202025-FF0000?style=for-the-badge&logo=dassaultsystemes&logoColor=white)
![Format](https://img.shields.io/badge/Native%20Files-.SLDPRT-37474F?style=for-the-badge)

A curated portfolio of standalone **SolidWorks** 3D mechanical CAD parts covering electronics enclosure design, mechanical spring modeling/analysis, component geometry, and parametric solid/surface modeling features.

---

## Included Models

| Category | File | Description |
| :--- | :--- | :--- |
| **Enclosures** | `cad/enclosures/32casing.SLDPRT` | Protective microcontroller enclosure/casing designed for ESP32/STM32 electronics |
| **Mechanical Parts** | `cad/mechanical_parts/spring analysis.SLDPRT` | Helical mechanical spring part prepared for structural/stress analysis |
| **Mechanical Parts** | `cad/mechanical_parts/Part1 Fidget Spinner.SLDPRT` | Custom 3D-modeled fidget spinner body geometry |
| **Feature Studies** | `cad/surface_and_feature_studies/swept boss.SLDPRT` | Parametric swept-boss profile/path modeling study |
| **Feature Studies** | `cad/surface_and_feature_studies/using loft.SLDPRT` | Multi-profile parametric loft geometry modeling study |

> **Note on Assemblies:** Multi-part assemblies (`Assem1 Simple Gears.SLDASM` and `Assem1 fidgetspinner.SLDASM`) are intentionally withheld from this initial repository layout until their external component/SolidWorks Toolbox dependencies are verified and packaged via **SolidWorks Pack and Go** (or exported to neutral `.STEP` assemblies).

---

## Repository Structure

```text
SolidWorks-Mechanical-CAD-Portfolio/
├── cad/
│   ├── enclosures/
│   │   └── 32casing.SLDPRT
│   ├── mechanical_parts/
│   │   ├── Part1 Fidget Spinner.SLDPRT
│   │   └── spring analysis.SLDPRT
│   └── surface_and_feature_studies/
│       ├── swept boss.SLDPRT
│       └── using loft.SLDPRT
├── exports/                 # Placeholder for neutral .STEP and 3D-printable .STL exports
├── docs/
│   └── renders/             # Placeholder for isometric PNG renders & 2D engineering drawings
└── .gitignore
```

---

## Viewing & Fabrication

- **Native Editing:** Open `.SLDPRT` files in **SolidWorks 2025** (or newer).
- **Universal CAD / 3D Printing:** Once `.STEP` and `.STL` exports are added to `exports/`, models can be inspected interactively in GitHub's built-in 3D `.STL` viewer or imported into any CAD/slicer tool.

---

## Renders & Visual Gallery

> **[Placeholder — Visual & Export Assets Pending]**  
> Add PNG renders, engineering drawings, and neutral CAD exports manually:
> - `docs/renders/32casing.png` — Isometric & exploded views of the microcontroller enclosure
> - `docs/renders/spring-analysis.png` — Spring model & FEA plot screenshot
> - `docs/renders/fidget-spinner.png` — Spinner body isometric render
> - `docs/renders/feature-studies.png` — Swept boss & loft geometry renders
> - `exports/` — `.STEP` (CAD interchange) and `.STL` (3D printing / GitHub 3D preview) files

---

## Author

**Shameer Hasan Riar** — Mechatronics Engineering Student, UET Taxila ([GitHub](https://github.com/shameer2k6-ctrl))
