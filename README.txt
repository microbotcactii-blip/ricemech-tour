Konga prototype tour (portfolio embed)

Deploy: drag this whole folder onto Netlify (app.netlify.com > Add new site > Deploy manually).
Files: index.html + img/ (12 WebP screenshots, about 560 KB in total). No libraries, no fonts to load.

Embed in your case study:

<div style="position:relative;width:100%;aspect-ratio:16/10;min-height:560px">
  <iframe src="https://YOUR-SITE.netlify.app/" title="Konga prototype tour"
    style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:12px"
    loading="lazy"></iframe>
</div>

On phones it stacks: screenshot on top, text and buttons below.
Use arrow keys or swipe to move between steps.

To edit text or highlight boxes: open index.html and change the STEPS list.
spot:[x, y, width, height] are percentages of the screenshot.
