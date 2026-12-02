# Athirah's technical writing site

My personal site, built with [Jekyll](https://jekyllrb.com/) and published with GitHub Pages.

## How to add a new article

1. Create a new file in the `_writing` folder, for example `_writing/my-new-article.md`.
   The file name becomes the web address: `/writing/my-new-article/`.
2. Start the file with this header, then write the article in Markdown below it:

   ```
   ---
   title: My new article
   description: One sentence that sums it up. Shows on the homepage card and in Google.
   order: 7
   ---
   ```

   `order` sets where the article appears on the homepage (lowest first).
3. Commit the file. GitHub Pages rebuilds the site in a minute or two.

## Where things live

| What | Where |
| --- | --- |
| Articles | `_writing/` |
| Homepage (Work, About, Contact) | `index.html` |
| Header and footer | `_layouts/default.html` |
| Article page layout | `_layouts/article.html` |
| Colours and fonts | `assets/css/style.css` (top of the file) |
| Site title and description | `_config.yml` |

## Story placeholders

Lines like `<!-- YOUR STORY: ... -->` are notes to myself. They don't show on the site.
Replace them with a real story when I have one.
