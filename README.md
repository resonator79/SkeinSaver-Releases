# Skein

**A macOS screensaver of light and thread.**

![The Clifford torus in Nacre: silk ribbons under glass](screenshots/clifford-torus-nacre.jpg)

Skein draws mathematical structures as threads of light, silk ribbons and
glossy tubes, slowly turning, morphing from one form to the next while the
camera drifts and racks focus through them. It began as the Hopf fibration,
a way of filling four-dimensional space with circles where every circle
links every other, and grew into five modes:

- **Hopf fibration:** hundreds of interlinked circles from the 3-sphere,
  in fifteen forms, from nested tori to whirlpools and blossoms.
- **4D polytopes:** the regular polytopes of four dimensions (tesseract,
  16-cell, 24-cell, 600-cell, 120-cell), turning through the fourth
  dimension.
- **Strange attractors:** Lorenz, Aizawa, Thomas, Halvorsen, Rössler and
  Dadras, traced by thousands of particles.
- **Field lines:** the magnetic field around a current flowing through a
  ring, a Hopf link, a trefoil and other knots.
- **Hopfion of light:** the Hopf fibration as a pulse of light, its knotted
  field lines streaming outward with the light, and back.

## Download

**[Download Skein from Releases](https://github.com/resonator79/SkeinSaver-Releases/releases)**:
take `Skein-….zip` (about 2.5 MB) from the newest release.

Needs macOS 14 Sonoma or later, on Apple silicon or Intel. Skein is signed
and notarized by Apple, so it opens without warnings.

## Install

1. Unzip the download and double-click **Skein.saver**. macOS asks whether
   to install it for you or for all users.
2. Choose **Skein** in System Settings > Screen Saver (on macOS 14,
   System Settings > Wallpaper > Screen Saver).
3. Optional: drag **Skein Preview** into your Applications folder. It plays
   the screensaver in a window with every option beside it, so you can
   try things out live, then click **Use in Screensaver** to keep them.

To remove Skein, delete `Skein.saver` from `~/Library/Screen Savers`
(or `/Library/Screen Savers` if you installed it for all users), and Skein
Preview from Applications.

## Gallery

| | |
|---|---|
| ![Whirlpool in silk ribbons](screenshots/whirlpool-ribbons.jpg) | ![The Clifford torus as chrome tubes](screenshots/chrome-noodles.jpg) |
| Whirlpool, silk ribbons, Spectrum | Clifford torus, chrome tubes under glass |
| ![The hopfion of light](screenshots/hopfion-of-light.jpg) | ![The 24-cell in twisted rope](screenshots/polytope-rope.jpg) |
| Hopfion of light, ribbons | The 24-cell in twisted rope, Aurora |
| ![The 24-cell as ceramic tubes](screenshots/polytope-ceramic.jpg) | ![The Rössler attractor in ribbons](screenshots/rossler-ribbons.jpg) |
| The 24-cell as glazed ceramic tubes | Rössler attractor, ribbons |
| ![Field lines around a ring of current](screenshots/field-lines-spring.jpg) | ![Glowing threads and glass shells](screenshots/glowing-threads.jpg) |
| Field lines coiling round a ring of current | Nested tori: glowing threads and glass, Glacier |
| ![A Hopf link in the Christmas palette](screenshots/christmas.jpg) | |
| Hopf link, Christmas palette | |

Still frames don't show the motion: everything turns, breathes and morphs,
light travels along the threads, and the camera glides in and out.

## Options

Open them from the Options button in Screen Saver settings, or in Skein
Preview.

- **Scene:** the mode and form (one, or a new one at each change), how
  long each form holds, motion speed, palette (ten of them, including
  Christmas; or a new one with each form; or one that follows the time of
  day), brightness, and, in the Hopf mode, captions that explain the maths
  you're seeing.
- **Threads:** plain light, shaded wire, silk ribbons, or solid tubes:
  noodles, crawling worms or twisted rope, in a finish of your choice
  (glossy, satin, ceramic, metal or pearl).
- **Effects:** pulses and comets of light travelling along the threads,
  sparkle, colour waves, glass shells, bloom, light trails, a lens finish,
  depth haze.
- **Quality:** 240 to 960 circles, 30 or 60 fps.

The Options panel shows what your choices cost on your Mac's graphics. Skein
is light on the CPU (a few percent of one core): everything is drawn on the
GPU. On battery or in Low Power Mode it holds itself to 30 fps.

If the Options button does nothing (it can fail on macOS 26 Tahoe for
screensavers not made by Apple), quit System Settings and try again, or set
things up in Skein Preview and click **Use in Screensaver**.

## Feedback

Found a bug, or have an idea? [Open an issue](https://github.com/resonator79/SkeinSaver-Releases/issues).

## Licence

MIT: see [LICENSE](LICENSE).
