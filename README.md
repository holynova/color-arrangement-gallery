# 色彩整理图集

把日常物件按色相归类与排列的十幅视觉练习。

[简体中文](README.zh-CN.md)

![Collection preview](./incoming/%E5%88%BA%E7%BB%A3%E7%BA%BF%E8%BD%B4.png)

This repository contains 10 artworks. The site provides responsive image cards, collection filters, batched loading, a keyboard/touch lightbox, and on-demand downloads. Originals stay in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After updating images, edit `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated. This repository has no automatic hosting or portfolio registration.

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. Artwork is not licensed for reuse. Please get permission from the rights holder before redistribution.
