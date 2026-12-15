`uams-web/patches-pest-plugin-browser` carried the patches that UAMS-Web repositories applied to [`pestphp/pest-plugin-browser`](https://github.com/pestphp/pest-plugin-browser) through [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x.

**Every patch is retired.** `pest-plugin-browser` 5.3.0 carries all three fixes, so from v1.1.0 the package ships no patches. A consumer removes it, as the [README](https://github.com/UAMS-Web/patches-pest-plugin-browser#remove-it-from-a-consumer) describes.

## Getting started

*   [Removing the package (README)](https://github.com/UAMS-Web/patches-pest-plugin-browser#remove-it-from-a-consumer): take it out of a consumer's `composer.json`.
*   [Verifying the patch set](Verifying-the-patch-set): what there is to verify now that the set is empty.

## Guides

*   [Updating a consumer](Updating-a-consumer): move a consumer off the package.
*   [Changing a patch](Changing-a-patch): edit, add or reorder a patch and release the change.
*   [Retiring a patch](Retiring-a-patch): drop a patch once an upstream release carries its fix.

## Troubleshooting

*   [Troubleshooting](Troubleshooting): one entry per symptom, with its cause and fix.

## Reference

*   [Patches](Patches): each retired patch, the upstream change that replaced it and its tracking ticket.
*   [Versioning](Versioning): which change makes a patch, minor or major release.
*   [Upstream watches](Upstream-watches): the daily workflow that reports when an upstream fix moves.

## Project

*   [Project](Project): where the package is developed, how to report a problem, and how these pages are published.
