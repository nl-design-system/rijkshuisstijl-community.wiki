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

## Algemeen

- gebruikt nog geen logical CSS properties (werkt niet automatisch voor right-to-left vertaling)
- gebruikt CSS variabelen voor component design tokens
- gebruikt geen `manon` of `rdo` prefix voor CSS variabelen
