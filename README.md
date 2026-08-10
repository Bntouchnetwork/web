# globalnetmortgage.com — standalone build

**Every page in this folder is self-contained.** CSS, JavaScript, translations, the logo and the
photographs are all embedded inside each `.html` file. There is no `assets` folder, because there
is nothing left to put in one.

## Why this version exists

The regular build keeps CSS and images in an `assets/` folder, which is the right way to build a
site: the browser caches those files once and reuses them across pages. But it only works if that
folder actually reaches the server. GitHub's drag-and-drop uploader silently skips folders, and
when `assets/styles.css` is missing the site renders as plain black text on white — the HTML
arrives, the styling does not.

This build removes that failure mode. Upload the `.html` files and the site works, whatever else
happens.

## How to deploy

1. Unzip.
2. Upload all the `.html` files plus `.nojekyll`, `favicon.ico`, `robots.txt` and `sitemap.xml` to
   the root of your GitHub Pages branch. Select them all at once — no folders involved.
3. Settings → Pages → deploy from branch → `/ (root)`.
4. Hard-refresh: Ctrl+Shift+R, or Cmd+Shift+R on a Mac.

## The trade-off

| | Regular build | This build |
|---|---|---|
| Home page | 27 KB | 1.3 MB |
| Other pages | ~24 KB | ~1 MB |
| Total | 3 MB | 26 MB |
| Caching between pages | yes | no |
| Works without the assets folder | no | yes |

Each page carries its own copy of everything, so nothing is shared between pages and the browser
re-downloads the styles on every navigation. On a phone connection the second page will feel
slower than it should.

Use this build to get the site live today. Once you confirm the `assets` folder uploads correctly
— check that `SEU-ENDERECO/assets/styles.css` opens in the browser — switch back to the regular
build, which is meaningfully faster.

The only external dependency left is Google Fonts. If it is blocked, the site falls back to system
fonts and remains fully usable.
