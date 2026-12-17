# Beancat · 3D print project

A small decorative bean creature with a cat face, developed from a single reference image. This project collects the design brief, printing requirements, and prototype acceptance criteria so the model can be discussed with makers and printing services.

**The resin version is 50 mm tall = 5 cm. “5 mm resin” in the original conversation was a size typo.** Resin describes the printing material and process; 50 mm describes the figure’s height.

> **Release status: documentation only; prototype unverified.** The shared chat names model files and renders, but they have not been recovered into this repository. Its resin STL download returned “This file could not be downloaded.” No mesh has been independently inspected here, and no successful physical test print is documented. Do not treat this repository as a tested printable-model release.

[Original design conversation](https://chatgpt.com/share/6b2414d7-3140-83e8-b77a-39752f89dbd2) · [Printer handoff](#copy-and-send-to-a-printing-service) · [Prototype checklist](#prototype-acceptance-checklist) · [Asset inventory](#model-and-media-inventory)

## The design

The goal is a compact collectible, under the original 100 mm height limit, with the face as the highest priority. The chat proposes a hollow body, solid arms and legs, a solid curled tail, individual toes, and flat feet intended to stand without a base. Those construction details still need checking against the recovered mesh.

The face revision focused on heavier eyelids, wider irises, a triangular nose with nostrils, slight eye asymmetry, a neutral mouth, a softer muzzle, and finer whisker and cheek markings. Compare both the sculpt and the paintwork with the original reference: extra polygons alone do not prove a closer likeness.

The back was reconstructed from one image, so it is an interpretation. The studio display stand was described as presentation only; it is not a confirmed printable part. A render is a visual reference, not evidence that a physical print will match it.

## Understanding the 50 mm resin version

Resin printers cure a liquid photopolymer in layers. A high-detail resin process is the proposed starting point for retaining this small face. The chat suggested an ABS-like resin and a **0.03 mm (30 µm) layer height**. These are requests for the printing service to evaluate, not a universal printer profile.

Layer height describes the vertical printing increment. It does not specify the figure’s size, its wall thickness, or its horizontal resolution. Facial quality also depends on the actual geometry, printer optics/pixel size, exposure, orientation, supports, cleaning, and painting. “ABS-like” is a product category; it does not guarantee a particular strength or flexibility.

### Reported specifications — not independently measured

The following values come from the final resin discussion in the shared chat. They are useful as a handoff target, but must be confirmed from the latest file before manufacturing.

| Item | Reported value or intention | Required confirmation |
| --- | --- | --- |
| Overall dimensions | 49.8 × 34 × 50 mm | Check bounding box and confirm 50 mm is the height |
| Body | Hollow | Inspect every cavity and its access to the outside |
| Body walls | Approximately 1.7–1.9 mm | Measure local minimums after repairs/scaling |
| Drainage | Two holes, each 4.2 mm diameter | Confirm actual diameter, placement, and usable flow paths |
| Arms, legs, tail | Solid | Inspect thin joints and support/removal risks |
| Resin volume | 8.25 mL before supports | Recalculate in the selected slicer; not a price quote |
| Standing | Flat feet; balance check reportedly passed | Check the cured prototype on a flat surface |
| Mesh quality | Integrity passed; no self-intersections reported | Repeat inspection on the exact released file |
| Mesh density | About 270,000 triangles reported initially | Final revised-file count is not established |
| Face revision | “50% more facial mesh detail” reported | No baseline measurement or comparison supplied |

An STL does not reliably carry a unit declaration. Import using millimeters and check the resulting dimensions. A 50 mm figure accidentally imported at 5 mm would be one tenth the intended height, with correspondingly thinner features, walls, and holes. Any intentional resize needs a fresh printability review.

## What “ready to print” still requires

The chat described a digitally checked model that still needed orientation, supports, and slicing. That is a candidate for printer preparation, not a supported, printer-specific file or a proven production model.

1. **Recover the latest face-revised STL.** The same filename appears in earlier and later messages; record its revision and checksum rather than choosing by name alone.
2. **Inspect the mesh.** Check scale, normals, connected shells, manifold boundaries, unintended intersections, minimum walls, fine details, and enclosed pockets. Intended drainage openings should connect to a modeled inner surface rather than leave broken mesh boundaries.
3. **Prepare the selected printer.** Choose orientation and supports with the face protected from contact scars. Check unsupported islands and inspect sliced layers. Keep drainage and venting effective throughout printing; avoid closed cups that can create pressure/suction problems.
4. **Plan hollow-part post-processing.** Verify that uncured resin and wash liquid can leave every cavity. Wash, drain, dry, and post-cure using the resin manufacturer’s instructions, with a process that addresses interior surfaces. Do not seal a cavity containing liquid resin or solvent.
5. **Print one prototype.** Evaluate the fully cleaned, cured, and, if relevant, painted result before ordering multiple copies or opening sales.

Hollow geometry needs deliberate drainage and orientation. Formlabs explains these principles in its [hollowing guide](https://formlabs.com/blog/how-to-hollow-out-3d-models/) and [SLA orientation guide](https://formlabs.com/blog/how-to-orient-sla-parts/). Washing and curing depend on the selected material; see its [post-processing overview](https://formlabs.com/global/support/3d-printing-post-processing-faqs/). The reported 4.2 mm holes are not independently approved for every printer or resin.

For home printing, follow the resin and solvent safety data sheets, equipment guidance, ventilation and protective-equipment requirements, and local waste rules. This is a decorative collectible; no toy, food-contact, or other functional certification is documented.

## Color and painting

The resin STL is a geometry handoff. The intended face markings and colors need separate references and either painting or a compatible full-color manufacturing workflow. Request paint samples or close-up photos; thick primer or paint can obscure the features that matter most.

The chat also named a color 3MF and a painted GLB. Neither is included or inspected here. A GLB can serve as a textured visual reference, but it does not establish printable wall thickness or support readiness. A 3MF extension alone does not prove that the file contains the right color information or that a service accepts it. Ask the provider to inspect the actual file and textures.

## Model and media inventory

These are filenames mentioned in the conversation, **not working downloads from this repository**. No substitute models, empty STL files, or invented renders are included.

| Expected filename | Intended role | Availability here |
| --- | --- | --- |
| `Beancat_50mm_Resin.stl` | Latest 50 mm resin geometry; preferred prototype candidate | Missing; download failed on shared page |
| `Beancat_75mm_Filament.stl` | 75 mm filament alternative | Missing; not inspected |
| `Beancat_50mm_Color.3mf` | Proposed 50 mm full-color handoff | Missing; color compatibility unverified |
| `Beancat_Painted.glb` | Textured 3D reference | Missing; not inspected |
| `Beancat_Face.png` | Close-up facial/painting reference | Missing |
| `Beancat_Preview.png` | Painted and unpainted model comparison | Missing |
| `Beancat_Studio.png` | Studio presentation render | Missing |
| `Beancat_360.mp4` | Reportedly a 9-second, 60 FPS turntable | Missing |
| Original character image | Primary likeness reference | Not archived here |

Recover the originals from the source conversation/account or its author. Before adding them, confirm publication rights, open each file, identify the final face revision, measure the mesh, and record SHA-256 hashes. Store recovered geometry in `models/` and presentation assets in `media/`; add download links only after the files exist. Do not label a model “test printed” until a documented physical result is available.

## Copy and send to a printing service

> I would like a quote and technical review for a decorative Beancat figurine at **50 mm (5 cm) tall**. Facial likeness is the main priority. The proposed design has a hollow body with walls reported at 1.7–1.9 mm, two reported 4.2 mm drain holes, and solid limbs and tail. These dimensions need verification from the actual latest STL.
>
> Please assess a high-detail ABS-like resin and approximately 30 µm layers, or recommend a better material/profile for your equipment. Orient and support it to protect the face. Please check wall thickness, fragile joints, islands, drainage, cupping, and access for internal washing, drying, and curing.
>
> Please quote **one finished physical prototype first**, including support removal and optional painting against the original face reference. Confirm whether technical adjustments and a painted sample are included, whether I can approve the sample before production, and the full cost including delivery. Please flag changes that could alter the face before proceeding.

Attach the verified STL and face/painting references once recovered. The shared chat link alone is not a reliable manufacturing file transfer.

## Prototype acceptance checklist

- [ ] Exact model revision and checksum recorded; units and final height confirmed.
- [ ] Printer, resin, layer height, orientation, and post-processing recorded.
- [ ] Eyelids, irises, nose, mouth, whiskers, and cheek markings resemble the reference.
- [ ] Face has no visible support scars, smoothing damage, or paint obscuring detail.
- [ ] Arms, legs, toes, tail, and their joints survive ordinary handling and packaging.
- [ ] Interior is accessible, fully processed, and free of trapped liquid; no leaking or cracking.
- [ ] Figure stands on a flat surface after curing and finishing.
- [ ] Front, side, rear, underside, and face close-up photos archived, with a scale reference.
- [ ] Finished sample inspected and approved before batch production or storefront launch.

Publish the result with any defects and corrections. A digital mesh check, a service’s application approval, and an approved physical sample are separate milestones.

## Ordering one vs. selling on demand

A prototype bureau prints an order for you. A print-on-demand storefront also needs a process for taking customer payments, producing repeat orders, packing, shipping, and handling customer support. Ask each provider which parts it actually supplies.

| Service | Relevant use | What to establish before proceeding |
| --- | --- | --- |
| [3DFav](https://www.3dfav.com/designers) | Designer application, in-house production, and branded storefront | Its page describes manual application review and fulfillment. It does not establish that this Beancat mesh passed engineering review or that a physical sample is automatically included. Request both explicitly. |
| [Shop3D](https://shop3d.io/) | Storefront/fulfillment lead mentioned in the chat | Confirm current integrations, destination coverage, materials, minimum features, sample approval, and all costs directly. |
| [JLC3DP](https://jlc3dp.com/help/article/wjp-products-design-guidelines) | Full-color manufacturing candidate | Its WJP full-color guide states hollow designs are unsupported. The proposed hollow resin model needs a process-specific adaptation and review for that service. |

The chat also mentioned Haxu 3D, Callejón 3D, SMD México, and BitMind 3D as prototype leads. Their current capabilities, availability, prices, and lead times are not verified here. Historic chat prices and delivery claims are deliberately omitted; obtain a quote for the actual file and destination.

Provider information was checked on **2026-12-17** where linked above. Confirm current terms and technical limits when ordering. Do not infer a general 2 mm minimum feature rule from the earlier Shop3D discussion without provider confirmation.

## Provenance, rights, and contributions

This is an edited project brief based on the [shared ChatGPT conversation](https://chatgpt.com/share/6b2414d7-3140-83e8-b77a-39752f89dbd2). Model-specific measurements and digital validation statements remain attributed claims; this repository contains no independent mesh-validation report.

No open license is granted here for the character, original reference, models, textures, or renders. Public availability does not establish permission to redistribute those assets or sell figures. Confirm the relevant rights with their owner before distribution or commercial production.

Useful contributions include recovering authorized original assets, measuring the final mesh, documenting a test print, and correcting provider information with sources. Include revision identifiers and photos with print reports, and omit personal order details. Do not replace missing original assets with an approximation under the same filenames.
