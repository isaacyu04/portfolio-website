# Isaac Yu — Personal Website

Source for my Stats 140XP portfolio website, built with [Quarto](https://quarto.org).

- **Live site:** <!-- add Netlify URL after deploying -->
- **Contact:** [isaac.yu.04@gmail.com](mailto:isaac.yu.04@gmail.com) · [LinkedIn](https://www.linkedin.com/in/isaactyu/)

## Contents

| File | Purpose |
|---|---|
| `_quarto.yml` | Site configuration: title, navigation bar, theme |
| `index.qmd` | Home page: photo, bio, contact links (Quarto `jolla` about template) |
| `experience.qmd` | Education, work and research experience, selected projects |
| `resume.qmd` | Embedded resume with a download link |
| `files/Isaac_Yu_Resume.pdf` | Resume (CV) |
| `images/photo.jpg` | Profile photo |
| `styles.css` | Small style overrides |

## Reproduce

Requirements: [Quarto](https://quarto.org/docs/get-started/) 1.4 or later (bundled with recent RStudio). No R or Python packages are needed.

```bash
git clone <this-repo-url>
cd isaac-yu-140xp
quarto preview   # live local preview
quarto render    # builds the site into _site/
```

In RStudio: open `isaac-yu-140xp.Rproj`, then click **Render** (or **Build → Render Website**).

## Deploy (Netlify)

This repository is configured to build on Netlify from GitHub. Netlify installs the Quarto build plugin, runs `quarto render`, and publishes `_site/` after pushes to the connected branch.

1. In Netlify, choose **Add new site → Import an existing project**, authorize GitHub, and select `isaacyu04/portfolio-website`.
2. Use the repository's `netlify.toml` settings: publish directory `_site`; the Quarto plugin performs the render. Do not set the local RStudio Quarto executable path as the Netlify build command.
3. Deploy, then use **Site configuration → General → Change site name** to choose a readable `netlify.app` subdomain.

After deployment, add the public URL to the **Live site** line above.
