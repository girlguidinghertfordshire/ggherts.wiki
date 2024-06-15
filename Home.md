# Girlguiding Hertfordshire website

The website is built using a Jekyll static site generator. It consists of collections and static pages.

## Collections

The collections use a simplified form of markup, called markdown, to organise the pages. There are collections on the site for:

* [Events](Events-and-training-pages)
* [Fundraising ideas (HGC)](Fundraising-ideas)
* [County team](County-team)
* [Membership updates](Membership-updates)
* [Nights away](Shops-and-nights-away)
* [Noticeboard](News-and-noticeboard-posts)
* [News](News-and-noticeboard-posts)
* [Shops & depots](Shops-and-nights-away)
* [Training events](Events-and-training-pages)
* [Vacancies](Vacancies)

## Front matter

Jekyll pages have a section at the top called **Front matter**. This contains information about the page in YAML format which helps the site organise its content. The front matter is separated by two sets of three dashes:

```yaml
---
title: Hello world
date: 2024-06-09T17:06:00 +01:00
---
```

Each of the collections has a specific template for this front matter section. Please see the individual pages for the templates.

### Dates

Dates within front matter should be shown in international format: `yyyy-MM-ddTHH:mm:ss +01:00`, for example, `2024-06-09T17:06:00 +01:00` - 9th June 2024 at 17:06 BST. The same date time could be written as `2024-06-09T16:06:00Z` - the `z` being for 'zulu' or Greenwich Mean Time.

### Common properties

<dl>
<dt>title</dt>
<dd>The title of the page. In all current templates this is used to populate both the HTML page title and the first H1 tag on the page</dd>
<dt>date</dt>
<dd>The date the page was created/published. If this date is in the future the page won't be compiled into the static site.</dd>
<dt>lastmod <em>(optional)</em></dt>
<dd>The date the page was last modified.</dd>
<dt>published <em>(optional)</em></dt>
<dd>Indicates if the page is to be generated on site generation. Include this with <code>false</code> when the page shouldn't be produced any more but you wish to retain it for archive purposes</dd>
<dt>layout <em>(optional)</em></dt>
<dd>Used to specify the layout for the page. Shouldn't be required for most pages as it is set in config.</dd>
<dt>author <em>(optional)</em></dt>
<dd>The author field contains child field: display_name, which is used in the News and Noticeboard templates.</dd>
<dt>permalink <em>(optional)</em></dt>
<dd>Use to specify the URL for the page. When used it will override the default URL for the page.</dd>
</dl>

## Markdown

Markdown is a simplified language for marking up documents.

\#\# Heading 2 text (heading 1 is always set automatically)  
\#\#\# Heading 3 text  
**\*\*Bold\*\*** - two asterisks either side of the text  
*\*Italic\** - single asterisk either side of the text  
\[Text to link\]\(/news/\)  
\- bulleted list  

```markdown
## Example subheading

Our [walking](/walking) page has all the **latest** information on walking activities.

- Geocaching
- Social walks
```

This will appear on the web page as:

> ## Example subheading

> Our [walking](/walking) page has all the **latest** information on walking activities.

> - Geocaching
> - Social walks

### Blank lines

- Always include blank lines around headings.
- There should be one blank line before a list is started and one afterwards.
- Paragraphs should have one clear blank line between them.
- There should be one blank line after the last line of content.
