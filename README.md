# Atria Villa | 360° concept tour V2
Residential visualization proof of concept for TrioGrid. Static site, no runtime backend, no tracking. Fictional 11 × 9 m G+1 villa on an indicative 18 × 24 m plot. Nineteen equirectangular Blender viewpoints, including independent upper-floor hallway and bedrooms, revised stair, front, left, right, rear, elevated, pool and parking. New compound, gated driveway and pool. Actual panorama images in dist/panos; rooms.json provides level, approximate mapped zone and degrees for initial view. WebGL with canvas fallback, pointer/touch/keyboard navigation, floor tabs, zoom/reset and fullscreen. Fixed panoramic points, not continuous free-walking geometry. Covers and overhead site view derive from the revised CGI model.

Concept floor and site plans are indicative and not construction drawings. Real project visuals require engineer-approved CAD/elevations, material specs, furniture and final client review. Concept renders are CGI, not actual photographs.

## Deployment
Static website; no dependencies, secrets, external API, or server database. Serve this directory as the website root. The Vercel configuration publishes the static files in this directory. Local test: `python -m http.server 8000`, then visit http://localhost:8000/.

This repository contains the web presentation and rendered media only, not the editable Blender working file.
