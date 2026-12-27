# 🎏 Koi Pond V2

▶ **Live: https://thirteenhere.github.io/KoiPondV2/**

Interactive top-view koi pond, fullscreen and touch-reactive:

- **Tap** the water — ripples spread and nearby koi dart away
- **Drag** your finger — ripples trail and the koi follow you
- **Double-tap / 🍡 Feed** — drop food pellets, koi gather and gulp them
- **✏️ Edit** — everyone can customise their own pond: water colour, cool↔warm, ripple strength, reflection, caustics, koi count/speed/size, lily pads, rain + amount, dragonflies, petals, time of day and graphics. Settings auto-save on the device (localStorage); **🔗 Share** copies a link with the settings in the URL so anyone opening it sees your pond; **↺ Reset** restores defaults
- **🌧️ Rain**, **☀️/🌇/🌙** day–sunset–night (stone lanterns + fireflies), **⛶** fullscreen, **⚙️** graphics Low/Mid/High with adaptive quality for max fps

3–20 procedurally-painted koi (editable count) (kohaku, sanke, yamabuki, karasu, shiro utsuri…), lily pads, lotus flowers, cattails and dragonflies.

**Water v2:** dynamic heightfield wave physics (touch/rain/food/koi wakes propagate, interfere and reflect off the banks; lily pads ride the sim), soft Fresnel sky reflection with blurred procedural clouds + sun/moon glint, and caustic depth of field (crisp caustics in the shallows, blurred + depth-fogged in the deep, wave refraction on the pond floor). Graphics Low/Mid/High scales the wave grid (48×96 / 64×128 / 80×160), reflection octaves and caustic taps, with adaptive DPR for max fps.

Built with Three.js + **Recast** navigation (koi pathfind around rocks/lilies), **Jolt** physics (floating food pellets), **FastNoiseLite** (pond shape, banks, rock displacement) and **meshoptimizer** (rock mesh simplification). Wicked Engine / Terrain3D are native Godot/C++ tools and can't run in a browser page, so their web equivalents above are used instead.

## 🤝 Anyone can improve this pond
Fork it, make it better, and send a Pull Request — or open an issue with a bug or idea. See [CONTRIBUTING.md](CONTRIBUTING.md) for how. Bug/idea issue templates and a PR template are included.

Made with ❤️ by Thirtéèn
