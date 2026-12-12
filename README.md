# Personal website

Jekyll site for GitHub Pages. Four tabs: About, Journalism, Outreach, CV.
GitHub builds it automatically on every commit; nothing to install.

## Publish

1. On github.com, create a **public** repository named `USERNAME.github.io`
   (your GitHub username in place of `USERNAME`).
2. On the new repository page, choose **uploading an existing file**. Drag in
   everything inside this folder (the contents, not the folder itself) and
   commit.
3. Open **Settings → Pages**. Under "Build and deployment", set Source to
   **Deploy from a branch**, branch **main**, folder **/ (root)**.
4. After about a minute the site is live at `https://USERNAME.github.io`.

If you name the repository something else (say `website`), the site lives at
`https://USERNAME.github.io/website` and you must set `baseurl: "/website"`
in `_config.yml`.

## Edit

| To change                      | Edit                                         |
| ------------------------------ | -------------------------------------------- |
| Name, tagline, sidebar links   | `_config.yml`                                |
| Bio and headline on About      | `index.md`                                   |
| "Beyond the lab" items         | `index.md` (the `beyond:` list at the top)   |
| Film photos on About           | `_data/photos.yml` + `assets/img/photos/`    |
| Journalism clips               | `_data/journalism.yml` (copy a block)        |
| Intro text on Journalism       | `journalism.md`                              |
| Outreach entries               | `_data/outreach.yml`                         |
| CV content                     | `_data/cv.yml`                               |
| Tabs in the top bar            | `_data/navigation.yml`                       |
| Colors, spacing, type sizes    | `assets/css/main.css` (variables at the top) |

Editing a file on github.com (pencil icon) and committing republishes the site.

**Photo.** Add a square image at `assets/img/profile.jpg`, then set
`avatar: /assets/img/profile.jpg` in `_config.yml`.

**CV PDF.** Add `files/cv.pdf`, then set `cv_pdf: /files/cv.pdf` in
`_config.yml`. A "Download PDF" link appears on the CV page. Check the PDF for
anything you don't want public (e.g. a phone number) first.

## Fonts

The design follows the Simons Foundation site's type system: Founders Grotesk
(headings, interface), Tiempos Text / Tiempos Headline (reading text, large
serif lines) and Founders Grotesk Mono (small uppercase labels). Those are
commercial typefaces from Klim Type Foundry and need a web license; the files
on simonsfoundation.org cannot be reused.

Until licensed files are added, the site uses open-licensed stand-ins bundled
in `assets/fonts/`:

| Role           | Licensed font          | Stand-in (SIL Open Font License) |
| -------------- | ---------------------- | -------------------------------- |
| Sans           | Founders Grotesk       | Familjen Grotesk                 |
| Serif          | Tiempos Text, Headline | Source Serif 4                   |
| Mono labels    | Founders Grotesk Mono  | DM Mono                          |

To switch to the real fonts after buying a web license:

1. Put the `.woff2` files in `assets/fonts/licensed/`, named as listed in
   `assets/css/licensed-fonts.css` (or edit that file to match your names).
2. Set `licensed_fonts: true` in `_config.yml`.

Check that your license allows hosting the files in a public repository.

## Preview locally (optional)

Requires Ruby. Run `bundle install`, then `bundle exec jekyll serve`, and open
`http://localhost:4000`.
