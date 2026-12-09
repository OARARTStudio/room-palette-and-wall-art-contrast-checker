# US Wall Paint Palette & 3D Relief Wall Art Contrast + Raking-Light Previewer

**Live Interactive Tool (Zero Dependencies, Offline-Ready):**  
👉 **[https://oarartstudio.github.io/room-palette-and-wall-art-contrast-checker/](https://oarartstudio.github.io/room-palette-and-wall-art-contrast-checker/)**

A free browser-local interior color and raking-light shadow previewer maintained by **[OARART Studio](https://oarart.com/)** (Handcrafted Original Art Gallery, est. 2014). Built for interior designers, architects, and homeowners pairing plaster-style 3D mineral acrylic wall reliefs (`< 1 cm` depth) and solid wood floating frames with popular US paint colors.

## What It Simulates
- **12 Architect-Favorite US Paint Swatches + Custom Hex Picker:** Benjamin Moore *Swiss Coffee (OC-45)*, *White Dove (OC-17)*, *Chantilly Lace (OC-65)*, *Simply White (OC-117)*, *Edgecomb Gray (HC-173)*, *Revere Pewter (HC-172)*; Sherwin-Williams *Alabaster (SW 7008)*, *Pure White (SW 7005)*, *Shoji White (SW 7042)*, *Accessible Beige (SW 7036)*, *Agreeable Gray (SW 7029)*, and *Urbane Bronze (SW 7048)*.
- **2700K–5000K Lighting × 15°–60° Grazing Geometry:** Real geometric shadow projection (`shadow = relief_depth / tan(angle)`) across `4–9 mm` matte mineral acrylic ridges.
- **LRV Contrast & Frame Separation Scoring:** Instant `ΔLRV`, texture legibility score (`0–100`), and solid wood floating-frame guidance (*Natural Oak*, *Matte Black*, *Champagne Gold*, *Crisp White*, or frameless).

## Open Machine-Readable Datasets (`CC BY 4.0`)
- JSON: [`data/us-wall-paint-lrv-and-relief-contrast.json`](https://oarartstudio.github.io/room-palette-and-wall-art-contrast-checker/data/us-wall-paint-lrv-and-relief-contrast.json)
- CSV: [`data/us-wall-paint-lrv-and-relief-contrast.csv`](https://oarartstudio.github.io/room-palette-and-wall-art-contrast-checker/data/us-wall-paint-lrv-and-relief-contrast.csv)

## Complete OARART Studio 5-Tool Open Specification Suite
1. **[Wall Art Sizing & Lighting Spec + Calculator](https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/calculator/)**
2. **[Gallery Wall, Diptych & Triptych Drill Coordinate Planner](https://oarartstudio.github.io/gallery-wall-layout-and-spacing-planner/)**
3. **[Heavy Wall Art Mounting & Anchor Load Calculator](https://oarartstudio.github.io/heavy-wall-art-mounting-and-load-calculator/)**
4. **[Room Palette & Wall Art Contrast Checker](https://oarartstudio.github.io/room-palette-and-wall-art-contrast-checker/)** *(this repo)*
5. **[Photo-to-Oil Painting Resolution & Crop Checker](https://oarartstudio.github.io/photo-to-oil-painting-resolution-and-crop-checker/)**

## Studio References
- **Wabi-Sabi Textured Wall Art:** [https://oarart.com/product-category/wabi-sabi/](https://oarart.com/product-category/wabi-sabi/)
- **Plaster Relief Wall Art (`< 1 cm` mineral acrylic on canvas):** [https://oarart.com/product-category/plaster-wall-art/](https://oarart.com/product-category/plaster-wall-art/)
- **Custom Swatch Color Matching & Sizing:** [https://oarart.com/custom-wall-art/](https://oarart.com/custom-wall-art/)
- **Art for Hotels & Textured Wall Art for Restaurants (Trade):** [https://oarart.com/trade/](https://oarart.com/trade/)

## License
- Code (`index.html`): **MIT License**
- Reference datasets (`data/*`): **CC BY 4.0** (attribution to OARART Studio with link to `https://oarart.com/`)
