---
'@chassis-ui/docs': patch
---

The titles and leads of the home page sections keep their sizes with `@chassis-ui/css` 0.16. They read the custom properties of the prose scale, which 0.16 writes only with `$enable-prose-scale`, and now read those of the `ui` scale, which have the same values in every version from 0.10.
