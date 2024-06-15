# Events and training pages

Events are generated from files in the `_events` folder.

Training events are generated from files in the `_trainingevents` folder.

## Image size

Images for the event (shown on the event listing page), should be 360px x 200px.

## FrontMatter

Event specific information is nested in the Front Matter under an `event:` node:

<dl>
<dt>start_date</dt>
<dd>The event start date. Use the format yyyy-MM-dd (eg. 2023-07-01 for 1 July 2023) <strong>Events are sorted in ascending order of start date</strong></dd>
<dt>end_date
<dd>The event end date (optional). Listing pages will automatically exclude events which are in the past whenever the <em>site is generated</em>, though the page remains available and may be linked to from the in-page navigation.</dd>
<dt>address</dt>
<dd>The address or location of the event (shown on the right-hand side of the page on the individual event page)/<dd>
<dt>contact_name</dt>
<dt>contact_email</dt>
<dt>contact_number</dt>
<dd>Contact information to show on event page</dd>
<dt>book_now_link</dt>
<dd>URL of EventBrite page (or similar) to book the activity. <strong>Don't</strong> put email addresses as this URL.</dd>
<dt>image</dt>
<dd>Path to the image used on the listing page for this news article. Current articles use the legacy WordPress path; add new images, PDFs, Word docs to the <code>/assets</code> folder</dd>
<dt>type</dt>
<dd>The type of event - this also dictates the colour of the marker which is shown, currently we have: 
<ul>
<li>1st response</li>
<li>Activity</li>
<li>Celebration</li>
<li>DofE</li>
<li>Finance</li>
<li>First aid</li>
<li>Gift aid</li>
<li>Residential</li>
<li>Skills development</li>
<li>Social</li>
<li>Walking</li>
</ul></dd>
<dt>age-group</dt>
<dd>The guiding sections this event is for: 
<ul>
<li>Rainbows</li>
<li>Brownies</li>
<li>Guides</li>
<li>Rangers</li>
<li>Young leaders</li>
<li>Inspire</li>
<li>Leaders</li>
<li>Adults</li>
<li>Trefoil</li></ul></dd>
<dt>Location</dt>
<dd>The County/Division to show the event under. If the event is in a Hertfordshire division then enter the location in this format <code>Hertfordshire, Central</code>. This is necessary for the listing page filters to work correctly. You can add any location in this list.
</dl>

```yaml
---
title: Great Patrol Hunt 2021/2022 Round 1
date: 2021-03-17 12:15:58.000000000 +00:00
event:
  start_date: '2021-10-16'
  end_date: '2021-10-16'
  address: Borehamwood
  contact_name: 
  contact_email: 
  contact_number: ''
  book_now_link: ''
  image: /wp-content/uploads/2018/06/GPH-2018-360x273.png
  type: Activity Day
  age-group: 
  - Guides
  location: 
  - Hertfordshire
---
Text for event page goes here.
```

## Special notes

### 1st response courses

If the event type is a 1st response course, then a paragraph is automatically appended to the page informing the user of the requirement to complete the 1st response e-learning.

![First aid text automatically displayed](images/first-aid-text.png)

As there is often more than one 1st response course advertised at a time, it will be necessary to use the `permalink:` tag in the FrontMatter to specify a unique page URL.

## Template

```yaml
---
title: 'Your event'
date: null
event:
    start_date: '2023-07-01'
    end_date: ''
    address: null
    contact_name: null
    contact_email: null
    contact_number: ''
    book_now_link: ''
    image: ''
    type:
        - 1st response
        - Activity
        - Celebration
        - DofE
        - Finance
        - First aid
        - Residential
        - Skills development
        - Social
        - Walking
    age-group:
        - Rainbows
        - Brownies
        - Guides
        - Rangers
        - Young leaders
        - Inspire
        - Leaders
        - Adults
        - Trefoil
    location:
        - Hertfordshire
        - 'Hertfordshire, Central'
        - 'Hertfordshire, East'
        - 'Hertfordshire, Harpenden & Redbourn'
        - 'Hertfordshire, North'
        - 'Hertfordshire, South East'
        - 'Hertfordshire, South West'
        - 'Hertfordshire, St Albans'
        - 'Hertfordshire, Stevenage'
        - 'Hertfordshire, West'
lastmod: '2022-01-25T20:32:22.789Z'
---
Start your content here...

```
