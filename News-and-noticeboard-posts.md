# News and noticeboard

Posts for the news pages are in the `_posts` folder, posts for noticeboard pages are in the `_noticeboards` folder.

## Image size

Images for the news item (shown on the news/noticeboard listing page), should be 360px x 200px.

## Template

```yaml
---
title: Post title
date: 2024-06-09T15:23:00 +01:00
image: /assets/images/2024/02/1st-response.webp
categories:
  - Announcements
  - Badges
  - Policies
  - Training
  - Volunteers
  - Notice
  - Things to do
description: Some description text
author:
  display_name: author name
---
Text for news item starts here...
```

<dl>
<dt>title</dt>
<dd>The title of the post - shown on the listing page and as the title on the individual page.</dd>
<dt>date</dt>
<dd>The date of the post - please note: future dates do not get automatically compiled into the built site and won't automatically appear on the given date</dd>
<dt>image</dt>
<dd>Path to the image for the post. The image should be 360px width by 200px high.</dd>
<dt>categories</dt>
<dd>The list of categories is flexible. The page will show whatever categories appear on the currently active news articles. However, be careful with capitalisation and plurals. They will be treated as different categories</dd>
<dt>description (optional)</dt>
<dd>By default the first paragraph/30 words is used to generate the snippet of text on the listing page. Sometimes, you want more control over the text which is displayed, so you can use the description field to control that.</dd>
<dt>author > display_name</dt>
<dd>Showed alongside the published date</dd>
</dl>
