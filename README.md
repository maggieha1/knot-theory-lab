# Knot Lab 3D · Pink & Purple · GitHub Pages

This is the **GitHub Pages edition**. The site is static, self-contained and has no external dependencies. The entire course and 3D renderer live in `index.html`.

## Upload the website (do not upload the ZIP itself)

1. On GitHub, open your website repository. Use a **public** repository if you are on GitHub Free.
2. Click **Add file → Upload files**.
3. **Extract the downloaded ZIP first**, then upload `index.html`, `.nojekyll`, `diagnostics.html`, and optionally `README.md` to the **repository root**, not to a folder. Commit to `main`.
4. In **Settings → Pages**, set **Source: Deploy from a branch**, **Branch: main**, **Folder: /(root)**, then **Save**. If you have a different publishing branch, choose that branch instead.
5. In **Settings → Pages**, click **Visit site** after the deployment succeeds. You can also check the **Actions** tab for the Pages build/deploy result.

Your repository should contain files like this **at its top level**:

```
my-knot-lab-repository/
├── index.html        <-- required, all lowercase
├── .nojekyll         <-- bypasses Jekyll processing
├── diagnostics.html  <-- optional troubleshooting page
└── README.md         <-- instructions, optional
```

**Do not** upload only `KnotLab_Pink_Purple_3D_GitHub.zip` or a folder containing `index.html` as a nested file. Do not upload the original file with its descriptive filename instead of `index.html`.

## Find the right website URL

* Repository `knot-lab` owned by `USERNAME`: `https://USERNAME.github.io/knot-lab/`
* Repository exactly named `USERNAME.github.io`: `https://USERNAME.github.io/`

`https://github.com/USERNAME/knot-lab/blob/main/index.html` is the source-file page, **not** the published website.

## When it still doesn't work

1. **GitHub 404 page** → Check `index.html` in root and `Settings → Pages` branch/folder. Check the **Actions** tab for a failed build.
2. **Old version shows** → Open in a private window, or hard-refresh with Ctrl+Shift+R (Windows) / Cmd+Shift+R (Mac).
3. **Page loads but 3D is blank** → Open `https://USERNAME.github.io/REPOSITORY/diagnostics.html`. The lesson page has a software canvas fallback for browsers without WebGL.
4. **Page loads but buttons do not respond** → Enable JavaScript and check for the pink error notice at the top. Send the live Pages URL and error text for precise debugging.

There is no `npm install`, build, API key, external script or CSS file.

The 3D models and plasmid-loss calculations are educational idealizations; do not interpret them as experimentally validated biological forecasts.
