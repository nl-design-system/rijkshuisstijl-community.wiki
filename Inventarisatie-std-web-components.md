Publieke websites waar deze web components worden gebruikt:

- https://www.stelselcatalogus.nl/
- https://stelselvanbasisregistraties.nl/
- https://opendata.stelselcatalogus.nl/

## `std-accordion-item`
## `std-accordion`
## `std-alert`

- web component met shadow DOM
- vergelijkbaar met Utrecht alert component
- `type` property: `"info"`, `"success"`, `"warning"`, `"error"`
- `closable` property: heeft optioneel een ingebouwde button (wel echt een `<button>`) om de alert te sluiten
- `active` property, die false is als de alert gesloten is
- `clickCloseAlert` event, misschien voor statistieken verzamelen
- heeft een _prefix_ slot, not sure waarvoor
- heeft een Rijkshuisstijl icon ingebouwd voor elke `type`
- sluit button heeft hardcoded label in het Nederlands (`"Melding sluiten"`)
- inhoud van de melding gaat via de default _slot_
- geen speciale `aria-live` support, als je `<std-alert aria-live="true">` zou doen dan wordt ook de button label voorgelezen bijvoorbeeld

## `std-banner`

- Web component met Shadow DOM
- embleem van Rijksoverheid logo, geen support voor tekst naast het logo
- `<img>` met externe SVG, geen support voor CSS variables of dark mode dus
- responsive op basis van viewport media queries
- hardcoded `alt` met `"Logo: Rijksoverheid"` in het Nederlands

## `std-breadcrumbs`
## `std-button`
## `std-card`
## `std-carousel`
## `std-checkbox-multiselect`

- Web component met shadow DOM
- Checkbox group, met fieldset en legend
- Zonder in te stellen is de legend text "Default legend", en de legend heeft geen _slot_ 🤔
- Heeft een _slot_ voor een label, maar dat is niet in de legend
- Checkbox wordt met JSON geconfigureerd via `checkboxProps`, onduidelijk wat de API is
- heeft een optie voor een accordion (expandable/collapsible region) voor de checkboxes die in deze group vallen, met een animatie
- ...er valt nog veel meer te vertellen over deze component 🕵️‍♀️

Alert
- Heeft een optie om een info alert component te tonen, een soort details/summary voor meer informatie
- icon span heeft een custom `role="button"` implementatie met tabIndex and click/enter event handlers, in plaats van een icon button component hergebruiken
- Label is hardcoded in het Nederlands: `"aria-label": this.showAlert ? "Informatie over " + this.labelContent + " sluiten" : "Meer informatie over " + this.labelContent`

## `std-checkbox`

- Web component met shadow DOM
- gebruikt intern `<input type="checkbox">`, niet een `<div>` ofzo
- gebruikt `aria-checked="true"` _in plaats van de boolean HTML attribute `checked`: misschien handiger om gewoon checked te gebruiken? lijkt gebruikt te zijn om `aria-checked="mixed"` te ondersteunen.
- heeft een _slot_ voor een gekoppeld label
- heeft `indeterminate` property, handig voor checkbox group hierarchiëen
- heeft `hideLabel` property: is dit voor gevallen dat eigenlijk een atomic checkbox component nodig was zonder label? Label is nog wel steeds verplicht, maar "visually-hidden"
- `disabled` property
- `checked` property
- `clickCheckbox` event: een soort van `change` event?

## `std-filter`
## `std-footer`
## `std-hamburger-menu`
## `std-header`
## `std-horizontal-menu`
## `std-icon`
## `std-img-card`
## `std-input-field`
## `std-kv-table`
## `std-link`
## `std-pagination`
## `std-popup`
## `std-radio-button-group`
## `std-radio-button`
## `std-sub-navigation`
## `std-table`
## `std-tag`
## `std-text-block`