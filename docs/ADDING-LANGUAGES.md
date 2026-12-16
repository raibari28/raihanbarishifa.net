# Adding a language

The site uses a static, independently addressable page for each language:

- `/` is the default Indonesian entry point.
- `/<locale>/` is the independent page for that locale, for example `/en/` or `/ja/`.
- Each generated locale page is written to `<locale>/index.html`.

Do not edit generated locale HTML files by hand. Add languages in
`scripts/build-locales.mjs`, then regenerate the pages.

## Add a locale

1. Add one entry to the `languages` array. Supply:
   - `code`: URL directory and locale key (use a valid BCP 47-style code, usually lowercase, e.g. `sv`).
   - `hreflang`: the language tag used by search engines (e.g. `sv`, `pt-BR`, or `zh-Hans`).
   - `htmlLang`: the value for the HTML `lang` attribute.
   - `dir`: `ltr` or `rtl`.
   - `flag` and `native`: the flag and language name shown in the language menu.
2. Add a matching `content.<code>` object. Follow an existing locale object and translate every field, including navigation labels, accessibility labels, page metadata, hero copy, article cards, projects, products, contact labels, and footer.
3. Keep the lengths of `blogCards`, `projects`, and `productCards` aligned with the shared content arrays. The build script validates these requirements and stops with a useful error if the locale is incomplete.
4. Run `node scripts/build-locales.mjs` from the repository root. This regenerates the Indonesian root page and every locale directory, including the new `<code>/index.html` page.
5. Review the generated page, especially translations, right-to-left layout where applicable, canonical URL, and reciprocal `hreflang` links. Commit the source change and generated page together.

## Language-switching behavior

The language selector opens the selected locale's independent homepage by default.
When a visitor is viewing a section identified by a URL fragment (for example
`/en/#proyek`), the selector carries that fragment to the destination locale.
The current site uses the same section IDs in each generated language page. If
the destination does not contain that section ID, the visitor lands on its
localized homepage instead.

## SEO behavior

Every generated locale page receives its own canonical URL and the complete
set of alternate-language links from the locale registry. The root Indonesian
page remains the `x-default` destination. Adding a locale to the registry
therefore updates the language menu and alternate links across all generated
pages on the next build.
