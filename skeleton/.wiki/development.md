# Development

How to set up, build, test and publish <product>. Rules for branches, releases and verification are in [repository rules](repository-rules.md).

## Setup

<Prerequisites and how missing tools are found or installed (explicitly, never silently).>

## Build and test

```sh
<build command>
<test command>
```

<What each check covers; where outputs and logs go (ignored folders only).>

## Publishing a version

The release itself follows [branches and releases](repository-rules.md#branches-and-releases). After the tag:

1. <How the release package is built from the tagged merge commit.>
2. <GitHub release, store submission ([store listings](store-listings.md)), site: what is published where, and how it is checked.>

## Signing

<How release signing works with developer-owned keys outside the checkout; that ordinary development needs no publisher credentials. Delete if the project does not sign releases.>
