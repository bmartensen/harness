---
type: Store Listing
title: Microsoft Store
description: Every Partner Center field and listing text of the current submission.
---

# Microsoft Store

Everything Partner Center asks for when submitting <product>, in the order of its pages. Rules for this page: [store listings](store-listings.md). Delete this page if the project is not in the Microsoft Store.

## Product identity

Reserved name **<product name>**. The package identity is not secret and lives in `<file>`:

| Field | Value |
|---|---|
| Package/Identity/Name | `<identity name>` |
| Package/Identity/Publisher | `CN=<publisher id>` |
| Package/Properties/PublisherDisplayName | `<publisher display name>` |

Store ID **<store id>**: `https://apps.microsoft.com/detail/<store id>`.

## Pricing and availability

| Field | Value |
|---|---|
| Markets | <All markets> |
| Visibility | <Public audience, discoverable in the Store> |
| Pricing | <Free> |
| Free trial | <No free trial> |
| Release date | <As soon as it passes certification> |

## Properties

| Field | Value |
|---|---|
| Category | <category, subcategory, secondary category> |
| Personal information | <Yes/No, and why> |
| Privacy policy URL | <url> |
| Website | <url> |
| Support contact info | <email or url> |
| Product declarations | <ticked and not ticked declarations> |
| Minimum hardware | <e.g. none> |
| Recommended hardware | <e.g. none> |

## Age ratings

IARC questionnaire, app category <category>. <Answers that are not "No", with reasons.> Result: <rating>.

## Packages

<Package file and how it is built (see [development](development.md)), architecture, minimum Windows version, device families.>

## Store listing <locale, e.g. en-US>

**Product name:** <product name>

**Description:**

> <description>

**What's new in this version:** <short phrases since the previous Store version; empty for the first submission>

**Product features:**

- <feature>

**Screenshots** (`<path>/<locale>/`, in this order, with captions):

1. <caption>

**Store logos:** <files>

**Short description:** <short description>

**Additional system requirements:** <minimum and recommended hardware>

**Search terms:** <up to 7 terms>

**Copyright and trademark info:** © <year> <author>

**Additional license terms:** <license and source link>

**Developed by:** <author>

<!-- Repeat "Store listing <locale>" for every listed language. -->

## Submission options

**Publishing hold options:** <e.g. publish manually after certification, once the same version is released on GitHub>

**Notes for certification:**

> <how a tester reaches the core function>

**Restricted capabilities:** <capability and justification, if any>

## Images

<How logos and screenshots are produced, from which sources, with which data.>

| File | Use | Size |
|---|---|---|
| `<file>` | <use> | <size> |

Limits checked on <date> in Microsoft's documentation: <description, short description, features, screenshots, search terms>.
