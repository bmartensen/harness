---
type: Store Listing
title: Google Play
description: Every Play Console field and listing text of the current release.
---

# Google Play

Everything Play Console asks for when publishing <product>, in the order of its pages. Rules for this page: [store listings](store-listings.md). Delete this page if the project is not on Google Play.

## App

| Field | Value |
|---|---|
| App name | <product name> |
| Package name | `<application id>` |
| App or game | <App/Game> |
| Free or paid | <Free> |
| Developer account | <developer name shown on Play> |

## App content

| Declaration | Value |
|---|---|
| Privacy policy | <url> |
| App access | <All functionality is available without special access / instructions for reviewers> |
| Ads | <Contains ads: yes/no> |
| Content rating | <IARC questionnaire category, answers that are not "No", resulting ratings> |
| Target audience and content | <age groups, appeal to children> |
| Data safety | <data collected or shared, encryption in transit, deletion requests; "no data collected" with reasons> |
| Government, financial, health, news | <not applicable / declaration> |

## Store settings

| Field | Value |
|---|---|
| Category | <category> |
| Tags | <up to 5 tags> |
| Email address | <support email> |
| Website | <url> |
| Phone number | <optional> |

## Main store listing <locale, e.g. en-US>

**App name:** <product name>

**Short description:** <short description>

**Full description:**

> <description>

**Graphics:**

- App icon: `<file>` (512 × 512)
- Feature graphic: `<file>` (1024 × 500)
- Phone screenshots (`<path>/<locale>/`, in this order): <file – caption>
- Tablet screenshots: <files, or none>
- Video: <url, or none>

<!-- Repeat "Main store listing <locale>" for every translated language. -->

## Releases

| Field | Value |
|---|---|
| Track | <Internal testing / Closed / Open / Production> |
| App bundle | <file and how it is built (see [development](development.md))> |
| App signing | <Play App Signing; where the upload key is kept, never the key itself> |
| Countries/regions | <all or list> |

**Release notes** (per locale, short phrases since the previous Play version):

```text
<en-US>
<phrase>
</en-US>
```

## Images

<How icon, feature graphic and screenshots are produced, from which sources, with which data.>

Limits checked on <date> in the Play Console Help: <app name, short description, full description, release notes, screenshots, icon and feature graphic>.
