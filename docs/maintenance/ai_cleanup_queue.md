## **Name:** Matthew McGilvery
**Date:** June 18, 2026
**Topic:** Website AI Cleanup Queue

# AI Cleanup Queue

## Priority 1: Confirm Current Health

Review `package_check_log.md` and identify whether lint, typecheck, build, or test failed.

## Priority 2: Review Remote Setup

Confirm that `origin` is the intended repo and `upstream` is not accidentally pushable.

## Priority 3: Review Large Assets

Review `large_files.md`.

Primary assets to inspect based on the repo map:

- `src/images/matrix.gif`
- `src/images/banner.jpg`
- `src/images/me.jpg`
- `src/fonts/roobert-variable.woff2`
- `src/fonts/gambarino-regular.ttf`
- `public/favicon.ico`

Do not replace media files until visual quality is checked.

## Priority 4: Review Possible Secrets

Review `possible_secret_patterns.md`.

Pattern matches are not proof of exposed secrets. GitHub Actions secret references are usually normal.

## Priority 5: Source-Level Cleanup

After current behavior is confirmed, review:

- `src/pages/index.tsx`
- `src/pages/monzo/dashboard/index.tsx`
- `src/pages/api/contact.ts`
- `src/server/env.ts`
- `src/utils/constants.ts`

## Priority 6: Documentation

Update the public README only after confirming the repo’s intended identity, deployment, and current ownership.
