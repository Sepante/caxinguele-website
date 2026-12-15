# Performance posters

Save artwork here with a date and short event name, for example `2026-04-11-maracatu-em-viena.webp`. JPG, PNG, and WebP work.

In `index.html`, add a link within the matching gig's `.gig-details` or within the upcoming concert card. Use the same relative path for the thumbnail and the full-size image.

```html
<a class="gig-poster" href="posters/2026-04-11-maracatu-em-viena.webp">
  <img src="posters/2026-04-11-maracatu-em-viena.webp" loading="lazy"
    alt="View the Maracatu em Viena anniversary concert poster">
</a>
```

Include the artwork file when committing. To link to a poster on an organizer's site instead, use a text link with the same class. Cards without a poster link keep their compact layout.
