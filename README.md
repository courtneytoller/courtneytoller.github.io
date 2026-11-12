# courtneytoller.github.io

Personal portfolio site for Courtney Toller. Plain HTML/CSS, hosted on GitHub Pages.

## Structure

```
index.html            page content
styles.css            all styling (accent color = --accent at the top)
assets/
  favicon.svg
  Courtney_Toller_Resume.pdf   <- add your final resume here
  img/                         <- project screenshots / videos
```

## Swapping in project media

1. Save screenshots as `.webp` (or `.png`/`.jpg`) at about 1600×1000 (16:10) in `assets/img/`.
2. In `index.html`, change each `src="assets/img/...-placeholder.svg"` to your file name.
3. For a short video, use the commented `<video>` example in the first project card. Keep clips under ~15 seconds and a few MB.
4. Delete the placeholder `.svg` files when you're done.

## Publishing on GitHub Pages

1. Create a **public** repo named exactly `courtneytoller.github.io`.
2. Upload these files to the repo root (or push with Git).
3. Repo **Settings → Pages**: Source = "Deploy from a branch", Branch = `main`, folder `/ (root)`.
4. After a minute or two the site is live at https://courtneytoller.github.io
