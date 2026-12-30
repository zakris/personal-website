# Personal website

Plain HTML + one CSS file. No build step, no JavaScript.

```
index.html          About page (links to both blogs)
style.css           Shared styles (auto light/dark)
tech/index.html     Technical blog post list
life/index.html     Lifestyle blog post list
```

## Preview locally

```sh
cd personal-website
python3 -m http.server 8000
# open http://localhost:8000
```

(Links are root-relative, e.g. `/style.css`, so use a local server rather than opening files directly.)

## Add a post

1. Copy an existing post (e.g. `tech/hello-world.html`) to `tech/my-new-post.html`.
2. Edit the title, date, and body.
3. Add a line to the top of the list in `tech/index.html`:
   ```html
   <li><time datetime="2027-01-05">Jan 5, 2027</time><a href="/tech/my-new-post.html">My new post</a></li>
   ```

## Deploy

Any static host works: GitHub Pages, Netlify, Cloudflare Pages, or Vercel. Upload the folder as-is.
