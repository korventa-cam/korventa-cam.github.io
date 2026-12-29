# KORVENTA CAM

Hi, and thanks for stopping by!

I'm an industrial mechanic and CNC programmer, and at home I mill as a hobby. I'm building KORVENTA for people who do the same. You open a drawing or a 3D model, pick a cutter, look at the simulation and save the G-code. That's it.

It opens DXF, STL and STEP files and saves G-code for GRBL, Mach3 and LinuxCNC. My own machine is an Anolex 3030 Evo Max with GRBL, and KORVENTA ran cleanly on it.

### [Download KORVENTA for Windows 10 and 11](https://github.com/korventa-cam/korventa-cam.github.io/releases/latest/download/KORVENTA_Setup.exe)

[Website](https://korventa-cam.github.io/) · [40 second video](https://korventa-cam.github.io/#video) · [What's new](https://korventa-cam.github.io/#new) · [Write to me](https://korventa-cam.github.io/#contact)

[![An impeller in a four-jaw chuck, simulated in KORVENTA](impeller.jpg)](https://korventa-cam.github.io/)

## What you can make with it

| Contour | Pocket | V-carving |
|---|---|---|
| ![Contour](contour.jpg) | ![Pocket](pocket.jpg) | ![V-carving](vcarve.jpg) |

| 3D roughing | 3D finishing |
|---|---|
| ![3D roughing](roughing.jpg) | ![3D finishing](finishing.jpg) |

You can also drill, face, chamfer, cut internal threads and engrave. Or turn a photo into a relief, touch it up yourself and mill it.

Not sure where to start? Automatic planning looks at your 3D model and picks a cutter for each step. You can put your part in one of 11 vises and chucks, and KORVENTA warns you if the cutter or the holder would hit the jaws.

The program speaks English, German, Spanish, Italian and Arabic.

## What does it cost?

Basic is permanently free of charge. That covers DXF drawings, 2.5D parts from STL and STEP, reliefs, drilling, engraving and saving G-code.

Pro adds 3D milling of curved surfaces, stock and vise, and the collision check. You can try all of it free for 60 days. You don't need a key, and the trial simply ends by itself.

Pro isn't on sale yet. The launch price will be €49, paid once, with 1 year of updates included. After that, another year of updates costs €19, only if you want it. No subscription, and Pro keeps working without it.

## Will it run on my PC?

- **Windows:** 10 or 11
- **Intel:** at least Core i5 from 2013, better from 2018
- **AMD:** at least Ryzen 3 from 2017, better Ryzen 5 from 2018
- **Memory:** at least 8 GB, better 16 GB
- **Recommended:** a PC with a graphics card

## Installing it

Double-click `KORVENTA_Setup.exe` and follow the steps. Windows will probably show a warning, because I haven't signed the installer yet. Click "More info", then "Run anyway".

## Please be careful

This is still a test version and it can have bugs. Run every G-code file in the air first, without material, for example with Z zero set 50 mm higher. Stay at the machine and keep the emergency stop within reach.

## Tell me what you think

Something doesn't work? Something is missing? Please tell me, that helps me a lot. In KORVENTA, open "Help" and then "Contact", or [write to me here](https://korventa-cam.github.io/#contact). I'd also love to hear which machine you use.

Happy milling!

---

You'll find the website and the installer here. The source code of KORVENTA is not public.

[Legal notice](https://korventa-cam.github.io/legal.html) · [Privacy](https://korventa-cam.github.io/privacy.html)
