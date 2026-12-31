# Project index

A map of this repo for AI assistants, so you can open the right file first. It describes how the code works. The rules, the steps for adding projects, videos, icons and jobs, and the facts to keep consistent are in `../CLAUDE.md` (outside this repo).

Update this file when a file is added, moved or renamed, or when a template starts reading a new field.

## How the site works

- A static portfolio site made with Hugo. No theme, no npm packages, no CSS framework. One stylesheet, and a little plain JavaScript inside the templates.
- `layouts/_default/baseof.html` is the shell of every page: head, navigation, `main` block, contact line, scripts. Each page template fills the `main` block.
- Content is Markdown in `content/`. Most pages are a folder with `index.md` and its own images, videos and PDFs next to it.
- `data/*.toml` holds lists used by several pages. `assets/` is processed by Hugo; `static/` is copied as it is to the site root.

## To change X, open Y

| To change | Open |
|---|---|
| Homepage intro, buttons, social links | `layouts/index.html` ("Intro Section"); CSS "Homepage intro"; icons in `static/svg/`, photo `static/img/jewel.jpg` |
| Order of the homepage sections | `layouts/index.html` |
| Game video player | `layouts/_partials/game-reel.html` (HTML and script); CSS "Game videos"; files in `assets/videos/games/` |
| Which projects are on the homepage | `data/featured-projects.toml` |
| Look of a homepage project | `layouts/index.html` ("Featured Projects Section"); CSS `.projects`, `.project` |
| Project list page | `layouts/project/list.html` |
| Project list card | `layouts/_partials/project-card.html`; CSS "Project cards" |
| Project detail page | `layouts/project/single.html`; CSS "Project detail pages" |
| "Role · Team of N" line | `layouts/_partials/project-role.html` |
| Skills | `data/skills.toml`; look: `layouts/index.html` ("Skill Section"), `layouts/_partials/tech-list.html` |
| Tech icons | `data/tech.toml` and `assets/icons/` |
| Experience or education rows on the homepage | front matter in `content/experience/`, `content/education/`; look: `layouts/index.html`, CSS `.histories` |
| Experience detail page | `layouts/experience/single.html` |
| Education detail page | `layouts/_default/single.html` |
| Achievements | `data/achievements.toml` |
| Blog | `content/blog/`; list: `layouts/_default/list.html`; post: `layouts/blog/single.html` |
| CV page | `content/cv/index.md`, `layouts/_default/cv.html` (cards, viewer, script); PDFs in `static/pdf/`; CSS "CV page" |
| Menu items | `hugo.toml` (`menus.main`) |
| Navigation bar, theme button | `layouts/_partials/navigation.html`; CSS `nav`, "Theme switch in the navigation" |
| Theme colors | top of `assets/css/main.css` |
| Dark or light default, theme script | `layouts/_default/baseof.html` (`data-theme` on `<html>`, one script in the head, one at the end of the body) |
| Fonts | `@font-face` rules in `assets/css/main.css`; files in `static/font/` |
| Contact line at the bottom | `layouts/_default/baseof.html` (`footer.contact`); CSS "Last thing on every page" |
| Tab icon | `static/favicon.svg`, `static/favicon.png`, `static/apple-touch-icon.png`; linked in `layouts/_default/baseof.html` |
| Page title, description, share picture | head of `layouts/_default/baseof.html` |
| Publishing | `.github/workflows/hugo.yaml` |

## Page templates

| File | Used for |
|---|---|
| `layouts/index.html` | Homepage: intro, videos, experience, projects, skills, education, achievements |
| `layouts/project/list.html` | `/project/`: all projects, newest first, without `content/project/hidden/` |
| `layouts/project/single.html` | One project: header from the front matter, then the text |
| `layouts/experience/single.html` | One job |
| `layouts/blog/single.html` | One blog post: title, month, text |
| `layouts/_default/cv.html` | `/cv/`, chosen by `layout: cv` in the front matter |
| `layouts/_default/list.html` | Every other list: `/blog/`, `/experience/`, `/education/` |
| `layouts/_default/single.html` | Every other page; today that is education |
| `layouts/_default/_markup/render-link.html` | Every Markdown link. External links on project pages open in a new tab (a script in `baseof.html` also does this for all pages) |

## Partials

| File in `layouts/_partials/` | What it does | Input | Used in |
|---|---|---|---|
| `navigation.html` | Site name, menu, theme button | page | `baseof.html` |
| `game-reel.html` | Plays the homepage videos one after another, newest project first | none needed | `layouts/index.html` |
| `project-card.html` | One card on the project list | project page | `layouts/project/list.html` |
| `project-role.html` | Role and team size; hides the team if it is 1 | project page | `project-card.html`, `layouts/project/single.html` |
| `tech-list.html` | Tech icons, with or without names | dict: `tech` (list), `iconOnly` (bool) | `project-card.html`, `layouts/project/single.html`, `layouts/index.html` |

`gallery-folder.html`, `img.html`, `mp4.html`, `pdf.html` and `yt.html` in this folder are not called by any template. Markdown uses the shortcodes with the same names, so edit those instead.

## Shortcodes

In `layouts/shortcodes/`. File names in `src` are relative to the page's folder.

| Shortcode | What it does | Parameters | Used in |
|---|---|---|---|
| `img` | Centered image | `src`, `width` (100%), `caption` | most pages |
| `mp4` | Video with controls | `src`, `width` (100%) | most projects, one blog post |
| `pdf` | PDF in a frame, 600px high | `src`, `width` (100%) | certificates |
| `yt` | YouTube video, 16:9; accepts normal watch links | `src`, `width` (100%) | Sukebat |
| `gallery-folder` | Every image and video in a subfolder, in columns | `folder`, `src_prefix` (needed; full address of that folder), `image_class` | Waste Crusher |
| `gif-grid` | Row around `gif-card`s | `columns` (3) | Waste Crusher, thesis |
| `gif-card` | Framed GIF or silent MP4 with a name and caption | `src`, `name`, `text`, `color`, `alt` | Waste Crusher, thesis |
| `art-row` | Puts `art` side by side | `align` (`end` or `start`) | Waste Crusher |
| `art-column` | Stacks `art` inside an `art-row` | `width` | Waste Crusher |
| `art` | Image at a chosen width; shrinks files wider than 1800px | `src`, `width`, `caption`, `alt`, `pixel="true"` | Waste Crusher |
| `tag` | Small label; also gets the class `tag-<text>` | the text, without a name | `content/education/ui/index.md` |

`gif-card` and `art` stop the build if the file is missing. `img`, `mp4` and `pdf` do not check.

## Front matter

`title` and `description` also fill the page title and share text in `baseof.html`, and `image` the share picture.

**Projects** (`content/project/`)

| Field | Homepage | List card | Detail page |
|---|---|---|---|
| `title`, `description`, `image`, `award` | yes | yes | yes |
| `date` (shown as month and year) | order of videos | yes, and order | yes |
| `role`, `teamSize`, `tech` | - | yes | yes |
| `techGroups` (list of `name`, `tech`) | - | - | replaces `tech` |
| `highlights`, `play`, `website`, `source` | - | yes | **not shown** |
| `frame` | border color of the project and its video | - | - |

**Other content**

| Type | Fields | Read by |
|---|---|---|
| Experience | `title`, `description` (company), `dateRange`, `impact` | `layouts/index.html`; the detail page skips `impact` |
| Experience | `date`, optional `weight` | order on the homepage: pages with a `weight` first, then newest |
| Education | `title`, `description`, `dateRange`, `date` | `layouts/index.html`, `layouts/_default/single.html`, `layouts/_default/list.html` |
| Blog | `title`, `date`; optional `description` | `layouts/blog/single.html`, `layouts/_default/list.html` |
| CV | `title`, `layout: cv`, `cvs` (list of `name`, `pdf`, `preview`, `color`) | `layouts/_default/cv.html` |

In `cvs`, `pdf` is a site address and `preview` is a picture in `content/cv/`. The `name` becomes the direct link: "Game Developer" is `/cv/#game-developer`, so renaming a CV breaks its link.

## Data files

| File | Shape |
|---|---|
| `data/featured-projects.toml` | `projects`: list of project titles, in display order |
| `data/skills.toml` | `areas`: list of words. `[[groups]]`: `name`, `tech` (list) |
| `data/tech.toml` | `"Name" = "icon"`, where the icon is the file name in `assets/icons/` without `.svg` |
| `data/achievements.toml` | `show` (bool). `[[items]]`: `title`, `description`, `dateRange`, `url` |

## Guide to `assets/css/main.css`

Search for the comment or selector. Rules for one part can be in several places, and later ones win, so search for every match before editing.

**Theme variables.** Light values are in `:root`, dark ones in `:root[data-theme="dark"]`. Change both.

- Text: `--color-text`, `--color-text-muted`, `--color-accent` (links, titles, active menu)
- Surfaces: `--color-bg`, `--color-surface` (cards), `--color-hover-bg` (also borders), `--color-code-bg`
- Icons: `--color-icon` (tech icons), `--social-filter` (the social icons are white files)
- `--frame-label`: how much of the frame color a GIF's name keeps
- `--frame` and `--columns` are set in the HTML by templates and shortcodes, not here

**Fonts.** Jersey 20 for titles, Poppins for text, JetBrains Mono for code.

**Sections, in file order**

1. Colors, fonts, `.page` (page width), `nav`, links
2. `.markdown ...`: text written in Markdown; `.fancy-header` and `h3`: section titles
3. "Projects" and "History": homepage projects, and the date rows also used by lists
4. "Container for the Masonry Layout": `.gallery`
5. "Homepage intro", "Game videos", "Homepage titles", "Homepage skills"
6. "Last thing on every page": contact line
7. "Project cards", `.award`, `.tech-list`, "Project detail pages"
8. "Phones": main phone rules
9. "Framed gameplay GIFs", "Theme switch in the navigation", "Hand-arranged art"
10. "Course type on the education page": `.tag`
11. "CV page", then phone rules for the CV page and video player

The phone width is `max-width: 600px`, in many separate blocks, each near the part it changes. Galleries and art rows also change at 900px, and project cards become two columns from 760px.

## Build, preview, publish

- Preview: `hugo server`, then open the address it prints.
- Check without writing files: `hugo --renderToMemory`. Read the warnings.
- `hugo` writes to `public/`, which Git ignores. Never edit it.
- A push to `main` runs `.github/workflows/hugo.yaml`, which builds the site and publishes it to GitHub Pages. That file pins its own Hugo version, which can differ from the local one.

## Pitfalls

- **Raw HTML in Markdown is dropped.** Hugo only warns "Raw HTML omitted". Use or add a shortcode.
- **Everything in a page's folder is published**, even files the page does not use. The same goes for `static/`.
- **Folder names are the addresses.** Old addresses are kept with `aliases` in the front matter, for example `/blogs/` in `content/blog/_index.md`. Links in Markdown and `src_prefix` contain full folder names, so search for the old name after a rename.
- **Hidden projects** are left out of the list and the project count, but their pages are built. The homepage video player does not check for them, so a video named after one would show.
- **Titles are keys.** `data/featured-projects.toml` must match a project's `title` exactly, and a wrong name is skipped without a warning. Homepage projects also need `image` and `description`.
- **Tech names are keys.** A name missing from `data/tech.toml` shows as text only. A name there without its SVG breaks the build.
- **Homepage videos** match the project's title or the end of its folder name. A file with no match is left out, with a warning.
- **`image` must be a file in the project's folder.** The homepage and detail page build its address without checking that it exists.
- **Dark is the default theme.** The choice is saved in the browser, so clear `localStorage` when testing the default.
- **CV viewer:** wide screens with a mouse open the PDF inside the page; phones go to the PDF itself. Test both.
- **"cv.html is unused"** from `hugo --printUnusedTemplates` is wrong: `/cv/` is built with it.
- **Do not use `hugo new`.** `archetypes/default.md` mixes TOML fields with YAML `---` lines, so the page it creates breaks the build. Copy the front matter of a similar page.
