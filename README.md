<img src="icon.svg" width="96" alt="">

# scelta-cad

A plugin for [Open Maker](https://github.com/afterlight-engineering/open-maker), made of one page. It tells your AI which program to draw a part with, so that you don't have to name it each time: Open Maker's own tools, [Sculta](https://github.com/wrong-nebula/sculta), OpenSCAD, FreeCAD or SolidCraft.

"Scelta" is Italian for "choice".

## The rule

Open Maker's own tools come first, because only a part drawn there has sliders, versions and the check before printing. Another program is chosen only for what it alone does well:

| For | Program |
| --- | --- |
| An STL from elsewhere, to check or mend | Mesh Repair MCP |
| A FreeCAD file, a technical drawing, a strength analysis | FreeCAD |
| Watching the part being built, a design with a timeline | SolidCraft |
| A script to read and change yourself | OpenSCAD |
| Gears that mesh, real screw threads | Sculta |
| Anything else | Open Maker |

A program that you name yourself always counts first.

The whole page is in [skills/scelta-cad/SKILL.md](skills/scelta-cad/SKILL.md). It starts nothing on your computer.

## Good to know

Open Maker's own list tells the AI to use Sculta and OpenSCAD only when you ask for them, and your AI may follow that instead of this page. For Sculta, add sculta-auto and switch the one from the list off.

It goes well with [freecad-auto](https://github.com/jtj85/freecad-auto) and [solidcraft-auto](https://github.com/jtj85/solidcraft-auto), which open those programs by themselves, and with [sculta-auto](https://github.com/jtj85/sculta-auto), which lets the AI choose Sculta by itself.

## Licence

[MIT](LICENSE)
