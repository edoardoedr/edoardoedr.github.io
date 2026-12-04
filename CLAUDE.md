# Sito accademico di Edoardo (al-folio)

Sito personale costruito con il template [al-folio](https://github.com/alshedivat/al-folio) v1. Destinazione: `https://edoardoedr.github.io` (repo `edoardoedr/edoardoedr.github.io`, `baseurl` vuoto).

`AGENTS.md` e `docs/` vengono da al-folio e parlano del repo del template (lì il baseurl è `/al-folio`): qui non vale. Per capire come funzionano layout e gem si possono consultare, ma il contenuto del sito sta solo in:

| File | Contenuto | Fonte nel CV |
|---|---|---|
| `_config.yml` | nome, url, descrizione, opzioni | `CV/Data/personal_info.tex` |
| `_data/socials.yml` | link social, email, PDF del CV | `personal_info.tex` |
| `_pages/about.md` | home: bio e interessi | `bio.tex`, `skills.tex`, `positions.tex` |
| `_news/` | notizie in home | posizioni, premi, paper |
| `_bibliography/papers.bib` | pubblicazioni (`selected={true}` = in home) | `CV/Data/publications.bib` |
| `_projects/` | pagine dei progetti | README delle repo |
| `_pages/teaching.md` | didattica, tesi, talk, service | `teaching_experience.tex`, `academic_supervision.tex`, `invited_talks.tex`, `peer_reviewing_service.tex` |
| `_data/cv.yml` | pagina CV | `positions.tex`, `education.tex`, `grants.tex`, `honours_awards.tex`, `skills.tex` |
| `assets/pdf/CV_Edoardo_De_Rose.pdf` | PDF scaricabile | `CV/CV_Academic.pdf` (dopo `make moderncv`) |

Nella pagina CV le sezioni vengono riconosciute dal nome: usare `Experience`, `Education`, `Awards`, `Skills`, `Languages` (nomi diversi come "Positions" escono vuoti).

## Anteprima locale

`../.claude/serve-website.sh` avvia `jekyll serve` su http://localhost:4000 (Ruby di Homebrew, gem in `~/.bundle-website`, output in `~/.cache/website-site`: niente build dentro Drive). Serve `LANG=en_US.UTF-8`, altrimenti il build fallisce.

## Git e pubblicazione

- Cartella git fuori da Drive: `~/.git-dirs/website`. Remote `upstream` = al-folio (per aggiornamenti del template).
- Il workflow `.github/workflows/deploy.yml` compila e pubblica sul branch `gh-pages` a ogni push su `main`. Gli altri workflow di al-folio sono stati tolti.
- Un push pubblica subito: farlo solo se Edoardo lo chiede.

## Progetti per research interest (deciso il 2026-12-04)

- `_pages/projects.md` ha `display_categories` = i 7 research interest di `CV/Data/skills.tex`, nello stesso ordine del README del profilo GitHub. Ogni progetto in `_projects/` ha una di queste `category`; `importance` ordina dentro la categoria (1x XR, 1x KD, 2x robotics, 3x imaging, 4x foundation models, 5x diffusion, 6x agents).
- Per ogni paper c'è un progetto che lo cita (`{% cite ... %}`). Senza codice pubblico: "Code coming soon"; senza codice né paper: "Work in progress".
- `papers.bib` contiene tutti i 15 lavori del CV; `selected` uguale alle "Selected publications" del profilo GitHub.
- Repo `edoardoedr.github.io` non trovata su GitHub il 2026-12-04: il sito non risulta ancora pubblicato.
