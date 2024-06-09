# Shops, depots and nights away

These are stored in a mixed folder `_shops_nights` though are now shown on different pages on the site.

## template

```yaml
---
title: location name
date: 2016-05-19 15:16:16.000000000 +01:00
shop:
  mapaddress: "Single line address format for use on the maps"
  location:  |
    Multi-line,
    Address format,
    For use on other pages,
    AL1 1AL
  division: West
  county: Hertfordshire
  contact_name: 
  contact_email: 
  contact_number: 
  latlng: "51.731079,-0.449067"
  type:
    - Campsite
    - Indoor Accommodation
    - Shop
---
```

<dl>
<dt>title</dt>
<dd>Name of the campsite, indoor accommodation or shop</dd>
<dt>date</dt>
<dd>Must be present and must be in past to allow accommodation to show, but not relevant to display</dd>
<dt>shop</dt>
<dd>Specific nodes for the display
<dl>
  <dt>mapaddress</dt>
  <dd>A single line format of the address which is used for displaying on maps</dd>
  <dt>location</dt>
  <dd>Multi-line format of the address used for display</dd>
  <dt>division</dt>
  <dd>Hertfordshire division for the site</dd>
  <dt>county (optional)</dt>
  <dd>Not required for Hertfordshire sites, used for other counties</dd>
  <dt>contact_name</dt>
  <dd>The contact name for the site</dd>
  <dt>contact_email</dt>
  <dd>Contact email address for the site</dd>
  <dt>contact_number</dt>
  <dd>The contact phone number for the site</dd>
  <dt>latlng</dt>
  <dd>The latitude and longitude of the site</dd>
  <dt>type</dt>
  <dd>The type of the site, one or more of: `Campsite`, `Indoor Accommodation` or `Shop`</dd>
</dl>
</dd>