# ITHRA Digital Twin — GitHub Pages starter

A bilingual (English/Arabic) exploratory web concept for the King Abdulaziz Center for World Culture (Ithra), Dhahran.

## Included
- Interactive Three.js exterior massing concept with orbit, zoom, labels and estimated path overlays.
- Schematic, clickable floor-zone diagrams (ground, lower and upper levels).
- Qualitative visitor-circulation scenario (not sensor/occupancy data).
- Embedded link to the official Ithra 360° virtual tour.
- English/Arabic language toggle and responsive layout.
- GitHub Actions workflow for automatic GitHub Pages deployment.

## Important accuracy note
This is **not** an official Ithra model, measured BIM model, verified set of floor plans, or live crowd analytics product. The 3D forms and internal zone diagrams are conceptual interpretations based on public descriptions of the architecture and facilities. The visitor routes and intensity indicators are illustrative assumptions. Replace these with approved drawings, verified room data, and authorized occupancy data before operational use.

## Publish to GitHub Pages
1. Create a new GitHub repository, e.g. `ithra-digital-twin`.
2. Upload the contents of this folder to the repository root (make sure `.github/workflows/deploy.yml` is included).
3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Push to the `main` branch. The workflow deploys the site automatically.
5. Open **Actions** to confirm the `Deploy to GitHub Pages` workflow succeeds. Then visit **Settings → Pages** for the public URL.

GitHub Pages is public. Do not upload confidential plans or data.

## Local preview
Because the 3D module uses ES modules, serve the folder from a local web server rather than opening `index.html` directly. For example:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## References
- Snøhetta project page: https://www.snohetta.com/projects/king-abdulaziz-centre-for-world-culture-ithra
- Ithra official overview: https://www.ithra.com/en/about-ithra
- Ithra official tours and 360° tour: https://www.ithra.com/en/visit-ithra/tours-ithra
- Official 360° tour: https://360.ithra.com/

## Next step for a verified digital twin
Obtain permission to use current architectural floor plans, room schedules, accessibility routes, entrance/exit locations and any approved occupancy data. Convert verified drawings to a consistent coordinate system, then replace the schematic SVG zones and conceptual 3D forms with surveyed/BIM-derived geometry.
