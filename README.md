# 🎏 Koi Pond V2

▶ **Live: https://thirteenhere.github.io/KoiPondV2/**

Interactive top-view koi pond, fullscreen and touch-reactive:

- **Tap** the water — ripples spread and nearby koi dart away
- **Drag** your finger — ripples trail and the koi follow you
- **Double-tap / 🍡 Feed** — drop food pellets, koi gather and gulp them
- **🌧️ Rain**, **☀️/🌇/🌙** day–sunset–night (stone lanterns + fireflies), **⛶** fullscreen, **⚙️** graphics Low/Mid/High with adaptive quality for max fps

12 procedurally-painted koi (kohaku, sanke, yamabuki, karasu, shiro utsuri…), lily pads, lotus flowers, cattails and dragonflies.

**Water v2:** dynamic heightfield wave physics (touch/rain/food/koi wakes propagate, interfere and reflect off the banks; lily pads ride the sim), soft Fresnel sky reflection with blurred procedural clouds + sun/moon glint, and caustic depth of field (crisp caustics in the shallows, blurred + depth-fogged in the deep, wave refraction on the pond floor). Graphics Low/Mid/High scales the wave grid (48×96 / 64×128 / 80×160), reflection octaves and caustic taps, with adaptive DPR for max fps.

Built with Three.js + **Recast** navigation (koi pathfind around rocks/lilies), **Jolt** physics (floating food pellets), **FastNoiseLite** (pond shape, banks, rock displacement) and **meshoptimizer** (rock mesh simplification). Wicked Engine / Terrain3D are native Godot/C++ tools and can't run in a browser page, so their web equivalents above are used instead.

Made with ❤️ by Thirtéèn
