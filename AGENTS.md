# Working on Horizon

This guide applies to all Horizon stores. Before design, styling or copy changes, read the store’s root `DESIGN.md` if present. Check the active template and the `current` settings in `config/settings_data.json`. The merchant may have changed the original preset.

- Check `theme_version` in `config/settings_schema.json` and follow a neighbouring implementation on this branch. Horizon versions differ in colour handling, events and drawers.
- Keep brand decisions, product handles, menus, app IDs and campaign copy out of shared code. Use merchant settings, resource pickers and dynamic sources. Never copy another store’s configuration into this one.
- Render meaningful HTML and commerce data in Liquid. Enhance it with native browser features and small JavaScript modules. Reuse the theme’s components before adding new ones.

## Find the owner of a change

| Need | Start here |
| --- | --- |
| Page shell, global assets, header and footer | `layout/theme.liquid` and the section groups in `sections/`. Preserve `content_for_header`, `content_for_layout` and the skip link to `#MainContent`. |
| Composition of one page type | The assigned JSON file in `templates/`. Check alternate templates and market overrides before editing a shared section. |
| A region the merchant can add or move | A section in `sections/`. Prefer the existing `sections/section.liquid` with child blocks when it supports the layout. |
| A configurable child or group | A theme block in `blocks/`. Use `blocks/group.liquid` for nesting and keep private `_` blocks within the parents that allow them. |
| Repeated markup or logic without its own editor settings | A snippet in `snippets/`. Use `render` with named arguments. Document required and optional parameters in LiquidDoc using `{% doc %}`. |
| A store-wide setting | `config/settings_schema.json`. Keep narrower controls in the owning section or block’s `{% schema %}`. |
| Styles, scripts and icons | Keep `assets/` flat. Use `asset_url` for hosted files and `inline_asset_content` for small inline SVGs. |

## Preserve editor behaviour

- Treat `config/settings_data.json`, JSON templates and section groups as merchant data. Make targeted edits. Preserve generated headers, dynamic bindings, disabled content, custom CSS, app blocks and embeds. Keep `*.context.*.json` overrides separate from their parents.
- Keep section and block IDs stable. Match `order` to sections and `block_order` to movable children. Render `{% content_for 'blocks' %}` once. If a snippet owns the wrapper, capture the output and pass it as `children`. For blocks with `"tag": null`, put `block.shopify_attributes` on the root element so editor selection works.
- For a fixed child, match the `content_for 'block'` type and ID to its preset and saved configuration. Keep `"static": true` children out of `block_order`. Preserve the parent’s allowed child types, including `@theme` and `@app` where supported.
- Follow `sections/product-list.liquid` through `blocks/_product-card.liquid` for repeated products. Pass `closest.product` through nested blocks so each card uses its own product. Preserve the `<!--@list/split-->` marker used to separate cards and handle blank resources in editor previews.
- Edit schemas in their owning files. This theme has no separate schema build step. Keep setting IDs, types and option values compatible with saved data. Check defaults, ranges, `visible_if` conditions and presets together. Provide a preset when the merchant should be able to add the component.

## Liquid and localisation

- Use `{% liquid %}` for multi-line logic. Escape plain text and attribute values, preserve intentional rich text and use `json` for values passed to scripts. Use Shopify routes, resource URLs and forms so localised paths keep working.
- Reuse `snippets/price.liquid` for product pricing. Keep variant selection, availability, sale and unit prices, currency formatting and the submitted variant ID consistent. Preserve the existing product form and its error and announcement regions.
- Reuse translation keys. Put storefront interface text, including accessible names and errors, in `locales/en.default.json` and use the `t` filter. Use interpolation and plural forms for complete phrases. Use `t:` keys from `locales/en.default.schema.json` for editor labels, names and options. Preserve comments, placeholders and existing translations.
- Use responsive image helpers with dimensions, suitable widths and `sizes`. Load the likely first visible hero or product image promptly. Lazy-load off-screen media.

## Styling and interaction

- Follow the section grid in `assets/base.css`, including full-width backgrounds and inset content. Reuse `spacing-style` and `gap-style` with their matching snippets. Use logical properties, existing breakpoints and tokens from `snippets/theme-styles-variables.liquid`.
- Follow the colour snippet loaded by the layout. On palette-based themes, pair `contrast-override` with the matching `color-custom-<id>` scope for custom surfaces. On scheme-based themes, preserve the selected `color_scheme` and its wrapper class. Check explicit text colours and image overlays in a preview.
- Scope component CSS to its class in `{% stylesheet %}`. Supply instance values through scoped custom properties in the markup or a Liquid `{% style %}` block. Keep shared styles available wherever a component can render, including dynamically inserted content.
- Use ES modules and JSDoc. Check the import map in `snippets/scripts.liquid` for each `@theme/` alias. Extend `Component` from `@theme/component` for declarative `ref` and `on:*` bindings. Keep markup, required refs and handler names in sync.
- Guard custom element registration. Call the parent lifecycle methods and release listeners, timers and observers on disconnect. Sections can reload without a page refresh. Reuse `@theme/events` and `@theme/section-renderer`, preserving Shopify standard events where present.

## Accessibility checks

Aim for [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/). Check the affected states in a rendered preview.

- Preserve document language, direction, viewport zoom, descriptive titles, landmarks and logical headings. Label breadcrumb navigation and identify the current page. Use table headers for tabular data. Give informative images contextual alt text and decorative images empty alt text. Hide decorative SVGs from assistive technology.
- Use links for navigation and buttons for actions. Give icon controls accessible names. Keep card links separate from quick add and swatches. Check keyboard order, visible focus and access past sticky elements. Make tooltips and flip card content available by keyboard and touch, with a way to dismiss them.
- Label inputs and group related choices. Associate instructions and errors with the field. Expose selected and unavailable variants, regular and sale prices, filter results and cart changes in text. Announce updates without stealing focus.
- Test disclosure, accordion and menu state with a keyboard. For custom tabs, comboboxes, switches and sliders, check the announced name, state or value and expected key controls.
- Check dialog naming, initial focus, modal focus containment, Escape and focus return. Exercise narrow and wide layouts for cart and chat drawers. Announce new chat messages without moving focus away from the input.
- Check contrast against the actual background. Aim for at least 4.5:1 for normal text and 3:1 for large text and essential control indicators. Use the theme’s touch target sizing. Check targets below 24 × 24 CSS pixels against the [spacing and other exceptions](https://www.w3.org/TR/WCAG22/#target-size-minimum).
- Check reflow, zoom and both orientations. Respect reduced motion, avoid flashes and let shoppers pause moving content. Provide labelled gallery and carousel controls alongside swipe gestures.

## Verify before handing over

1. Check changed templates, schemas, settings references, translations and callers first. Run [Shopify Theme Check](https://shopify.dev/docs/api/shopify-cli/theme/theme-check) with `shopify theme check` from the theme root. Compare warnings with the baseline and fix new issues.
2. For storefront changes, use an authorised development preview. Check mobile and desktop, keyboard and screen reader behaviour, and the browser console. In the theme editor, test adding, selecting, moving and reloading affected blocks or sections.
3. For shopping changes, follow the affected path from collection or search to product and cart. Try available, sold-out and unavailable variants, sale pricing, quantity updates, removal and the empty cart. Check affected markets and locales.
4. For guidance changes, check file sizes, references and store boundaries. When packaging locally with `shopify theme package`, verify the intended root Markdown files are in the ZIP.
5. Review the diff for unrelated merchant data. Report checks run, pre-existing findings and anything unverified. Keep publishing and live theme changes separate from local verification.

Update this file when shared conventions change. Keep store-specific design decisions in `DESIGN.md`. Review any changes made in Shopify before syncing either file. Both [theme context files](https://shopify.dev/docs/storefronts/themes/agentic-workflows) belong at the root with their exact uppercase names and a maximum of 50 KB each.
