# peopleHum Group Portal: clickable prototype

A design prototype for the peopleHum UX assessment, Option 1 (Governing Portal).
A group admin signs up, brings several companies under one account, proves each one is theirs, and lands on a group overview.

It is one static file. No build step, no dependencies.

## Run it

Open `index.html` in a browser, or host it free on GitHub Pages:

1. Push this folder to a GitHub repo.
2. Settings, Pages, Source: deploy from branch `main`, folder `/ (root)`.
3. Your prototype goes live at `https://<your-username>.github.io/<repo-name>/`.

## What you can try

- **Add companies three ways:** find on peopleHum, invite an admin by email, or upload a CSV.
- **Claim, transfer or create:** SwiftMove can be claimed, Swift Couriers needs a transfer from another group, and you can create a new company.
- **Prove ownership five ways:** admin approval, emailed code, GST number, document upload, work account.
- **Both sides of a request:** buttons marked "Prototype:" play the other person, such as the company admin approving.

## Demo values

| Field | Value |
| --- | --- |
| Emailed code | `482913` |
| GST number | `27AABCS1429B1Z5` |

Three wrong codes pause codes for 30 minutes. A wrong GST number counts down the checks left.

## Notes

- Typography is Outfit, loaded from Google Fonts, with a system sans fallback.
- Faces are illustrated SVGs drawn in the file. Names and companies are made up.
- Motion respects the reduced-motion setting. Everything works by keyboard.

## Images

- `img/peoplehum-logo.png` and `img/favicon.png` are the peopleHum logo and its mark.
- `people/*.jpg` are the six avatars (ritika, anil, rahul, kavya, meera, sam). Square crops work best. If one is missing, the page falls back to a built-in illustrated portrait.
- `img/*.jpg` are the scene photos used on the welcome, group, companies, verify, success and overview screens.

The photos are stock images supplied for this design assessment. Check their licences before you publish the page publicly, and swap in your own files with the same names if needed.
