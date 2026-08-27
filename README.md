# WebDevPro Ultra Max 4 Master Template

A polished static website template for GitHub + Vercel deployments.

## Ultra Max 4 hero fix
The hero typewriter has been rebuilt to prevent overlapping timers, rapid retyping, layout jumps and background-slide flicker. Each typewriter instance is cancelled before a new slide starts, hero images are preloaded, and the hero uses a single controlled slide timeout.

Default timing is deliberately smoother: about 82ms per typed character, 1.85s hold time, 46ms erase speed, and 7.6s per hero slide. You can change these values in `assets/app.js`, but the cancellation logic should remain in place.

## Deployment
Upload all files to the repository root and import the repository into Vercel. Use Framework Preset **Other**. No build command or npm install is required.

## Rebranding
Edit `site-config.js`, replace the logo and hero/gallery images, and keep the structure intact.
