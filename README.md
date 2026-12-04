# Veil twin viewer

A read-only snapshot of the Veil prototype's twin viewer, published with GitHub Pages.

It shows six profiles built from ExploraTwin digital twins (not real people), the test scenarios, each twin's held-out answer, and any saved Claude results.

The page is generated, not edited by hand. To update it, run this from the prototype repo, then commit and push here:

```
python tools/export_site.py --out ../veil-twin-viewer
```
