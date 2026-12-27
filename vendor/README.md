# vendor · 内联依赖说明

本目录存放生成成品时需要**原样内联**进 HTML 的公开库，均为 MIT 许可：

| 文件 | 版本 | 用途 |
|---|---|---|
| `three-r128.min.js` | Three.js r128 | WebGL 3D 引擎（UMD） |
| `OrbitControls.js` | r128 配套 | 轨道相机控制（含 MapControls） |
| `RoundedBoxGeometry.js` | r128 示例 | 圆角盒几何体 |
| `jszip.min.js` | JSZip v3.10.1 | PPTX（zip 容器）打包 |

使用方式：按 SKILL.md 第 4 节顺序内联到成品 HTML 的 `<script>` 中，不得从 CDN 引用、不得改写版本。
各库版权归原作者所有，保留其文件头许可声明。
