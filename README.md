# Saurabh & Mayuri · Wedding Invitation

A single-page, scrollable wedding invitation website. No build step: everything is in `index.html`, and all illustrations are inline SVG.

## Flow
1. **Opening screen**: Lord Ganesha, palace arch, hanging brass bells with marigold garlands, peacocks and potted plants.
2. **Scroll screen**: S|M monogram, a golden scroll with a wax seal. Tap the scroll to unroll it and falling petals appear.
3. **Invitation**: groom, bride, date, weekday, venue, and Add to Calendar (Google and .ics).
4. **Celebrations**: Haldi, Mehendi, Sangeet, Wedding and Reception cards, each with an illustration, time, venue, colour theme and swatches.
5. Countdown, directions and the closing note.

## Editing
- **Events, times, venue and colours**: the `WEDDING` object near the top of the `<script>` in `index.html`.
- **Parents' names, wording and monogram letters**: search `index.html` for `________`, `Saurabh` and `Mayuri`.

## Hosting on GitHub Pages
In the repository, go to Settings → Pages. Under Source, choose "Deploy from a branch", then pick `main` and `/ (root)`. The site goes live at `https://<username>.github.io/<repo>/`.
