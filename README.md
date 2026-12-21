# HUNE Lab website

Website for the Hydrology of Urban and Natural Environment (HUNE) Lab,
Department of Civil Engineering, KNUST. It's built for **GitHub Pages**:
GitHub turns these files into the website for free, and you don't need to
install anything.

Still to fill in: lab members (`_data/people.yml`) and news (`_data/news.yml`).
The research illustrations are simple schematics; swap in real figures or
fieldwork photos whenever you have them.

---

## 1. Put it online (about 10 minutes)

1. Sign in to [github.com](https://github.com) and click **New repository**.
2. Name the repository exactly **`CharGyam.github.io`**. GitHub then serves
   the site at **https://chargyam.github.io**, and the settings in
   `_config.yml` already match that address.
   (A different name, such as `hune-lab`, puts the site at
   `https://chargyam.github.io/hune-lab`; then set `baseurl: "/hune-lab"` in `_config.yml`.)
3. Make the repository **Public**, then click **Create repository**.
4. On the new repository page, click **uploading an existing file**. Drag in
   **everything inside this folder**, including the folders that start with `_`.
   Then click **Commit changes**.
   (If your computer hides files that start with `.`, don't worry: `.gitignore`
   is optional.)
5. Go to **Settings → Pages**. Under *Build and deployment*, set *Source* to
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
6. Wait a minute or two. The address of the site appears at the top of the
   Pages settings. The **Actions** tab shows each build as it runs.

Tip: a lab-wide GitHub **organization** (for example `hune-lab`) with a repo
named `hune-lab.github.io` gives the address `https://hune-lab.github.io`,
and several lab members can edit it.

---

## 2. Change the content

You can edit any file directly on github.com: open the file, click the pencil
icon, make the change, then click **Commit changes**. The site rebuilds itself
in about a minute.

| To change...                                  | Edit this file              |
|-----------------------------------------------|-----------------------------|
| Lab name, email, address, research profile links, colours | `_config.yml`   |
| Big headline, intro and picture on the home page | top of `index.html`      |
| Dr. Gyamfi's About me page (bio, ranks, courses, education) | `_data/about.yml` |
| Lab members and alumni                         | `_data/people.yml`         |
| Publications                                   | `_data/publications.yml`   |
| Gallery photos and captions                    | `_data/gallery.yml`        |
| News items (then add News to `nav` in `_config.yml`) | `_data/news.yml` |
| Research themes                                | `_data/research.yml`       |
| Green "enquiries" strip on the home page        | top of `index.html`        |
| Fonts, spacing, layout                         | `assets/css/style.css`     |

The `.yml` files are plain lists. Copy an existing entry and change the text.
Keep the indentation (spaces, not tabs) exactly as it is, and put text that
contains a colon (`:`) inside quotes.

### Photos

- **About me photo:** replace `assets/img/people/charles-gyamfi.jpg`, or upload
  a new file and change `photo:` in `_data/about.yml`.
- **People:** upload a square photo to `assets/img/people/` (e.g. `ama-mensah.jpg`)
  and set `photo: ama-mensah.jpg` for that person. Anyone without a photo gets
  their initials. A head-and-shoulders crop about 800 × 800 pixels works best.
  To add a team member, copy the example at the top of `_data/people.yml`.
- **Research figures:** upload to `assets/img/research/` and set `image:` in
  `_data/research.yml`.
- **Home page picture:** upload to `assets/img/` and set `hero_image:` at the
  top of `index.html`. A photo of the lab or field site works well. Delete the
  line to have no picture.

Keep images under about 500 KB so the site loads quickly.

### Gallery

Upload event photos to `assets/img/gallery/`, then add an entry to
`_data/gallery.yml` with the file name and a caption. Add the event name and
date when you know them. Photos straight from a phone can be large: resize them
to about 1600 pixels on the long side first (most phones and computers can do
this when exporting or sharing).

### Papers

- Set `selected: true` on a paper to also show it on the home page.
- Lab members are bolded automatically when an author name matches their
  `pub_name` in `people.yml` exactly (e.g. `Gyamfi, C.`). Give each new
  student a `pub_name` and their papers will show their name in bold too.
- `type` is `journal`, `chapter`, `conference` or `submitted`; each type gets
  its own section on the Publications page.
- Group names in `people.yml` (e.g. `PhD students`) must match the
  `people_groups` list in `_config.yml` exactly, capital letters included,
  or that group is hidden.
- `themes` links a paper to research themes (`climate`, `catchments`,
  `groundwater`, `quality`, `satellites`). The Research page shows each
  theme's newest papers, and its link filters the Publications page to that
  theme.
- For a PDF link, upload the file to an `assets/papers/` folder and set
  `pdf: /assets/papers/filename.pdf`, or paste a full web address.

### Colour

`accent` (green) and `cream` in `_config.yml` set the site's colours. Keep the
green dark so white text stays readable on top of it.

---

## 3. Optional

- **Custom domain** (e.g. `hune.knust.edu.gh`): ask your university IT to
  point the domain at GitHub Pages, then enter it under **Settings → Pages →
  Custom domain**.
- **Preview on your own computer:** install Ruby, then run
  `bundle install` and `bundle exec jekyll serve`, and open
  http://localhost:4000.
- **If a build fails:** the **Actions** tab shows the error. The cause is
  almost always a `.yml` file with broken indentation or an unquoted colon.
