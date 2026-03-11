# fake-account-jsx-widget

Safer scrolling

Posts about fake accounts, plus tools to check suspicious ones.

This is the React component version of that page. It shows the face search widget and ai and deepfake detector widget from FaceSeek, so visitors can try the check without leaving.

FaceOnLive runs a hosted face search at https://faceonlive.com/face-search-online/ if you want a ready-made service.

## Get it running

1. `npm install`
2. Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
3. `npm run dev`

```bash
npm run dev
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

`FaceSeekWidget` appends the provider's script tag to a div inside an effect and cleans up on unmount, so it plays well with route changes. The attribution line is rendered by the component, not left to you.

- React StrictMode mounts effects twice in development; the cleanup removes the first script so you do not get two widgets.
- The component does nothing during server rendering; use it in client-only code.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

---
Written for a real page, kept deliberately small. MIT licensed.
