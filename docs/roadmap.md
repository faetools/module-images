# Roadmap

Work not yet done in this module.

- **Offer AVIF.** `img/sources` offers each image in its own format and in WebP.
  AVIF is smaller still, once Hugo can write it.
- **Read all that callers pass.** `img/render` takes `Link`, `PlainText`,
  `IsBlock` and `Ordinal`, and `img` and `figure` take `isBlock`, but nothing
  reads them.
