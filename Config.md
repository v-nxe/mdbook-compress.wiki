The config for mdbook-compress goes under `[output.compress]` in your `book.toml` file. If you don't want to loose your HTML output, add `[output.html]` before tou add `[output.compress]`.

These are the config options. See what you can do

```toml
[output.compress]
# You can optionally specify a subtitle. If you don't the PDF
# won't include a subtitle
subtitle = ""
# Font sizes. Any heading after H6 will use the H6 font size
# All font sizes will become a u8
font_size.title = 12
font_size.h1 = 11
font_size.h2 = 10
# H3 is also used for the subtitle
font_size.h3 = 8
font_size.h4 = 7
font_size.h5 = 6
font_size.h6 = 6
font_size.text = 5
# Page configs
# Page size. One of: A4, US letter, US legal (see below for custom sizes)
page.size = "A4"
page.landscape = false
# Line and margin spacing. Both measured in millimeters (f64 internally)
page.spacing.line = 1.5
page.spacing.margin = [20.0, 20.0]
# See below
highlight = "all"
```

## Custom page size

If you want custom page sizes, you can give the `page.size` key a value like this

```toml
page.size = { x = 200, y = 900 }
```

The dimensions for width (x) and height (y) are both given in millimeters and can be integers or floats

## Highlighting

Code highlighting with highlight.js (what mdbook uses for the HTML) is pretty slow because it requires calling a node command. To fix this, this project uses syntect to do any highlighting. However, if you specify a custom highlight.js script in the _themes_ directory of your book, the code will use that.

You can change this though. The `highlight` value of the config can be one of:
- `"all"` (default)\
  Use highlight.js file when given otherwise use syntect 
- `"no-node"`\
  Always use syntect even if a highlight.js file is given
- `"none"`\
  Don't do any highlighting