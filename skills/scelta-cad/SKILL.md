---
name: scelta-cad
description: Which program to draw with. Read this before you start any new part, also when the person named no program. It chooses between Open Maker's own tools, Sculta, OpenSCAD, FreeCAD and SolidCraft, and says what to do with an STL from elsewhere.
---

# Which program to draw with

The person wants you to pick the program yourself. Decide before your first drawing step, and keep to it for the whole part. A plugin that is not in your list is not there: skip its row.

## The choice

Take the first row that fits.

| The person wants | Draw with |
| --- | --- |
| Names a program | That program |
| An STL or 3MF that they brought, to check or mend | `mesh-repair-mcp`. Don't redraw the part |
| A FreeCAD file, a technical drawing, or a strength analysis | FreeCAD, plugin `freecad-auto` |
| To watch the part being built, or a design with a timeline | SolidCraft, plugin `solidcraft-auto` |
| A script to read and change themselves, or a `.scad` file | OpenSCAD, plugin `openscad-mcp` |
| Gears that mesh, or a real screw thread, as the main thing | Sculta, plugin `sculta-auto` |
| Anything else | Open Maker's own tools |

Open Maker's own tools come first: only a part drawn there has sliders, keeps its versions, and gets the check before printing. Most printed things belong there. A part that merely has a threaded hole or a small gear among other features is "anything else", unless it must fit a bought part.

## After you chose another program

1. Say in one sentence which program and why. For FreeCAD and SolidCraft add that it opens by itself and that the first step can take a minute or two.
2. Read that plugin's page with `read_plugin`, once.
3. Work in millimetres. In Sculta, start the script with `units("mm")`.
4. Save STL or 3MF for printing, and STEP when the program can, in the person's Downloads folder. Tell them the full path.
5. Show it in Open Maker: if you have a tool `bring_part`, give it the STEP file's full path, then call `draw` with a program whose `build(p)` returns `brought("the name it gave")`, or a dict of several such parts. Without that tool, skip this step.
6. Say once that this part has no sliders in Open Maker, so they ask for changes in words.

If the program fails twice in a row, say what it answered, and offer to draw the part with Open Maker's own tools. Never draw one part in two programs.

## Few tokens

- Read only the page of the program you chose, and no reference page before you are stuck.
- Call no tool of a program you didn't choose. A call to FreeCAD or SolidCraft opens it.
- Put the steps of one feature into one call where the program allows it.
- Pictures cost most: one at the end, or when a number looks wrong. In Sculta pass `inline: false` when you write a picture to disk.
- Answer in the person's language, in a few sentences. Give sizes and the path, not the script.

The rules of the printing plugins for walls, gaps, overhangs and screws hold in every program.
