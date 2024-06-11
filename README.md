# catfish-checker-express

Is that profile photo real?

Someone new keeps dodging video calls. Before you get attached, see where their photos show up.

This is the Express server version of that page. It shows the face search widget and ai and deepfake detector widget from FaceSeek, so visitors can try the check without leaving.

Demo: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/ (Hugging Face Space, runs in the browser).

## Get it running

- [ ] `npm install`
- [ ] `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Notes

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

- If you add helmet or a CSP, allow https://www.faceseek.online for scripts.
- The referral code is stripped to letters, digits, dash and underscore before it reaches the page.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

---
Early. It does what is described here and little else. MIT licensed.
