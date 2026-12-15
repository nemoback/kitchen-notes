# KitchenNotes — project handover

Last updated: 2026-12-15. Read this together with `AGENTS.md` before working on the project. This is a maintained summary of project decisions, not a verbatim chat transcript. Check the actual code and Git history for exact implementation details.

## Project and user intent

KitchenNotes is a polished recipe discovery website with an editorial food magazine feel. The user wants easy recipe authoring in Markdown and a professional, responsive design. Markdown stores content; Astro, HTML, CSS, and small browser scripts provide the website. No backend, accounts, database, or external runtime services are currently needed.

The source repository is https://github.com/nemoback/kitchen-notes. The user authorized making it public on 2026-10-11 to use free GitHub Pages. GitHub is the source of version history. For user-requested work, commit and push directly to the existing `main` branch; routine GitHub Pages deployment is authorized. Do not require pull requests or repeated publishing approvals. This supersedes the earlier branch/PR workflow (user decision, 2026-10-15). Do not recreate local backup folders: the user explicitly requested their removal after GitHub onboarding.

## Design decisions and history

- The original brand was SupperNotes. The user renamed it KitchenNotes.
- The user disliked green palettes and requested ten design alternatives. They chose **Lavender & Charcoal** and requested removal of the other variants. Preserve this theme.
- Preserve the circular lowercase `k` logo and existing wordmark styling. A decorative dot underneath the circle was removed at the user's request.
- Use generous page gutters; the footer previously touched the screen edges and was corrected.
- Recipe photos and ingredient/tip panels have rounded corners. Preserve that visual consistency.
- The home page's “IN SEASON AND ON THE TABLE” label was removed at the user's request; do not restore it.
- “Our Kitchen” has a local image showing a family of four cooking together, plus localized introductory text, family story, and cooking values. The copy is sample editorial content; do not assume it is independently verified biography.
- Main colors live in `src/styles/global.css`: paper `#f6f2fa`, charcoal `#29242f`, lavender brand `#5c4b70`, dark footer `#2c2637`, accent `#764660`.
- Lora is the serif and Work Sans the Latin sans serif. Russian uses locally hosted Lora Cyrillic and Source Sans 3 Cyrillic (Work Sans has no Cyrillic subset). Font licenses are in `public/fonts/`. No external font requests are needed at runtime.
- The user called an earlier accepted version “0.01”. This was a conversational milestone, not the current package version or a guaranteed Git tag. Do not invent a release/tag mapping.

## Final feature decisions — preserve these

### Search

There is exactly one search field, in the header. English placeholder: “Find a recipe or ingredient”; Czech and Russian equivalents are in `src/i18n.ts`.

The user requested that desktop search sit close to the language buttons. Keep these controls together with the header's normal gap; mobile search occupies its own full-width row.

The user initially requested live results, then explicitly reversed that decision. **Search runs only on Enter/form submission.** Do not restore live filtering while typing, a suggestions dropdown, a second search field in the collection, or navigation triggered by deleting text.

The header uses a GET form to the current language's home page with `q`. Home page JavaScript filters the recipe cards and scrolls to the collection after a submitted nonempty query. Category filters combine with submitted search. Language buttons preserve the query/hash and equivalent page.

As of the October 11 review fixes, each recipe card has search aliases from all three translations (titles, ingredients, localized tags). Queries therefore continue to match when switching language. Search ignores case and Czech accents. Results display in the selected language. Search is a substring match, not a semantic search or automatic query translation.

A scroll-position workaround remains in `BaseLayout.astro` for an earlier issue where typing or repeated Backspace/Delete in an empty search field moved the page upward. Treat this area carefully; verify both editing and intentional scrolling when changing it.

### Recipes

#### Recipe completeness — required

When adding or updating recipes, do not shorten, summarize, skip, or silently remove any preparation instructions or details. Preserve the full sequence and all quantities, temperatures, timings, resting/chilling periods, techniques, cautions, tips, and explanations. Keep the complete original-language method when the user supplies it; provide complete, faithful Czech, English, and Russian versions without losing detail. Preserve available recipe and step photos with the correct steps and source credits. Do not invent missing instructions or present an abridged method as complete. If any source material is inaccessible or cannot be included, explain what is missing instead of silently omitting it. This rule applies to all future recipe imports, not only Linzer cookies.

The user removed servings controls and automatic ingredient scaling everywhere. **Do not add servings buttons or scaling back.** Ingredient quantities are static.

Recipe pages show a photo, description, preparation/cooking/total times, ingredients, numbered instructions, optional step photos, and editorial Markdown body. Content schema is `src/content.config.ts`.

There are currently five recipes in each of three languages (15 Markdown files):

- `apple-lattice-pie`
- `herb-roasted-salmon`
- `spaghetti-bolognese`
- `linzer-cookies`
- `honey-gingerbread-cookies`

The user explicitly removed these recipes from all languages: slow-roasted tomato soup, crispy mushroom toast, Sunday buttermilk pancakes, pear and almond tart, and lemony green salad (Zelený salát s citronovou zálivkou, removed 2026-12-15). Creamy tomato pasta (Těstoviny s krémovou rajčatovou omáčkou) and chickpea coconut curry (Cizrnové kari s kokosovým mlékem) were also removed in all three languages on 2026-12-15. Some unused image assets may remain; do not recreate the recipes simply because their images exist.

The apple lattice pie was imported from https://delo-vcusa.ru/recept/yablochnyj-pirog-s-reshetkoj/. After an incomplete initial import, the user requested the original Russian language, all instructions, and step photos. Preserve the complete 12-step recipe and its 12 local step photographs in all three translations, along with source attribution where present. Do not replace it with a shortened sample recipe.

The user removed the Vegetarian category/filter and its labels everywhere in Czech, English, and Russian on 2026-12-15. Do not reintroduce this classification when importing recipes. Removed its recipe tags, search aliases, filter option, and display translations; recipe methods and ingredients are unchanged.

Available category buttons are drawn from canonical category/tag keys and hidden when no recipes match. Currently Breakfast is hidden because the breakfast recipe was removed. If a breakfast recipe is added it should appear automatically.

## Languages and routing

Czech is the default:

- Home: `/`, `/en/`, `/ru/`
- Our Kitchen: `/our-kitchen/`, `/en/our-kitchen/`, `/ru/our-kitchen/`
- Recipes: `/recipes/{translationKey}/` and the corresponding `/en/` and `/ru/` routes.

UI translations: `src/i18n.ts`. Recipe translations: `src/content/recipes/cs`, `en`, `ru`. Every translation of the same recipe needs the same `translationKey`. Keep category/tag keys in English in YAML, translating display labels centrally. Each entry has its own language, title, description, alt text, ingredient names, instructions, and Markdown note; shared photos and quantities remain consistent.

Header CS/EN/RU links open the equivalent page. The mobile menu has localized open/close labels, `aria-expanded`, `aria-controls`, and Escape closes it and returns focus to the toggle.

## Architecture and important files

- `src/layouts/BaseLayout.astro`: document head, shared header/search/language switch, navigation, footer, menu and search scroll scripts.
- `src/components/HomePage.astro`: hero, category availability, translated search aliases, recipe cards, results filtering and editorial sections.
- `src/components/RecipePage.astro`: recipe details, structured data, ingredient list and photographed instructions.
- `src/components/KitchenPage.astro`: family image and editorial page.
- `src/pages/`: Astro entry points and translated route generation. Consult the directory for exact dynamic route filenames.
- `src/content.config.ts`: recipe collection loader/schema, ingredient structures and instruction image validation.
- `src/scripts/recipe-filter.js`: case/accent normalization and combined search/category matching.
- `src/styles/global.css`: local font declarations, theme variables, shared styles and responsive header/footer.
- `public/images/`: local food and kitchen photos; `public/fonts/`: local licensed font assets.
- `README.md`: run/build instructions and recipe authoring overview.

Astro is configured for static output. New or edited Markdown is picked up by the development server, but production requires a rebuild and redeployment. There is currently no Docker setup; Docker was discussed, not implemented. Static production output can be served from `dist/` by an ordinary HTTP server; do not mistake Astro's development server for the required production architecture.

## Running and checking

The repository uses pnpm and its lockfile. Keep the existing package manager convention unless the user requests a migration. `pnpm install`, `pnpm dev` (usual URL `http://localhost:4321/`), `pnpm check`, `pnpm build`, `pnpm preview`. `pnpm test` runs existing Node search/filter tests. See `package.json` for exact commands.

In this Codex host, PATH may not include Node/pnpm. A bundled Node currently exists at `/Users/vryzkov/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/bin/node`; do not hardcode that host path into application code. Astro can be invoked with Node and `node_modules/astro/astro.js` when needed. Avoid installing another runtime unnecessarily.

Per `AGENTS.md`, do not add or run tests without a user request to test or verify. Build/type diagnostics can be used when needed to finish implementation. When a user requests verification, check search submission, editing/deleting without scrolling regressions, filters, language switching, recipe links and step images, mobile menu keyboard behavior, and mobile/tablet/desktop layouts across all languages.

## Review and fixes on 2026-10-11

The review found:

1. At tablet width the vertical hero caption overlapped the introductory paragraph. It is now a normal horizontal caption below the photo at widths up to 950px.
2. A Czech search such as `jabl` stopped matching after switching to English. Search now includes aliases from equivalent translated entries.
3. Cyrillic fell back to system fonts. Local Cyrillic Lora and Source Sans 3 subsets were added.
4. Breakfast remained as an empty category. Category availability now follows actual content.
5. Escape did not close the mobile menu and its accessible label stayed “Open”. Both were corrected in all languages.
6. README referred to a removed local backup. The stale reference was replaced with Git/GitHub version-history guidance.

The prior review passed Astro type diagnostics, all four existing search/filter tests, a 21-page static build, and local link/image target validation. The fixes also passed Astro diagnostics (zero errors/warnings/hints), the 21-page production build, and browser checks for tablet caption placement, absence of Breakfast, Escape/menu labels, preserved Czech search results in English/Russian, and Russian mobile layout. Do not treat a prior successful build as proof that future changes are correct.

## Git and recovery notes

GitHub onboarding established `main` at commit `910205e98d5c61cc4ac34d5106e53e79434ffdcf`; earlier connected-GitHub commit `2effb3d28c29604811c0c0d4b0f9e05df28b32b9` is its parent. An older local import was preserved under `local-import-snapshot`. Verify these refs before relying on them. Restore changes using Git history, not deleted backup directories.

Connected GitHub tools work in this environment, while terminal HTTPS Git may lack credentials and SSH may lack a trusted host key. Prefer the connected tools when needed; do not read credentials, weaken SSH/certificate checks, or invent authentication. If local commit SHAs differ from a connector-created commit, be explicit about remote branch tracking rather than silently claiming they are identical.

Ignore generated build output, `.astro`, `node_modules`, backups, version snapshots, preview captures, credentials, and local environment files. Keep source, content, assets, documentation, configuration and lockfiles in Git. Do not delete or overwrite unrelated user changes.

## GitHub Pages hosting (2026-10-11)

The user requested free hosting and explicitly chose a public repository. Target: https://nemoback.github.io/kitchen-notes/. GitHub Actions deployment is configured in `.github/workflows/deploy.yml` for pushes to `main` or manual runs; repository Pages source must be GitHub Actions. See the hosting task/Actions run for the actual publication status.

Astro's `SITE_URL` defaults to `https://nemoback.github.io`; `SITE_BASE_PATH` defaults to `/` for local development and is `/kitchen-notes/` in the deploy workflow. `src/paths.ts` supplies base-aware image/link helpers and base removal for language switching. Public font references are bundled and rebased by Vite. Recipe Markdown remains portable with `/images/...` paths. Production recipe JSON-LD and alternate language metadata use absolute URLs.

Future commits to `main` deploy automatically. On 2026-10-15 the user authorized direct commits and pushes for requested changes and their automatic deployment, without recurring PR or publishing approvals. Do not switch visibility back or change the hosting address without discussing it.

GitHub repository visibility was changed to public and Pages source set to GitHub Actions on 2026-10-11. PR #2 was merged for the first deployment. The first Actions build revealed an invalid pre-existing pnpm workspace template (missing packages and placeholder build approvals); `pnpm-workspace.yaml` now declares the root package and the esbuild/sharp build dependencies. Check Actions for final deployment status.

## Recipe addition — 2026-10-15

Added `spaghetti-bolognese` in Czech, English, and Russian, adapted from https://www.gastronom.ru/recipe/22114/spagetti-boloneze by Natalia Gladchenko. Ingredient quantities and the eight-step sequence follow the source; instructions are rewritten, all eight step photos and a cover photo are local WebP assets, and each translation credits the recipe author/publisher. The source gives one hour total; the 10/50 preparation/cooking split is explicitly marked as an estimate. No servings controls were added. PR #4 was merged into `main` (commit `598618b`), triggering automatic deployment.

## Direct-to-main workflow — 2026-10-15

The user explicitly asked to stop requesting PR approvals and to commit directly to the primary branch for future requested changes. The actual branch is `main`, not `master`; retain that name. Synchronize it, make the requested change, commit, and push to `origin/main`. Automatic Pages deployment is part of this authorization. Do not ask again for routine commits, pushes, merges, or publishing of requested website changes. Use a branch/PR only when the user explicitly asks. This supersedes older PR/approval guidance in previous chats and commits.

## Recipe addition — 2026-12-14

Added `linzer-cookies` (Linecké cukroví) in Czech, English, and Russian from https://fresh.iprima.cz/recepty/linecke-cukrovi, credited to Tereza Boušková / Foodlover.cz via Prima Fresh. Includes the source cover photo locally, ingredient quantities, and a rewritten method; the source has no step photographs. Preserve the icing-sugar rolling surface, at-least-one-hour dough chill, 180°C/about-ten-minute baking, and several-day rest before filling with redcurrant jam. The time display uses an explicitly estimated 80-minute preparation (including 60 minutes chilling) and 10-minute bake per tray; cooling and multi-day resting are excluded and explained in each translation. The source’s ambiguous 60-minute overall label is disclosed. Vanilla sugar stays one packet, with no invented gram weight.

### Full method correction — 2026-12-14

The user supplied the complete three-step Czech Linzer-cookie method and asked that it not be omitted. Replaced the initial condensed six-step version with that exact user-provided Czech text and complete English/Russian translations. All details are retained, including discarding coarse sifted particles, hand mixing and transferring crumbs to the board, perfectly smooth non-sticky dough, cold portions, icing sugar instead of flour when rerolling, the tenderness/crust explanation, increasing sweetness on rerolling, uneven baking times, and filling after a few days. Do not silently shorten recipe methods or omit explanatory preparation details in future imports; preserve the full method with faithful translations when the user supplies it.

### Standing completeness rule — 2026-12-14

The user explicitly instructed that future recipe additions must never shorten or skip any preparation instructions and must retain all details. This is now a required rule in `AGENTS.md` and the Recipes section of this handover, applying to every future import and all three translations.

## Linked-recipe completeness audit — 2026-12-14

Compared all linked imports: apple lattice pie (Delo Vkusa), spaghetti Bolognese (Gastronom), and the already-restored Linzer cookies (Prima Fresh/user-provided Czech method). The apple and Bolognese imports had preserved their step counts and photographs but shortened the instructions and omitted some details and tips. Corrected both recipes in Czech, English, and Russian without changing ingredient quantities or the step/photo alignment.

- Apple pie: restored the optional butter-for-oil substitution, small apple pieces, mixing again after sour cream, avoiding prolonged hand handling, form-height sides, knife/pastry-wheel cutting and joining lattice to rim, full cooling option, and optional cinnamon/vanillin/toasted-nut/cherry/raspberry/currant filling variations. Retained apple-variety timings, 20 cm tin, lifting strips, reserved third, 0.5 cm thickness, 1 cm strips, 180°C, 35–40-minute bake, and 12 photos. Clarified the source's 35-minute summary versus 35–40-minute method and unspecified flour-glass volume.
- Bolognese: restored halving the onion, crushing garlic with the knife flat, large pan and saucepan, stirring/medium heat, using a fork to separate mince, finely dicing peppers and preventing burning, high-speed tomato blending, gradual whole-spaghetti immersion, draining fully, why not to rinse, the precise optional extra 1 tbsp oil, plating and immediate serving. Added the source's raw-pepper/tomato blending alternative for stronger pepper flavour and the lasagne/béchamel use. Retained all ingredient quantities, 10/5/20/10-minute stages, 8 photos, and the disclosed estimated preparation/cooking time split.
- Linzer cookies: the three original Czech steps supplied by the user and complete English/Russian translations remain intact from the previous correction; no new edits were required.

Procedural details and tips are complete in independently worded instructions for the two linked Russian sources; do not describe them as verbatim copies. The audit concerns recipe preparation, not unrelated source-page history, advertising, user comments, or nutrition widgets. Source links and author/photo credits remain present.

Audit validation: ingredient blocks unchanged across all nine imported-language entries; expected 12/8/3 step counts and all local photo references present; Linzer files unchanged; Astro diagnostics returned zero errors/warnings/hints, four existing tests passed, and a fresh Pages build produced 27 pages without duplicate-content cache warnings.

## Recipe addition — honey gingerbread cookies, 2026-12-14

Added `honey-gingerbread-cookies` from https://fresh.iprima.cz/recepty/mekke-vanocni-pernicky-s-medem in Czech, English, and Russian. Preserved all five procedural stages and details: melting/mixing butter and honey, foamy eggs/sugar and gradual beating; sifted flour with soda/spices/Dutch cocoa added spoonwise; smooth dough and at least 30 minutes chilling; halving, floured rolling, 3 mm thickness and parchment; 170°C, 10–12 minutes by size, optional hot egg wash using silicone/feather brush, then cooling; icing with twice-sifted sugar, gradual beating, starch/lemon, adjustment by egg size/stiffness, lemon thinning, fine piping tip. Preserve 2–4 heaped tbsp honey and approximately 150–200 g icing sugar ranges as ingredient text because the schema's numeric amount cannot represent a range. Dough sugar (140 g) remains separate. Salt is retained among icing ingredients with an explicit note that the source does not specify when to add it.

Includes all source decoration alternatives (Christmas/winter stamps, almond/walnut before baking, avoiding extra sugar or two hours piping), immediate softness, no long maturing period, last-Advent-Sunday suitability, and decorating with children. Time display totals the source's 90 minutes using an explicitly estimated 78/12 prep/bake split including 30-minute chill; extra cooling/decorating and per-tray baking are explained. Credits preserve Lucie/Nesto, the listed source Krásné Vánoce/Fragment, and photo credit Kouzelné Vánoce without silently conflating those titles.

Both finished-cookie photos are local. The recipe has no step photographs. Optional `additionalImages` frontmatter is now schema-validated and displayed after the numbered method with the existing responsive rounded photo styling; do not mislabel extra finished-dish photos as procedural step images.

## Readability and typography — 2026-12-14

The user requested larger, more readable typography throughout. Preserve the increased sizes: base body 18px, cooking instructions 20px desktop / 18px mobile, ingredients 18px, notes 18px in upright sans serif, card descriptions about 16–17px, readable controls/metadata. Body and control font sizes use rem units; headings retain Lora and body retains Work Sans/Source Sans 3. Keep the Lavender & Charcoal palette and existing logo style.

Use generous leading, paragraph spacing, approximately 65-character reading measures, visible underlined source links, wrapping metadata/controls, and a single recipe-content column at tablet widths. Markdown prose descendants use :global selectors so note paragraphs/headings are actually styled. Desktop header search remains beside the language controls; the header changes to the full-width search row at 1024px to accommodate larger text. Follow W3C resize/text-spacing/visual-presentation guidance without claiming formal WCAG conformance from this visual update alone. Recipe text and quantities are unchanged.

Numbered recipe instructions now precede the longer Markdown tips/source notes, keeping the cooking method easy to find without deleting any content. Mobile time summaries use three equal columns; long recipe titles scale to fit small screens.

Mobile follow-up: reviewed Czech, English, and Russian home, kitchen, gingerbread, and Linzer pages at 320px, 375px, and 430px browser widths. No horizontal overflow was found; recipe instructions remain 18px. Replaced the fixed 66px mobile home heading with a balanced fluid 48–66px size: the fixed size broke English words and stranded Russian punctuation at 320px. Preserve the larger body text while allowing this heading to adapt to narrow phones.
