# Reconstitution Calculator

A Dynamic Life Peptides reconstitution calculator. It's a single web page with no build step: the logo, styles and code are all inside `index.html`.

## What it does

1. Enter the total mg in the vial.
2. Choose 3 mL or 5 mL of bacteriostatic water.
3. Enter the prescribed dose in mcg or mg.

It shows the concentration once mixed (mg/mL and mcg/mL), the units to draw up on a U-100 insulin syringe, the same amount in mL, and how many doses are in the vial. It warns when a dose is more than the vial holds, more than 100 units, or under 2 units.

## Hosting

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root. The calculator will be live at `https://<your-username>.github.io/reconstitution-calculator/`.
- Or upload `index.html` to any web host, or open it directly in a browser.

For use under the supervision of a licensed healthcare professional. Calculations are for reference only; verify every dose against the prescription.
