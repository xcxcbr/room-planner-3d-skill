# 08 · PNG 与 PPTX 导出

## 1. 下载工具

```js
function downloadURL(url, name) {
  const a = document.createElement('a');
  a.href = url; a.download = name;
  document.body.appendChild(a); a.click(); a.remove();
}
function downloadBlob(blob, name) {
  downloadURL(URL.createObjectURL(blob), name);
}
```

## 2. PNG 导出（当前画面）

```js
function exportPNG() {
  renderer.render(scene, camera);   // 强制先渲染，保证画布最新
  const url = renderer.domElement.toDataURL('image/png');
  const name = `房间名_${LAYOUTS[state.layoutId].label}_${STYLES[state.styleId].label}.png`;
  downloadURL(url, name);
  toast('已导出当前效果图 PNG');
}
```

- 依赖渲染器 `preserveDrawingBuffer: true`，否则 toDataURL 可能得到空白；
- 导出的是当前机位、当前风格、当前布局与净空状态，所见即所得。

## 3. PPTX 总体结构（16:9，JSZip + 手写 OOXML）

五页固定结构：

| 页 | 内容 |
|---|---|
| 1 封面 | 标题、房间 W×D×H、单位声明、"尺寸为假设需复尺、净空区不代替实测"风险提示 |
| 2 尺寸页 | 固定结构与关键尺寸列表（洞口、窗、门、暖气、净空区），可含照片或留空 |
| 3 当前布局 | 实时渲染截图 + 标题（布局名/风格名/净空畅通或侵入） |
| 4 风格对比 | 离屏 Canvas 2D 画三风格色板与说明（墙/地板/软包/木作/金属/抱枕 + 一句话） |
| 5 待复尺 | 全部假设项双栏编号列出 |

## 4. OOXML 部件清单

```
[Content_Types].xml
_rels/.rels
docProps/core.xml, app.xml
ppt/presentation.xml
ppt/_rels/presentation.xml.rels
ppt/presProps.xml
ppt/theme/theme1.xml
ppt/slideMasters/slideMaster1.xml (+ rels)
ppt/slideLayouts/slideLayout1.xml (+ rels)
ppt/slides/slide1..5.xml (+ 各自 rels)
ppt/media/i1.jpeg, i2.jpeg, i3.jpeg   // 照片(可选)/当前截图/风格对比图
```

- 幻灯片尺寸：`sldSz cx=12192000 cy=6858000 type="screen16x9"`（EMU）；
- 文本框、矩形、图片分别用 `txBox/pRect/pPic` 辅助函数生成，所有文本经 XML 转义（`& < > "`）；
- 字体统一指定中文字体名，字号用百分之一磅（sz）；
- 图片关系在各 slide 的 rels 中声明，无图页只声明 layout 关系。

## 5. 离屏素材准备

```js
const shot = renderer.domElement.toDataURL('image/jpeg', 0.92).split(',')[1];
const cmp  = makeStyleCompareCanvas().toDataURL('image/jpeg', 0.9).split(',')[1];
const bad  = checkZone();
```

- 风格对比 Canvas 固定 1280×720，白色卡片 + 圆角 + 色块矩阵，长文本手动换行；
- 不带原照片的隐私场景：media 只放截图与对比图，第 2 页纯文字；
- core.xml 的 creator/title 用通用名，禁止写用户姓名或路径。

## 6. 打包与命名

```js
const blob = await zip.generateAsync({
  type: 'blob', compression: 'DEFLATE', compressionOptions: { level: 6 }
});
downloadBlob(blob, '房间名_布局方案.pptx');
```

- 导出为 async 函数，过程中 toast 提示"正在生成…/已导出（5 页）"；
- 文件名与 HTML 主题一致，不出现时间戳以外的随机串。

## 7. 导出后检查

- PPTX 必须能被 Keynote/PowerPoint/WPS 打开且五页齐全、图片不裂；
- 重新打开 zip 校验文件列表（可用 `unzip -l` 模拟）；
- 第 3 页状态与导出瞬间的净空检查结果一致。
