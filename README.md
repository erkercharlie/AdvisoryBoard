# Council: Digital Board of Advisors

An interactive proof of concept for exploring decisions through four distinct
reasoning lenses:

- Responsibility and long-term development
- Purpose and human-centered leadership
- Behavioral finance and room for error
- Mental models, incentives, and inversion

The interface supports individual advisor threads, full-board discussions,
follow-up conversations, and clickable handoffs from a board response into a
private advisor conversation.

## Run locally

Open `index.html` in a browser. No installation or build step is required.

For a local web server:

```powershell
python -m http.server 4173
```

Then visit `http://127.0.0.1:4173`.

## Publish with GitHub Pages

1. Create a new empty repository on GitHub.
2. Push the contents of this folder to its `main` branch.
3. Open the repository's **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.

GitHub will provide a public URL similar to:

`https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

## Important limitation

This version uses a local, rule-based response engine. It does not call an AI
model, retrieve source material, or persist conversations after the page is
closed. A production version would add an API backend, source-grounded advisor
profiles, authentication, and durable conversation storage.

## Disclaimer

This is an educational prototype. Its responses are fictional,
AI-style interpretations inspired by broadly documented public ideas. They are
not statements from, impersonations authorized by, or endorsements from the
public figures depicted. The app does not provide professional financial,
medical, legal, or psychological advice.

