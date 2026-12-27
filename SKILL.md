---
name: room-planner-3d
description: Generate an interactive 3D room planner as a single offline HTML file from a room photo and measurements in centimeters. Use this skill to compare two furniture layouts, move and rotate furniture, check doorway and walkway clearance, preview three finishes, and export a PNG or a five-slide PowerPoint deck. Flag estimated dimensions for on-site verification.
---

# room-planner-3d · 3D 房间布局沙盘生成技能

## 1. 能力边界

**能做：**
- 把照片中**可见的固定结构**（墙、窗、门、暖气、插座、踢脚线、吊顶、地面材质与走向）还原为剖顶 3D 样板屋；
- 按用户给定的净尺寸（横宽 W × 进深 D × 层高 H，单位 cm）以 1 三维单位 = 1 cm 建模；
- 提供两种命名布局一键切换，家具可鼠标/触屏拖动、90° 旋转，支持撤销与重置；
- 对指定净空区（如门口、过道）做 Box3 相交检测，实时红/绿反馈并列出侵入家具；
- 三套配色风格在**同一机位、同一几何**下切换，便于同框对比；
- 导出当前机位 PNG，以及含封面、尺寸页、当前布局截图、风格对比、待复尺清单的 16:9 PPTX。

**不能做（必须在交付物与回复中显式声明）：**
- 单张照片看不到的区域（门后、镜头背后、吊顶上方、墙厚内部）不得臆造，统一进入"待复尺清单"；
- 净空区是演示矩形，不代替开门扫掠半径、轮椅回转、消防疏散与现场通行实测；
- 不出施工图、不做结构/水电/承重计算，相关结论由专业人员核验；
- 模型尺寸不可作为量测依据，照片不等于图纸。

## 2. 标准输入

| 输入 | 必需 | 说明 |
|---|---|---|
| 房间照片 | 是 | 至少一张能看清整面墙与地面的照片；多张时逐张标注机位 |
| 房间尺寸 | 是 | 横宽 W、进深 D、层高 H（cm）；用户未提供局部尺寸时按常见值假设并标注"待复尺" |
| 使用诉求 | 是 | 居住/办公人数、核心家具、必须对比的两种布局、需要监控的净空区位置与尺寸 |
| 风格偏好 | 否 | 默认提供三套：浅色原木系、深色木作系、中性黑白系，可按照片墙色定制 |

## 3. 标准工作流（严格按序执行）

1. **读照片，区分固定结构与推测**——见 `references/01-photo-analysis.md`。先输出两张清单：①照片可证实的固定结构（含颜色、位置关系）；②照片无法证实、只能假设的项。禁止把假设写成事实。
2. **确定关键尺寸与坐标系**——见 `references/02-room-modeling.md`。建立以房间中心为原点、X 为横宽、Z 为进深、Y 为高度的厘米坐标系；所有假设尺寸集中在代码开头的配置对象，禁止散落在建模逻辑里。
3. **搭建剖顶样板屋与程序化纹理**——见 `references/02-room-modeling.md`、`references/03-procedural-textures.md`。隐去屋顶与前墙（镜头侧），保留真实窗洞/门洞/窗台/暖气/插座/踢脚线；地板、木纹、织物、窗外景全部用 Canvas 2D 程序化生成，不引用外部图片。
4. **构建真实比例家具工厂**——见 `references/04-furniture-factory.md`。每件家具为独立 Group，圆角几何 + 分件 + 缝线/把手/摆件等细节，真实常见尺寸；通过 `userData.draggable` 标记并登记 id/label。
5. **定义两种布局并实现拖拽/旋转/撤销**——见 `references/05-drag-and-undo.md`。两套布局表只存每件家具的 x/z/ry；射线拾取 + 水平拖拽平面 + 边界钳制 + 指针捕获；90° 旋转、快照栈（≤40）、重置。
6. **净空区实时反馈**——见 `references/06-clearance-feedback.md`。每帧用 `Box3.intersectsBox` 检测，侵入家具发红自发光、净空区由绿变红，状态条列出家具名称；薄地毯类扁平件可配置为不参与检测。
7. **三风格同机位 + 视角切换**——见 `references/07-views-and-styles.md`。风格切换只换材质色/贴图、不重建几何、不动相机；至少提供斜俯、正俯、人眼三个机位，相机补间飞行；空房切换用于核对固定结构。
8. **PNG 与 PPTX 导出**——见 `references/08-export-png-pptx.md`。PNG 导出当前渲染帧；PPTX 用内联 JSZip 手写 5 页 OOXML，文件名带布局与风格，导出前先强制 render 并跑一次净空检查。
9. **交付前检查**——见 `references/09-delivery-checklist.md`，逐项打勾后再交付。

## 4. 技术约束（硬性）

- **单文件、全离线**：成品为一个 `.html`，所有库与资源内联，禁止任何 `http(s)://` 外链、CDN、字体请求、外部图片；断网双击可用。
- **内联库固定版本**（位于本技能 `vendor/`，按序内联到同一 `<script>` 或分两个 script 标签）：
  - `three-r128.min.js`（Three.js r128，UMD）
  - `OrbitControls.js`（r128 配套，含 MapControls）
  - `RoundedBoxGeometry.js`（圆角盒，依赖 THREE）
  - `jszip.min.js`（JSZip v3.10.1，仅 PPTX 导出需要）
- **渲染器**：`WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })`，像素比钳制 ≤2，PCFSoft 阴影，sRGB 输出，ACES 色调映射；`maxPolarAngle` 限制在约 `0.495π` 防止穿地。
- **零写死户型**：房间尺寸、门窗位置、布局坐标、风格色板全部来自代码顶部配置对象；换题时只改配置与家具工厂，不复制上一户的坐标。
- **零隐私泄漏**：成品与技能包内不得出现原照片二进制、用户绝对路径、姓名、项目库路径或对话痕迹；PPTX 作者字段用通用名。
- **兼容目标**：离线 Chrome/Edge 双击运行，1280×720 与 1920×1080 下无裁切、无白屏、按钮热区 ≥40px。

## 5. 参考文件索引

| 文件 | 内容 |
|---|---|
| `references/01-photo-analysis.md` | 照片解读方法、固定结构/推测分类表、常见房间元素核查清单 |
| `references/02-room-modeling.md` | 厘米坐标系、剖顶样板屋建模规则、墙洞/窗/门/暖气/插座构造 |
| `references/03-procedural-textures.md` | Canvas 2D 地板/木纹/织物/地毯/窗外景/屏幕纹理生成规则 |
| `references/04-furniture-factory.md` | 家具 Group 规范、常见尺寸表、圆角与细节处理、标签登记 |
| `references/05-drag-and-undo.md` | 射线拾取、水平拖拽平面、边界钳制、90°旋转、快照撤销、重置 |
| `references/06-clearance-feedback.md` | 净空区 Box3 检测、红绿状态、自发光高亮、状态条文案 |
| `references/07-views-and-styles.md` | 三风格材质注册与同机位切换、机位补间、空房模式 |
| `references/08-export-png-pptx.md` | PNG 下载、OOXML 五页结构、JSZip 打包、命名规则 |
| `references/09-delivery-checklist.md` | 离线/交互/净空/导出/隐私/分辨率全量交付检查单 |

## 6. 交付物

- 一个可离线双击运行的单文件 HTML（文件名与房间主题一致，如 `双人书房.html`）；
- 用户要求时附本技能 ZIP；
- 不发布、不付费、不调用外部服务；交付说明中区分**事实（照片可见）/假设（待复尺）/建议**，并附关键假设与风险边界。
