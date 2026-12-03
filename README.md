# Batman 3D Figurine — Blender & Codex MCP

A Batman-inspired collectible model developed in Blender through a prompt-driven workflow with Codex and the Blender Lab Model Context Protocol (MCP) integration.

The project follows the model from an initial blockout through anatomical and costume refinement, print preparation, and export as a **single connected piece containing the figure, cape, and display base**.

> **Project status:** Single-piece geometry has passed the recorded mesh checks and STL re-import verification. Printer-specific preparation and physical print testing remain pending.

## Download the model

The large model files are hosted on Google Drive rather than stored directly in this repository.

1. Open the **text file containing the Google Drive download link** in this repository.
2. Follow the link and download the required files.
3. Use the `.blend` file for editing or the `.stl` file for preparation in a slicer such as Bambu Studio.

The repository documents the project and provides access to the externally hosted assets. Cloning this repository does not automatically download the model files.

## Final model specifications

| Measurement | Millimetres | Centimetres |
| --- | ---: | ---: |
| Overall height, including base | 132 mm | 13.2 cm |
| Overall width | 75 mm | 7.5 cm |
| Overall depth | 60 mm | 6 cm |
| Figure height above the base | 127 mm | 12.7 cm |
| Base thickness | 5 mm | 0.5 cm |

The figure is **5 inches tall excluding the base**. Width and depth refer to the complete model's bounding dimensions, including the base, rather than the character's shoulder width.

### Design features

- Blue-and-grey Batman costume with a cowl, pointed ears, chest emblem, gloves, boots, and a utility belt.
- Sculpted body, face, and costume details developed through successive revisions.
- Draped cape and an oval display base.
- Reinforced cape-to-shoulder connections and boot-to-base fillets.
- One continuous exported solid, with no assembly required between the figure, cape, and base.

Printing supports may still be required. A single-piece model does not mean a support-free print.

## Project files

The following files were produced during the project. The final model files are the primary downloads; supporting files may also be included in the shared Drive folder.

| File | Purpose |
| --- | --- |
| `Batman_127mm_SinglePiece.blend` | Final single-piece Blender project for inspection and further editing |
| `Batman_127mm_SinglePiece.stl` | Verified single-piece mesh for importing into a slicer |
| `Batman_127mm_SinglePiece_preview.png` | Preview of the single-piece model |
| `Batman_127mm_SinglePiece_validation.json` | Recorded geometry validation results |

Earlier working files include:

| File | Role |
| --- | --- |
| `Batman_127mm.blend` | Initial model |
| `Batman_127mm_refined.blend` | Intermediate refinement |
| `Batman_127mm_Detailed_v2.blend` | Detailed editable master |
| `Batman_127mm_Detailed_v2_PrintPrep_PROVISIONAL.blend` | Intermediate three-part print-preparation model |

**Use the single-piece STL for the current printing workflow.** The detailed master contains multiple objects and disconnected components; it should not be exported directly as one printable solid without preparation.

## Tools and integration

| Tool | Use in this project |
| --- | --- |
| Blender 5.3.0 | Modelling, scene inspection, refinement, and export |
| Codex CLI | Prompt-driven execution of modelling and inspection tasks |
| Blender Lab MCP extension 1.0.3 | Local bridge between Blender and the MCP server |
| Blender Lab `blender-mcp` server 1.0.2 | MCP tools used by Codex |
| uv / uvx | Python package and server launcher |
| Bambu Studio | Intended downstream slicing workflow; printer settings remain unconfirmed |

These versions describe the recorded project environment, not mandatory versions for opening the exported model.

The working connection used the **matching Blender Lab extension and server**. An earlier third-party server configuration was replaced after a protocol mismatch was identified. The corrected setup advertised 26 tools and successfully inspected the live Blender scene.

Model source and integration references:

- [Blender](https://www.blender.org/)
- [Blender Lab MCP](https://projects.blender.org/lab/blender_mcp)
- [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp)

## Development workflow

1. **Connect and verify:** Configure the local Blender Lab MCP integration and confirm that Codex can inspect scene objects without modifying them.
2. **Build the initial model:** Establish the character, costume, cape, base, and target dimensions.
3. **Refine the sculpt:** Iterate on the face, anatomy, pose, hands, costume construction, and cape using reference images and visual feedback.
4. **Prepare printable geometry:** Create a provisional body/head, cape, and base assembly, then inspect connectivity and surface defects.
5. **Convert to one piece:** Reinforce shoulder and boot connections, fuse the components, and remove internal contact surfaces.
6. **Export and verify:** Export the STL, re-import it, and check dimensions, connectivity, and mesh integrity.

The project demonstrates iterative AI-assisted modelling. Visual review and explicit geometry checks were used alongside prompts; an initial generated blockout was not treated as the finished result.

## Recorded validation results

The final modelling session reported the following results for the re-imported STL:

| Check | Recorded result |
| --- | --- |
| Bounding dimensions | 75 × 60 × 132 mm |
| Connected mesh components | 1 |
| Open / non-manifold edges | 0 |
| Detected self-intersections | None |
| Internal contact surfaces | Removed during fusion |
| Cape and base connectivity | Connected to the figure |

These results describe the recorded mesh checks, not a guarantee of successful printing on every machine.

### Remaining limitations

- A 0.12 mm cleanup operation softened some fine sculpt detail.
- Ear tips, gauntlet fins, and other thin features still require printer-specific review.
- Support placement, orientation, and material-dependent strength are not finalized.
- No physical print test has been recorded.
- No printer-specific G-code has been generated.

## Open and prepare the model

### Edit in Blender

1. Download `Batman_127mm_SinglePiece.blend`.
2. Open it in Blender.
3. Save a separate working copy before making changes.
4. Recheck dimensions and mesh integrity after any geometry edits.

The exported files can be opened without setting up Codex or MCP. That integration is only needed to continue the prompt-driven modelling workflow.

### Prepare in Bambu Studio

1. Import `Batman_127mm_SinglePiece.stl`.
2. Confirm the imported dimensions are **75 × 60 × 132 mm**.
3. Select the actual printer, installed nozzle, filament, and build plate.
4. Review the orientation, thin features, support requirements, and any mesh warnings.
5. Slice the model and inspect the layer preview before printing.
6. Save the configured slicing project as `.3mf` to retain its settings.

STL carries geometry, not Blender materials or colour assignments. The model's blue, grey, and gold appearance must be recreated through slicer colour assignments or painting after printing.

## Visual references

The original supplied reference image guided the blue-and-grey costume. Additional collectible references informed the intended sculpt direction:

- [Prime 1 Studio — Batman: Hush](https://www.prime1studio.com/dcbh-batman/UPMDC-11.html)
- [Sideshow — Batman Premium Format Figure](https://www.sideshow.com/collectibles/dc-comics-batman-sideshow-collectibles-300747)

This is an independent fan-art modelling project, not an official DC, Blender, OpenAI, or Bambu Lab product. Batman and associated character designs belong to their respective rights holders.
