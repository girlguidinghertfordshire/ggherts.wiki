# Membership updates

## Template

The template for the membership update is a simple one:

```yaml
---
title: Month Year
date: 2024-06-01T00:00:00.000Z
year: 2024
---
```

<dl>
<dt>title</dt>
<dd>Always the month name in full, followed by the year in full `June 2024`</dd>
<dt>date</dt>
<dd>The date is used to sort the updates into the correct order, so it is easiest to set this for the 1st of the month it is for, however, if the date is in the future when submitted then the update won't be compiled into the site</dd>
<dt>year</dt>
<dd>The year the update is for</dd>
</dl>

## Headings

Please note: the `H1` and `H2` headings on the page are set automatically. The first heading within the content should be a level three heading:

```markdown
### Heading within update

Text for the specific update goes here...
```

Setting as a level three heading will ensure it is picked up and linked to for the menus on the page.