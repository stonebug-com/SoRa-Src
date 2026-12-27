# Umstellung auf Hugo 0.172.1

Das Theme benötigt jetzt mindestens Hugo 0.158.0. Die eigene Site-Konfiguration muss angepasst werden:

| Alt | Neu |
|---|---|
| `[author]` | `[params.author]` |
| `paginate = 7` | `[pagination]` mit `pagerSize = 7` |
| `languageCode = "de-ch"` | `locale = "de-ch"` |
| `disqusShortname = "x"` | `[services.disqus]` mit `shortname = "x"` |
| `googleAnalytics = "G-..."` | `[services.googleAnalytics]` mit `id = "G-..."` |

Ausserdem:
- Der Shortcode `gist` existiert in Hugo nicht mehr; durch normale Links ersetzen.
- Eingebettetes HTML in Markdown braucht `[markup.goldmark.renderer]` mit `unsafe = true`.
- Eigene Overrides unter `layouts/taxonomy/` liegen jetzt unter `layouts/category/`, `layouts/tag/`, `layouts/archive/` (`term.html`, `taxonomy.html`).
