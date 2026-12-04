# Discover Jaffna — Leaflet R Markdown webpage

## Files
- `index.Rmd` — the R Markdown source document.
- `README.md` — these instructions.

## 1. Render the webpage
Install R and RStudio, then run this in the RStudio Console:

```r
install.packages(c("rmarkdown", "leaflet", "dplyr", "htmltools"))
rmarkdown::render("index.Rmd", output_file = "index.html")
```

## 2. Publish with GitHub Pages
1. Create a **public** GitHub repository (for example, `jaffna-leaflet-map`).
2. Upload `index.Rmd`, `index.html`, and `README.md` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your page URL will be:
   `https://YOUR-GITHUB-USERNAME.github.io/jaffna-leaflet-map/`

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. The live URL does not exist until you publish the repository.

## Notes
- The document creation date is set to 4 December 2026.
- The map is an interactive Leaflet map with clickable markers, pop-ups, a legend, and zoom controls.
- Internet access is needed to load the basemap tiles.
