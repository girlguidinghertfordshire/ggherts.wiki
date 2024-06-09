# Vacancies

These templates control the display of vacancies on the volunteer vacancies page.

## Vacancy categories

These are currently supported:

- Divisions
- County team
- Trainers

## Template

```yaml
---
title: Role title
date: 2024-05-08T21:10:00 +01:00
image: /assets/images/2024/04/dofe.webp
download: "/assets/docs/2024/duke-of-edinburgh-award-lead-volunteer-role-description.pdf"
categories: 
    - County team
---
```

<dl>
<dt>title</dt>
<dd>The job title</dd>
<dt>image</dt>
<dd>Path to the image to be shown on the right-hand side of vacancies</dd>
<dt>download</dt>
<dd>Path the to PDF of the job description</dd>
<dt>categories</dt>
<dd>This needs to match one of the defined categories on the vacancy page</dd>
</dl>