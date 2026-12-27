# 06 · 净空区实时反馈

## 1. 定义净空区

净空区是用户需要保证畅通的矩形（如门口 90×90、过道、轮椅回转区），参数进配置：

```js
const ZONE = { xmin, xmax, zmin, zmax, ymin: 0, ymax: 90 };
const zoneBox = new THREE.Box3(
  new THREE.Vector3(ZONE.xmin, ZONE.ymin, ZONE.zmin),
  new THREE.Vector3(ZONE.xmax, ZONE.ymax, ZONE.zmax)
);
```

需要多个净空区时，用数组循环建区与检测，逻辑保持同一套。

## 2. 可视化三件套

- **填充盒**：薄盒（高度 0.5–1cm）半透明色，绿色 = 畅通；
- **边线**：`EdgesGeometry` + `LineSegments`，深绿描边；
- **悬浮标签**：Sprite 文字（如"90×90 净空区"），`depthTest:false` 保证被遮挡仍可读。

## 3. 每帧检测

```js
function checkZone() {
  scene.updateMatrixWorld(true);
  const hits = [];
  draggables.forEach(g => {
    let hit = false;
    if (g.userData.type !== 'rug') {           // 扁平地毯不参与，可按件配置
      hit = zoneBox.intersectsBox(new THREE.Box3().setFromObject(g));
    }
    setFurnitureHit(g, hit);
    if (hit) hits.push(g);
  });
  const bad = hits.length > 0;
  // 净空区变色 + 状态条更新
  return bad;
}
```

在动画循环中调用，拖拽过程中即时反馈；`setFromObject` 自动反映旋转后的真实包围盒。

## 4. 侵入家具高亮

```js
function setFurnitureHit(g, hit) {
  if (!!g.userData._zoneHit === hit) return;  // 状态未变不重复处理
  g.userData._zoneHit = hit;
  g.traverse(o => {
    if (!o.isMesh || !o.material || !o.material.emissive) return;
    const mats = Array.isArray(o.material) ? o.material : [o.material];
    mats.forEach(m => {
      if (hit) {
        if (m.userData._savedEmissive === undefined)
          m.userData._savedEmissive = m.emissive.getHex();
        m.emissive.setHex(0x8a241e);
        m.emissiveIntensity = 0.55;
      } else if (m.userData._savedEmissive !== undefined) {
        m.emissive.setHex(m.userData._savedEmissive);
        m.emissiveIntensity = 1;
      }
    });
  });
}
```

只在状态切换时改材质，避免每帧重设；解除时恢复原始自发光，不污染风格色。

## 5. 状态条文案

- 畅通：`xx 净空区畅通`（绿色）；
- 侵入：`⚠ 家具侵入 xx 净空区（家具A、家具B），移走即恢复`（红色加粗）；
- 净空区填充/边线/标签同步变红，标签整体偏红提示。

## 6. 边界声明（必须传达）

- 检测基于轴对齐包围盒（AABB），是保守提示：曲面、斜放件可能出现"视觉没碰到但报警"，优先保证不误放行；
- 净空区不代替门的开启扫掠、人体工程学实测与消防要求；
- 净空区的位置与尺寸若为假设，同样进入待复尺清单。
