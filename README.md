# adamhanzel — personal academic site

Plain static HTML, no build step.

```
index.html      about, research, publications, talks, tools, photos
cv.html         full CV (mirrors cv/Hanzel_CV.pdf)
demo/           Legislation Research Dashboard demo (index.html + demo_data.json)
images/         web-sized photos and book covers
css/style.css   one stylesheet for the whole site
```

## Preview locally

```
python3 -m http.server 8000
```
then open http://localhost:8000. (The demo fetches `demo_data.json`, so it needs
a server rather than `file://`.)

## Publish on GitHub Pages

1. Create a repo (e.g. `Ori-Pixel/ori-pixel.github.io`), push this folder to `main`.
2. Settings → Pages → Source: `main`, folder `/ (root)`.
3. The site appears at https://ori-pixel.github.io/ within a minute. Add a custom
   domain there if you buy one (a `CNAME` file is created for you).

## Updating the demo

Re-run `export_demo_graph.py` in the dissertation dashboard folder, then copy the
new `demo_data.json` here. `demo/index.html` is `demo.html` from that folder with
one back-link line added at the top of `.wrap`.

## Updating photos

Drop originals in `~/Pictures/photos_website`, resize with `ImageOps.exif_transpose`
(the phone photos carry a rotation flag), and add a `<figure>` to the Photos section.
