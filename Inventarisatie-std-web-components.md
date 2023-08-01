Publieke websites waar deze web components worden gebruikt:

- https://www.stelselcatalogus.nl/
- https://stelselvanbasisregistraties.nl/
- https://opendata.stelselcatalogus.nl/

## `std-accordion-item`
## `std-accordion`
## `std-alert`
## `std-banner`
## `std-breadcrumbs`
## `std-button`
## `std-card`
## `std-carousel`
## `std-checkbox-multiselect`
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