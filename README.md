# Onboarding Fraud Blog: Django template tags

**Django template tags** for fintech and marketplace teams.

## What is it?

A blog post series about fake sign-ups, with a detector demo. It embeds the face search widget.

## How do I use it?

- Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- Set `FACESEEK_REF = "YOURCODE"` in settings.
- `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

`{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

## Anything that can go wrong?

- The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.
- With a CSP middleware, allow https://www.faceseek.online for scripts.

## Is it okay to run searches on anyone?

No. Demo only; production fraud checks need proper vendors. Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

## Is there more?

Everything in this repo runs on your machine. The hosted FaceOnLive alternative is https://faceonlive.com/face-search-online/.

## License

MIT
