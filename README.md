# Knot Lab 3D — Pink & Purple Edition

**An interactive, calculus-first introduction to knot theory and mathematical biology.**

Knot Lab is a free, browser-based learning website for undergraduate students who know calculus but are new to knot theory. Through interactive 2D diagrams, rotatable 3D models, quizzes, and a mathematical plasmid-segregation experiment, students progress from knots and links to questions they can investigate in biological mathematics.

**Repository:** https://github.com/maggieha1/knot-theory-lab  
**GitHub Pages website:** https://maggieha1.github.io/knot-theory-lab/

> **Deployment note:** The website URL above is the expected GitHub Pages address. The site is available there only after GitHub Pages has been enabled and successfully deployed; this README does not indicate that the deployment is currently live.

## What students will learn

| Module | Topic | What you can do |
|---|---|---|
| 1 | What is a knot? | Explore and rotate the unknot, trefoil, figure-eight, and other knot models. |
| 2 | Knot diagrams and crossings | Change over/under crossings and compare 3D shapes with 2D projections. |
| 3 | Reidemeister moves | Investigate three local diagram moves that preserve knot type. |
| 4 | Knot invariants | Use Fox 3-coloring to distinguish selected knots. |
| 5 | Linking number | Explore oriented links and approximate the Gauss linking integral numerically. |
| 6 | DNA topology | Visualize circular DNA, links (catenanes), and schematic decatenation. |
| 7 | Plasmid loss | Build constraint graphs, calculate exact probabilities, and compare simulations. |
| 8 | From models to research | Examine assumptions, mathematical claims, and testable biological questions. |

The 3D explorer supports **drag-to-rotate, zoom, camera resets, and interactive controls**. The website also offers progress checkpoints, PNG and 3D-geometry exports, and CSV data for Python analysis. Appearance uses a **light pink, purple, and lavender theme**, not a black background.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox, or Safari).
3. Select a module and use its interactive activities.

No npm installation, build process, backend, API key, or external JavaScript library is required. All CSS and JavaScript for the GitHub-ready edition are embedded in `index.html`. WebGL is used when available, with a 2D canvas fallback for the 3D viewer.

## Publish or update on GitHub Pages

This repository is intended to publish from the **root of the `main` branch**.

1. Visit the [repository](https://github.com/maggieha1/knot-theory-lab).
2. Confirm that the file is named **`index.html`**, all lowercase, and located at the repository's **top level**—not inside a ZIP or a nested folder.
3. To update the website, upload or replace `index.html` and commit the change to `main`.
4. Open [Settings → Pages](https://github.com/maggieha1/knot-theory-lab/settings/pages).
5. Under **Build and deployment**, select:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/(root)`
6. Save if necessary, then visit the [Actions tab](https://github.com/maggieha1/knot-theory-lab/actions) to check for a successful Pages deployment.
7. Open the [published site](https://maggieha1.github.io/knot-theory-lab/).

**Important:** Upload the *files extracted from the release ZIP*, not the ZIP itself. If using the single-file edition, upload `index.html` directly. GitHub Pages is not the same as the GitHub source-file viewer.

### Recommended files

```text
knot-theory-lab/
├── index.html          # Required: complete standalone website
├── README.md           # Project information and deployment instructions
├── .nojekyll           # Optional: bypass Jekyll processing
└── diagnostics.html    # Optional: check browser support
```

Only `index.html` is required to run this particular standalone site. The optional `.nojekyll` and `diagnostics.html` files are available in the GitHub-fixed package; do not worry if they are absent from your repository.

## Troubleshooting

| Problem | What to check |
|---|---|
| GitHub Pages shows **404** | Confirm Pages is enabled; ensure `index.html` is at the root of the selected branch/folder; check deployment status in **Actions**. |
| GitHub shows the **README but not the website** | The repository home page is not the published site. Use the `maggieha1.github.io/knot-theory-lab/` URL. |
| The **old theme** appears | Hard-refresh with **Ctrl+Shift+R** (Windows) or **Cmd+Shift+R** (Mac), or try a private window. Confirm your latest commit contains the new `index.html`. |
| The **page is blank / buttons fail** | Enable JavaScript, check the browser console for errors, and share the error text when asking for help. |
| The **3D view is blank** | Try a current browser with WebGL enabled. If you uploaded `diagnostics.html`, open `/knot-theory-lab/diagnostics.html` on the Pages domain. |

If the issue persists, share the [live site URL](https://maggieha1.github.io/knot-theory-lab/) and describe what you see (404, blank page, old site, or nonresponsive 3D controls).

## Mathematical model: plasmid loss

In Module 7, plasmid copies are represented by vertices of a graph. Candidate unresolved connections are edges. Each edge resolves independently with probability `q`. Under the **explicit modeling assumption** that each remaining connected component segregates as one unit and independently chooses either daughter with probability `1/2`, the probability that a **specified daughter** receives no plasmid is

\[
P_{\mathrm{loss}}(q)
= \sum_{F\subseteq E} q^{|E|-|F|}(1-q)^{|F|}\,2^{-c(F)},
\]

where `F` is the set of unresolved edges and `c(F)` is the number of connected components of the resulting graph, including isolated vertices.

For a chain graph of `n` plasmid copies, this becomes

\[
P_{\mathrm{loss}}(n,q)=2^{-n}(2-q)^{n-1}.
\]

These expressions describe **a specified daughter's loss probability**. In the model with at least one initial plasmid copy, the event that **at least one daughter** receives no plasmid has twice this probability. The distinction matters when comparing a model with experimental observations.

### Important scientific limitations

- The 3D DNA structures are **schematic educational visualizations**, not atomistic or molecular-dynamics simulations.
- A topological link does **not automatically imply** that DNA circles co-segregate: that is an additional biological hypothesis to test.
- Graph edges represent **hypothetical segregation constraints**, not a demonstrated physical realization of every graph as a DNA catenane network.
- The numerical Gauss integral is an approximation; knot and link invariants should be interpreted with their stated assumptions.
- The plasmid-loss model is **not calibrated to experimental data** and should not be presented as a validated prediction of bacterial plasmid stability.

## Possible student research directions

Students can begin by proving formulas for specific graph families, deriving monotonicity or bounds on loss probability, studying dependent edge-resolution mechanisms, comparing exact results to Monte Carlo simulations, or fitting an explicitly defined segregation model to publicly available experimental data.

## Technology

- HTML5, CSS3, and vanilla JavaScript
- Browser-native WebGL and Canvas 2D
- Standalone static hosting with GitHub Pages
- No external build tools or runtime dependencies

## Project status and reuse

This is an educational and research-training project. If you want to permit others to copy or modify the code, add a `LICENSE` file with the terms you choose. Until then, no open-source license is specified in this repository documentation.
