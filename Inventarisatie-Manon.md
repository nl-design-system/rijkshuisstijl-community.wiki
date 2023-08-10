## button

- https://minvws.github.io/nl-rdo-manon/documentation/components/button.html
- waardevolle documentatie over `<button>` vs `<a>` (vs `<input type="button">`)
- [CSS component](https://github.com/minvws/nl-rdo-manon/blob/3c034681381bc63e689d65ec8fd626db1bf065e3/manon/button-base.scss)
- [HTML component voor `<button>`](https://minvws.github.io/nl-rdo-manon/documentation/components/button-base.html), vergelijkbaar met Utrecht [HTML button component](https://nl-design-system.github.io/utrecht/storybook/?path=/docs/html-component-button--docs). `type` attribuut is helaas wel case sensitive, gebruikt niet zoals Utrecht `input[type="button" i]`
- [call to action button](https://minvws.github.io/nl-rdo-manon/documentation/components/button-call-to-action.html) is vergelijkbaar met Utrecht primary action button

## button container

- https://minvws.github.io/nl-rdo-manon/documentation/components/button-container.html
- vergelijkbaar met Utrecht button group

## icon button

- https://minvws.github.io/nl-rdo-manon/documentation/components/button-icon.html
- `<button class="icon icon-cat">` voor vergelijkbaar met Utrecht secondary action button
- `<button class="icon-only icon-cat>` voor vergelijkbaarm et Utrecht subtle button

## dropdown button

- https://minvws.github.io/nl-rdo-manon/documentation/components/button-dropdown.html
- implementatie is nog niet optimaal qua toegankelijkheid, gebruikt bijvoorbeeld `aria-haspopup="menu"` zonder dat er een `menu` role element uitklapt, het is op dit moment nog een list met links

## link

- https://minvws.github.io/nl-rdo-manon/documentation/components/link.html
- vergelijkbaar met Utrecht link component

## logo

- https://minvws.github.io/nl-rdo-manon/documentation/components/logo.html
- vergelijkbaar met Utrecht logo component

## Icon

- https://minvws.github.io/nl-rdo-manon/documentation/components/icons.html
- vergelijkbaar met Utrecht icon component

## Iconset

- https://minvws.github.io/nl-rdo-manon/documentation/components/iconset-add.html
- handige documentatie om een eigen iconset te maken met class names
- lijkt gemaakt te zijn om alleen te werken met Unicode characters, voor icon fonts.
- NL Design System verkiest SVG boven icon fonts, maar daar over ontbreekt nog documentatie
- misschien vergelijkbaar met de GemeentenIconen.nl / Utrecht iconset scripts om automatisch icon web components te genereren?

## Definition list

- https://minvws.github.io/nl-rdo-manon/documentation/components/description-list.html
- vergelijkbaar met Utrecht data list component

## Afbeelding

### Cover afbeelding

- https://minvws.github.io/nl-rdo-manon/documentation/components/image-cover.html
- bestaat denk ik nog niet in NL Design System, maar misschien heeft Den Haag wel iets vergelijkbaars intern. Interessant!
- gebruikt niet `<figure>` — ben benieuwd naar de gedachte daarachter

## Taalselectie

- https://minvws.github.io/nl-rdo-manon/documentation/components/language-selector.html
- vergelijkbaar met de alternate language navigation component van Den Haag

## Zijmenu

- https://minvws.github.io/nl-rdo-manon/documentation/components/side-menu.html
- gemeente Utrecht en Den Haag doen navigatie anders, gemeente Amsterdam en RIVM hebben deze component denk ik ook
- vergelijkbaar met de navigatie sidebar van nldesignsystem.nl, zeker wat betreft expand/collapse button
- navigatie is sticky, erg handig!
- `<nav>` staat binnen `<main>`, maar ik dacht dat je ARIA landmarks niet moet nesten op deze manier 🤔

## Tag

- https://minvws.github.io/nl-rdo-manon/documentation/components/tag.html
- Vergelijkbaar met Data badge component bij Utrecht
- ondersteunt een `<p>` element voor rendering, dat maakt nesting van een tag binnen een ander `<p>` onmogelijk
- geen badge list component die vergelijkbaar is met die van Utrecht, om meerdere badges op één regel te tonen met gewenste padding/line-height
- 6 x 3 varianten waarin je eigen kleuren kan kiezen op basis van een class name, 6 kleuren als optie met 3 tinten per kleur (`dark`, `medium` en `light`)

## Algemeen

- gebruikt nog geen logical CSS properties (werkt niet automatisch voor right-to-left vertaling)
- gebruikt CSS variabelen voor component design tokens
- gebruikt geen `manon` of `rdo` prefix voor CSS variabelen
