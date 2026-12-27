# Room Planner 3D

Turn a room photo and a few measurements into an interactive 3D model you can open offline. **Room Planner 3D** is an AI skill that helps you compare two furniture layouts, check whether a walkway stays clear, and share a proposal as a PNG or a five-slide PowerPoint deck.

[Download the skill](https://github.com/xcxcbr/room-planner-3d-skill/archive/refs/heads/main.zip) · [Try the example](#example-bedroom-with-a-home-office) · [Read the skill instructions](SKILL.md)

## What you can explore

| Design question | What to do in the generated planner |
| --- | --- |
| Where should the desk go? | Switch between two layouts, drag furniture with a mouse or touch, and rotate pieces in 90° steps. Undo a move or reset the layout. |
| Does the chair block the entrance? | Mark a doorway or walkway as a clearance zone. It turns red when furniture overlaps it and lists the pieces in the way. |
| How does the room look from the door? | Switch between eye-level, overhead, and angled views. Hide the furniture to check the positions of doors and windows. |
| Would darker wood work here? | Compare light wood, dark wood, and monochrome finishes while keeping the camera and furniture in place. |

## Get started

1. **Install the skill.** Unzip the download and rename the extracted folder to `room-planner-3d`. Place it in your AI assistant’s skills directory. Keep `SKILL.md`, `references/`, and `vendor/` together. Use an assistant that can read photos, load local skills, and write HTML files.
2. **Describe the room.** Attach a photo showing the floor and a full wall. Give the interior width, depth, and ceiling height in centimeters. Include any known door, window, and furniture measurements.
3. **Choose a comparison.** Specify two arrangements and the areas you want to keep clear. Ask the assistant to flag any dimensions it has to estimate.
4. **Open the result.** Save the generated HTML file and double-click it to open it in Chrome or Edge with WebGL enabled. Once generated, the file runs offline without a local server.

## Example: bedroom with a home office

Attach your room photo, then adapt this prompt to your measurements.

> Use room-planner-3d to create a single offline HTML file for the bedroom in my photo. The room is 320 cm wide, 420 cm deep, and 270 cm high. Include a 150 × 200 cm bed, a 120 × 60 cm desk, and a chair.
>
> Compare a desk facing the window with a desk against the side wall. In both layouts, mark an 80 cm wide path from the doorway to the bed. Show me when the chair overlaps that path. List any measurements I should verify on site.

Try moving the chair back as if someone were sitting down. If the path turns red, switch layouts and repeat the test before choosing a desk position.

## Share the design

- **HTML** lets someone else explore the room and move the furniture in their browser.
- **PNG** captures the current camera view for a quick side-by-side comparison.
- **PPTX** creates five widescreen slides covering the proposal, room dimensions, selected layout, finish options, and measurements to verify.

## Measurements and limits

This skill works best with rectangular rooms. A photo can show where a window sits, but it cannot establish its exact width or reveal what is behind the camera. Check the model’s assumptions against on-site measurements before ordering furniture.

Clearance zones test rectangular overlaps. They cannot verify door swings, wheelchair turning space, or emergency egress. Use the model for layout discussions. Construction and structural decisions require professional review.

## Inside the skill

The [skill instructions](SKILL.md) and [nine reference guides](references/) are written in Chinese. They cover photo analysis, modeling, interaction, exports, and [delivery checks](references/09-delivery-checklist.md). The [bundled libraries](vendor/README.md) include Three.js r128 for rendering and JSZip 3.10.1 for PowerPoint export.

[Third-party notices](THIRD_PARTY_NOTICES.txt)
