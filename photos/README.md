# Photos

这里放的是网页用的照片（WebP，由 `tools/make-photos.mjs` 从 `photo/` 里的原图生成）：

```text
public/photos/<set>/<name>.webp         长边 1600px（首屏相册、旅行主图、放大查看）
public/photos/<set>/thumb/<name>.webp   长边 480px （地图照片堆、缩略图、心形星图）
```

| set | 来源文件夹 | 用在哪里 |
| --- | --- | --- |
| `hero` | `photo/首页` | 首屏堆叠相册（全部照片） |
| `daily` | `photo/未冲洗的日常` | 「未冲洗的日常」6 格照片墙 |
| `mingguang` `wuhu` `huainan` `xuzhou` `yangzhou` `nanjing` `luoyang` | `photo/<城市>` | 旅行页，每次打开页面随机抽 3 张；文件名就是图片标题，便于按标题替换 |
| `heart` | `photo/` 根目录 | 相册标题旁像素爱心点开的「心形回忆星图」 |

原图不要放进这个目录（HEIC 浏览器大多不认，4–8 MB 的 JPG 也太重）。换照片的流程：

```bash
npm i --no-save sharp heic-convert exifr   # 一次性依赖
node tools/make-photos.mjs                 # 重新生成 WebP 和 src/photos.generated.js
```

然后在 `src/photoCaptions.js` 里给新照片补一句说明（没有说明也能显示，只是会退回文件名）。

路径写成 `src: '/photos/<set>/<name>.webp'` 时会按页面地址解析，所以部署在子路径（GitHub Pages）或本地打开都能找到。

注意：单文件构建（`npm run build`）不会内联 `public/` 里的文件，成品需要和 `photos/` 目录放在一起。
