#SCienctic-CoMputing-OSpractice: Open Source Practice

A personal log of my hands-on practice with open source tools for scientific computing, 3D modelling, and data work. Each folder holds working code and short notes on what it does.

## What's inside

| Folder | Tool | What I practise |
|--------|------|-----------------|
| `cadquery/` | CadQuery | Building 3D parts with Python code |
| `openscad/` | OpenSCAD | Script-based 3D modelling |
| BiometricHealth Data | Python | Hands-On Practicals with Health Data|

More folders will be added as I try new tools.

## How to run

Everything is written to run in **Google Colab**, so there is nothing to install on your computer.

1. Open the notebook in Colab.
2. Run the install cell first:
   ```python
   !pip install cadquery -q
   ```
3. Run the remaining cells in order.

## Example: CadQuery

```python
import cadquery as cq

plate = (
    cq.Workplane("XY")
    .box(60, 40, 8)   # a 60 x 40 x 8 mm block
    .faces(">Z")      # select the top face
    .workplane()
    .hole(15)         # drill a 15 mm hole
)
```

## Goals

- Learn by doing, with small, simple examples
- Keep every example copy-and-paste ready
- Export models as `.stl` files for 3D printing

## Author

Mr Amechi Ezike
MSc Mathematics
Graph theory and Combiantorics

## License

MIT
