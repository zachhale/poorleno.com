# poorleno.com

Static archive of Poor Leno, Zach Hale's mixtape blog (2005–2007).

The original WordPress site ran on Heroku; the live domain now returns only a
Heroku application error. This copy was reconstructed in July 2026 from the
Internet Archive's Wayback Machine and is served via GitHub Pages.

The snapshot is taken from the site's mature standalone state (October 2007),
before Poor Leno was folded into its successor,
[blipbloop.net](https://github.com/zachhale/blipbloop.net). The 2008 captures
had already begun serving content and theme assets from blipbloop.net and so
were not used.

Mixtape audio (Poorleno Mixtape #1–7) is served from the `media.blipbloop.net`
S3 bucket — where the same files already live — referenced as
`https://s3.amazonaws.com/media.blipbloop.net/audio/mixtapes/...` so it loads
over HTTPS.

## Rendering note

The only archived copy of the theme stylesheet
(`wp-content/themes/mixtape-template/style.css`) is from 2006 and targets an
earlier version of the theme (a centered `#box` container, `.tracks` tables).
The 2007 markup actually served on these pages uses different containers
(`#wrap` → `#header` + `#content` → `#main` + `#side`, `.playlist` tables), and
the matching 2007 stylesheet was never captured by the Wayback Machine. Loaded
on its own, the 2006 CSS leaves the pages unstyled in the ways the Wayback
Machine itself shows: no column layout and default-blue links.

`wp-content/themes/mixtape-template/reconstruction.css` bridges that gap. It
restores the theme's intended centered-column layout and link colors for the
2007 markup, using the theme's own dimensions and colors (derived from the
archived elements). The archived `style.css` is loaded first and left
unmodified; the reconstruction rules layer on top.

## Known gap

The Rainydawg Radio Season 2, Show 1 recordings
(`/files/rainydawg-20071004-part{1,2,3}.mp3`) were never captured by the Wayback
Machine and are not on S3, so those three download links are dead. The
blipbloop.net archive leaves the same links untouched.
