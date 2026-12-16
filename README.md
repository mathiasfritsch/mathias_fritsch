# mathias-fritsch.pages.dev

Persönliche Website, gebaut mit [Hugo](https://gohugo.io/) (ohne Theme), gehostet auf Cloudflare Pages.

Inhalte anpassen: Angaben in `hugo.toml`, Texte in `content/`.

- Persönliche Angaben (Name, Rolle, Ort, Foto, E-Mail, Links): `hugo.toml` unter `[params]`
- Text der Startseite: `content/_index.md`
- Impressum: `content/impressum.md`
- Foto: nach `static/images/` legen und in `hugo.toml` als `photo = '/images/<datei>'` eintragen

Lokal ansehen: `hugo server`, dann http://localhost:1313

## Cloudflare Pages

| Einstellung | Wert |
| --- | --- |
| Framework preset | Hugo |
| Build command | `hugo --gc --minify` |
| Build output directory | `public` |
| Production branch | `main` |
| Umgebungsvariable | `HUGO_VERSION` = `0.152.2` |
