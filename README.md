# yilianpack-catalog

YILIAN 香氛包材目录的单一数据源。`products.json` 保存套装与瓶盖参数，`images/` 保存对应图片，两边用同一套文件名同步维护。

This repository is the single data source for the YILIAN perfume-packaging catalog. Product parameters live in `products.json`, and the matching images live in `images/`.

## 怎么改

1. 在 GitHub 网页端直接编辑根目录的 `products.json`。
2. 换图时，用同名 `.webp` 覆盖 `images/` 里的文件，文件名保持全小写和短横线。
3. 图片字段只写文件名。页面会把 `cdnBase` 和文件名拼成完整地址。

## 字段

`products.json` 必须包含 `cdnBase`、`sets`（4 组）和 `caps`（4 组）。

套装 `sets` 字段：`sku`、`title`、`note`、`badges`、`bottleSize`、`bottleWeight`、`capSize`、`capWeight`、`neck`、`notes`、`mainImg`、`capDimImg`、`bottleDimImg`。

瓶盖 `caps` 字段：`sku`、`title`、`badges`、`sizeWeight`、`neck`、`finish`、`moqLead`、`mainImg`、`lineImg`。

这些字段与 yilianpack.com/products/ 片段 2 的自动覆盖逻辑一致。

## 图片文件名

套装：

- `set-01-main.webp`, `set-01-cap-dim.webp`, `set-01-bottle-dim.webp`
- `set-02-main.webp`, `set-02-cap-dim.webp`, `set-02-bottle-dim.webp`
- `set-03-main.webp`, `set-03-cap-dim.webp`, `set-03-bottle-dim.webp`
- `set-04-main.webp`, `set-04-cap-dim.webp`, `set-04-bottle-dim.webp`

瓶盖：

- `zc-01-main.webp`, `zc-01-line.webp`
- `zc-02-main.webp`, `zc-02-line.webp`
- `zc-03-main.webp`, `zc-03-line.webp`
- `zc-04-main.webp`, `zc-04-line.webp`

当前 `images/` 里是占位图，不是产品实拍。
