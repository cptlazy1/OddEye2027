# OddEye website (Hugo prototype)

A rebuild of [oddeye.co](https://www.oddeye.co) as a static site made with
[Hugo](https://gohugo.io/). There is no database and no admin panel: pages are
Markdown files, and Hugo turns them into plain HTML.

## Run it on your computer

1. Install Hugo (the "extended" edition): `winget install Hugo.Hugo.Extended`
2. Open a terminal in this folder and run: `hugo server`
3. Open <http://localhost:1313>. The page reloads whenever you save a file.

To produce the final files for a web host, run `hugo`. The result is written to
the `public/` folder.

## Where things are

| What | Where |
| --- | --- |
| Site name, menu, email, phone, addresses, social links | `hugo.toml` |
| Homepage text (hero, numbers, services, reasons) | `content/_index.md` |
| Other pages | `content/*.md` |
| Blog posts | `content/blog/<post-name>/index.md` |
| Customer testimonials | `data/testimonials.yaml` |
| HTML templates | `layouts/` |
| Colours, fonts and all styling | `assets/css/main.css` |
| Logo, favicon, fonts | `static/` |

## Common edits

**Add a testimonial.** Open `data/testimonials.yaml`, copy one block and change
the text. The first three appear on the homepage, all of them on `/testimonials/`.

**Add a blog post.** Create a folder `content/blog/my-post/` with an `index.md`
in it. Copy the top section (between the `---` lines) from the existing post and
change the title, description and date. An image named `cover.jpg` in the same
folder becomes the cover.

**Turn on the contact form.** A static site cannot send email by itself. Create
a form endpoint at a service such as Formspree, then paste its URL into
`contactFormAction` in `hugo.toml`. Until then the Contact page shows an email
button instead of a form.

**Change the colours.** The colour values are at the top of
`assets/css/main.css`, under `:root`.

## Publishing a preview with GitHub Pages

The file `.github/workflows/pages.yml` builds the site and publishes it every
time you push to the `main` branch. To switch it on, open the repository on
GitHub, go to **Settings > Pages**, and set **Source** to **GitHub Actions**.
The preview address is then shown on that same page.

## What was not carried over from WordPress

- The **Pricing** page. It describes the older OddEye monitoring product and is
  not linked from the current menu.
- The **"Reach the unreachable"** block on the Features page. Its text refers
  to another company's offices.
- Stock photos and third-party product logos.
- The cookie notice. The new site sets no cookies and loads nothing from third
  parties.
