# COBE Business Stories

An editorial "Business Stories" version of the COBE Case Study Library — the same client
insights reshaped into a story-first format (Starting Point → Realisation → The Work → Outcome).

- **Format** adapted from the Dr Ameet Parekh "Business Stories" team handoff (static HTML/CSS/JS, no build step).
- **Content** generated from the COBE Case Study Library: 72 client stories (the 7 guest podcasts are excluded, since this format is for owners who worked with Dr Ameet Parekh).
- **Programmes:** COBE (69) and PLATINUMM (3 edited award films). BSA/BSB show an honest empty state until stories are added.
- Each story page embeds the client's video (YouTube testimony, or the self-hosted edited film).

## Files
- `index.html` — landing, programme/industry/challenge filters, story cards
- `story.html` — story detail (4-part narrative + video)
- `write.html` — submission form (front-end only; set `SUBMISSION_ENDPOINT` in `app.js` to activate)
- `methodology.html` — editorial method
- `style.css`, `app.js`, `videos/`, `posters/`

The submission form does not transmit while `SUBMISSION_ENDPOINT` is blank. Story results are
individual experiences, not typical or guaranteed outcomes.
