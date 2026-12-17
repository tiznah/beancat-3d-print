# Printing Beancat

[Back to Beancat](README.md) · [Facial reference](media/Beancat_Face.png) · [Full figure](media/Beancat_Preview.png)

## Quote for one prototype

> Could you quote one hollow Beancat figure at 50 mm tall in a high-detail resin? Please include support removal, washing and curing, and price the hand-painted finish separately. The eyes and mouth are the priority. Please flag any changes to the face before printing and send close-ups of the finished sample before making more copies.

## Resin model

Use the revised Beancat_50mm_Resin.stl in millimeters. Check for a height of **50 mm** in the slicer. The file already contains the hollow body and two underside openings. The limbs and curled tail are solid. The soles are flat.

| Check | Result on the digital model |
| --- | --- |
| Width × depth × height | 49.77 × 33.96 × 50.00 mm |
| Surface | 350,000 triangles in one connected mesh |
| Mesh inspection | No open edges, degenerate triangles or self-intersections detected |
| Body walls | About 1.7–1.9 mm at sampled locations. Thickness varies around the face. |
| Drainage | Two openings about 4.2 mm across, each connected to the cavity |
| Material volume | 8.25 mL by geometry, before supports and process losses |
| Balance | The estimated center of mass falls over the feet for uniform material density. |

The revised resin STL has this SHA-256 checksum.

```text
ba0ebdee15b5339917831bffe5be93c23292762c8c92ab4366c79b6e0afa2750
```

## Printer setup

- Ask the printer to evaluate a 30 µm layer height and a high-detail ABS-like resin. The shop should select settings for its equipment.
- Keep support contacts away from the eyes, muzzle and whiskers. Inspect the sliced layers for unsupported features, especially the paws and tail.
- Keep both drain openings clear and check the chosen orientation for suction pockets. Follow the resin manufacturer's procedure for washing, draining, drying and curing the interior as well as the outside.

## Finish and sample approval

The STL contains the sculpt. Use the [face close-up](media/Beancat_Face.png) to guide the colors. For a full-color workflow, ask the shop to preview the facial texture and verify it can process the hollow body.

- [ ] Check both eyes, the triangular nose and the small dip at each corner of the mouth.
- [ ] Confirm that primer and paint preserve the fine whisker grooves and cheek markings.
- [ ] Check the arms and tail for cracks and the face for support marks.
- [ ] Confirm that the interior is clean and the cured figure stands on a level surface.
- [ ] Approve a finished sample before opening orders or producing a batch.

For on-demand fulfillment, confirm how the supplier reviews the mesh, who approves the paint sample, and how it handles damaged shipments. Record the approved material, layer height and file checksum for repeat orders.
