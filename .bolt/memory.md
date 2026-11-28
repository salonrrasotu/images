# Project memory

## Product intent & audience

- Project contains a series of articles about website costs ("стоимость сайтов"), at least articles 7–14 listed in README.
- Content is in Russian; audience likely Russian-speaking developers or content managers working with article imagery.

## Brand personality & voice

- Assistant communicates in Russian per user preference.

## Visual design & UX direction

- Images organized in a single TypeScript file (`images.ts`).
- Images grouped by article numbers (e.g., article 7, 8, … 14), each block includes article title and image list.
- Target: 12–15 images per article.

## Decisions, constraints & rationale

- No fabricated image URLs — only real, verified links are acceptable.
- Pexels was chosen/intended as the image source but was unavailable during the attempt.
- File structure planned: per-article blocks with title + image array.

## Open questions & assumptions

- Assuming Pexels is the preferred stock photo source; may need confirmation or fallback service.
- Exact article list beyond 7–14 and their titles need verification from README.
- Desired image format/dimensions and license requirements are unspecified.