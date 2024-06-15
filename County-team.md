# County team information

The county team page is derived from a list of members maintained in the members collection in the `_members` folder.

For each individual member, they can belong to one or more group and have one or more roles within that group.

## Groups

The groups currently defined are:

- `commissioners` - for the CC and ACCs
- `divcomm` - for divisional commissioners
- `youthopp` - for youth opportunities team lead volunteers
- `outdoor` - for outdoor team lead volunteers
- `international` - for international team lead volunteers
- `leads` - for all other lead volunteers
- `vp` - for vice-presidents
- `staff` - for staff members

These groups are what the county team page looks for to display the county team. If a group is created outside of this list, it won't be automatically shown on the page.

## Roles

There is no restriction on the role titles which can be displayed.

## Template

```yaml
---
title: Member Name
date: 2024-06-09T00:00:00 +01:00
groups:
  - group: outdoor
    roles:
      - order: 1
        job_title: Job title
        person_intro: ""
        email: role@girlguidinghertfordshire.org.uk
        vacancyurl: /get-involved/vacancies/#vacancylink
  - group: leads
    roles:
      - order: 31
        job_title: Job title
        person_intro: ""
        email: role@girlguidinghertfordshire.org.uk
        vacancyurl: /get-involved/vacancies/#vacancylink
      - order: 2
        job_title: 2nd job title in group
        person_intro: ""
        email: role@girlguidinghertfordshire.org.uk
        vacancyurl: /get-involved/vacancies/#vacancylink
---
```
<dl>
<dt>order</dt>
<dd>Roles within a group are sorted by the order and displayed in ascending order.</dd>

<dt>job_title</dt>
<dd>The job title to display for the person</dd>

<dt>person_intro</dt>
<dd>The short paragraph of text display for the person/role</dd>

<dt>email</dt>
<dd>The email address for the role. Not normally shown when a vacancy url is shown.</dd>

<dt>vacancyurl</dt>
<dd>The URL to the vacancy for this role. Vacancies on the Hertfordshire site should use a relative URL.</dd>
</dl>

**Note:** The site previously had a page for each volunteer with some text about the volunteer and photos. This is still present on older profiles but isn't required for current setup.
