# Interactive Visual Learning Library

## Main files
- `animations.html`: responsive catalogue with search and academic filters.
- `animations.json`: central metadata registry for this catalogue and future GuruForge integration.
- Original animation HTML files: preserved in their existing locations.

## Registry fields
Each record includes a stable ID, title, original URL, local file path where applicable, subject, academic classes, exam tags, chapter, topic, difficulty, resource type, keywords and classification status.

## Classification note
Academic tags are first-pass suggestions inferred from existing index labels and filenames. Review before treating them as authoritative NCERT/JEE syllabus mappings. Entries are marked `suggested`; external resources are marked `needs_review`.

## GitHub Pages
The catalogue expects `animations.json` beside `animations.html`. Keep publishing the repository root through GitHub Pages.

## GuruForge integration
Import `animations.json` as the initial static registry. GuruForge can render its own native UI using these records. Keep each original `url` as the animation source. Test iframe embedding per page and provide an open-in-new-tab fallback.
