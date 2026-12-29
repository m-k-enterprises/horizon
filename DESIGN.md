# Bear Belts

Show how a buckle-free belt fits, then make it easy to choose a colour or pattern. Pair bold, short headings with close views of the belt in use. Keep the surrounding layout simple so shoppers can compare designs and see how the fastening works.

## Voice and photography

- Bear Belts grew out of a lack of choice for bigger men. Speak directly to people who want comfort and self-expression. Show different bodies, everyday outfits and Pride designs. Describe how the belt adjusts without making anyone’s size the problem.
- Use friendly UK English. Lead with a practical benefit, such as stretch when sitting down or a flat front under a shirt. Keep the playfulness in headlines and the detail in fit advice. Give each action a clear destination, as in “Shop All Belts” or “Shop the bundle”.
- Pair a worn view with a detail of the snap, belt loop or adjuster. Keep the fastening and pattern visible in narrow crops. Use real text for headlines so it can wrap independently of the image.
- Check the specific product, market and current offer before quoting measurements, bundle contents, prices, discounts or dispatch dates. Keep temporary terms in editable content.

## Colour and identity

Use the `current` values in [theme settings](config/settings_data.json) and the [theme palette](snippets/color-palette.liquid). The page starts with black on white. Shopify supplies the brand colours and logo at render time. Preserve the bindings below, even where a colour called “foreground” fills a surface.

| Role | Bear Belts source | How to use it |
| --- | --- | --- |
| Page and text | `--color-background` and `--color-foreground` | The base palette is white `#ffffff` and black `#000000`. Inherit the local foreground when a section changes the background. |
| Main brand surface | `shop.brand.colors.primary[0].foreground` | Header, product information, input backgrounds and footer. Also the default primary button text. |
| Text and outlines | `shop.brand.colors.primary[0].background` | Input text, outlines, secondary button text and navigation over transparent headers. |
| Accent | `shop.brand.colors.secondary[0].background` | Announcement bar, feature bands, product cards, primary actions and selected options. Use `--color-primary-button-background` and `--color-selected-variant-background` for their respective controls. |
| Sale badge | `badge_sale_background_color` and `badge_sale_text_color` | White on charcoal `#202020`, uppercase, top right with 2 px corners. Keep sold-out labels distinct. |

Check text, selection and focus against the resolved colours in a preview. On photography, check the lightest and darkest crops, including behind the transparent header. Keep the wordmark from `shop.brand.logo` and the square favicon from `shop.brand.square_logo`.

## Type and spacing

Bear Belts uses BioRhyme throughout. Follow the active font settings, with regular 400 for body and accent, bold 700 for subheadings and extra bold 800 for headings. Inherit the [Horizon type presets](snippets/theme-styles-variables.liquid) so the display sizes scale on smaller screens and any future font change carries through.

| Preset | Configured size and treatment | Role |
| --- | --- | --- |
| `h1`, `h2` | Fluid up to 72 and 48 px, uppercase | Short display lines. The home hero leads with `h2`. |
| `h3`, `h4` | 32 and 24 px, uppercase | Section and product titles, then smaller group headings. |
| `h5`, `h6` | 14 px, uppercase for `h5`, original case and loose tracking for `h6` | Compact product names, prices and supporting lines. |
| `paragraph` | 14 px with 1.4 line height | Descriptions, fit guidance and instructions. |

Choose heading levels for the page structure. The belt product title is an `h1` with the `h3` visual preset. Let the preset control capitals so product names keep their original casing in the data.

Use the [wide page grid](assets/base.css) with `--wide-page-width` at 150rem. The `--page-margin` gutter starts at 16 px and increases to 40 px at 750 px, allowing for device safe areas. Let colour bands reach the edges. Keep copy aligned to the grid. Start with 12–16 px between related lines, 24 px between purchase groups and 32–48 px above and below larger features. Use the section gap and padding settings so Horizon can scale them.

## Shopping experience

### Navigation and home

In the [desktop header](sections/header-group.json), keep the logo and uppercase menu on the left, search and market controls on the right. Logo heights are 90 px on desktop and 45 px on mobile. The header returns on scroll up and uses transparency on home and product pages. Keep the collection header opaque. Group help and social links in the [footer](sections/footer-group.json), with policies in the utilities row.

Keep the [home hero](templates/index.json) left aligned over a vertical gradient. Lead with the buckle-free benefit, support it with one short explanation and give “Shop All Belts” priority. Follow with three columns of bestsellers on desktop and a carousel on mobile.

### Product cards and motion

Use 4:5 portraits, square corners and a flat accent background. Group the title, price and swatches together. Show the sale price before the original price. The [collection grid](templates/collection.json) uses large cards and goes full width on mobile.

Keep the [subtle 1.015× zoom](snippets/card-hover-effect-styles.liquid) for fine pointers when the shopper has no reduced motion preference. Keep all choices accessible without hover and provide a way to pause moving banners.

### Product pages

In the [belt template](templates/product.belt.json), use the product’s `descriptors.promo-image` with solid panels behind the hero copy. The two-column 4:5 gallery leads with an enlarged image. Keep desktop details sticky, with price, variants, stock and purchase actions in sequence. Keep the sticky add button clear of other controls. Put measurements, care and fit advice in the accordion.

Preserve the [Dandy collaboration](templates/product.belt-x-dandy.json) content, the adaptive image ratio on [bundles](templates/product.bundle.json) and the recipient form for [gift cards](templates/product.gift-card.json).

### Controls and cart

Use square corners, a filled primary button, a 1 px secondary outline and 2 px borders on fields and equal-width variant buttons. Keep 18 px swatches within generous targets using `--minimum-touch-target` (44 px). Show the selected option by name.

Keep the cart on its own [cart page](templates/cart.json), where square thumbnails and dividers separate items. Preserve currency codes on cards, product pages and cart items.
