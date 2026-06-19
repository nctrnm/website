## **Name:** Matthew McGilvery
**Date:** June 18, 2026
**Topic:** Website Repository Structure

# Website Repository Structure

Generated: 2026-06-18T17:25:54-07:00

## Git Remotes
origin	https://github.com/nctrnm/website.git (fetch) [blob:none]
origin	https://github.com/nctrnm/website.git (push)
upstream	https://github.com/alii/website.git (fetch)
upstream	DISABLED (push)

## Branch
cleanup/website-map-pass

## Status
?? docs/

## Directory Tree
.
├── .eslintrc.json
├── .github
│   └── workflows
│       ├── codeql-analysis.yml
│       └── lint.yml
├── .gitignore
├── .prettierignore
├── .vscode
│   └── settings.json
├── LICENSE
├── README.md
├── SECURITY.md
├── bun.lockb
├── dangerfile.ts
├── docs
│   └── maintenance
│       ├── cleanup_plan.md
│       └── repository_structure.md
├── next-env.d.ts
├── next.config.mjs
├── package.json
├── postcss.config.js
├── prettier.config.js
├── public
│   └── favicon.ico
├── renovate.json
├── src
│   ├── components
│   │   ├── contact-form.tsx
│   │   ├── hover-card.tsx
│   │   ├── stats.tsx
│   │   └── time.tsx
│   ├── fonts
│   │   ├── gambarino-regular.ttf
│   │   └── roobert-variable.woff2
│   ├── globals.css
│   ├── hooks
│   │   ├── layout.ts
│   │   └── use-first-ever-load.ts
│   ├── images
│   │   ├── banner.jpg
│   │   ├── matrix.gif
│   │   └── me.jpg
│   ├── pages
│   │   ├── 404.tsx
│   │   ├── _app.tsx
│   │   ├── _document.tsx
│   │   ├── _error.tsx
│   │   ├── api
│   │   │   ├── contact.ts
│   │   │   └── oauth
│   │   │       └── [platform]
│   │   │           ├── callback.ts
│   │   │           └── redirect.ts
│   │   ├── experiments
│   │   │   ├── index.tsx
│   │   │   ├── morphing-shapes.tsx
│   │   │   └── rekordbox-history-parser.tsx
│   │   ├── index.tsx
│   │   ├── monzo
│   │   │   └── dashboard
│   │   │       └── index.tsx
│   │   └── stats.tsx
│   ├── server
│   │   ├── api.ts
│   │   ├── apple-maps.ts
│   │   ├── blog.ts
│   │   ├── env.ts
│   │   ├── lanyard.ts
│   │   ├── monzo.ts
│   │   └── sessions.ts
│   └── utils
│       ├── constants.ts
│       ├── discord.ts
│       ├── lists.ts
│       ├── timers.ts
│       └── types.ts
├── tailwind.config.js
└── tsconfig.json

21 directories, 59 files

## Language Counts
github.com/AlDanial/cloc v 2.06  T=0.07 s (655.7 files/s, 28677.7 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
TypeScript                      33            219              8           1392
Markdown                         4             43              0            149
JavaScript                       4             10              4            126
JSON                             5              0              0            108
YAML                             2             15              0             62
CSS                              1              1              0              6
-------------------------------------------------------------------------------
SUM:                            49            288             12           1843
-------------------------------------------------------------------------------
