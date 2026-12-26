# 05 · 拖拽、旋转、撤销与重置

## 1. 一键布局表

两种布局只存每件家具的摆位数据，与几何完全解耦：

```js
const LAYOUTS = {
  layoutA: {
    label: '布局A名称',
    items: { idA: { x: 0, z: 0, ry: 0 }, /* y 可省略，默认 0 */ }
  },
  layoutB: { label: '布局B名称', items: { /* ... */ } }
};

function applyLayout(id) {
  state.layoutId = id;
  Object.keys(LAYOUTS[id].items).forEach(k => {
    const it = LAYOUTS[id].items[k], g = furnitures[k];
    g.position.set(it.x, it.y || 0, it.z);
    g.rotation.y = it.ry || 0;
  });
}
```

布局坐标必须基于当前房间边界推导，换题重算，禁止沿用上一户坐标。

## 2. 射线拾取

```js
const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();
function setPointerNDC(e) {
  const r = renderer.domElement.getBoundingClientRect();
  pointer.x = ((e.clientX - r.left) / r.width) * 2 - 1;
  pointer.y = -((e.clientY - r.top) / r.height) * 2 + 1;
}
```

pointerdown（仅左键/单指）时射线与 `draggables` 递归求交，命中后向上回溯到带 `userData.draggable` 的 Group；未命中则取消选中。

## 3. 水平拖拽平面

```js
const dragPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
const planeHit = new THREE.Vector3();
const dragOffset = new THREE.Vector3();
```

- 开始拖拽：禁用 OrbitControls，把拖拽平面常数设为该 Group 的 y，射线求平面交点，记录"交点 − Group 位置"作为抓取偏移（保证抓住哪里就拖哪里，不会跳位）；
- `setPointerCapture` 捕获指针，pointermove 中重新求平面交点，减去偏移得到新位置；
- 结束拖拽：恢复 controls、释放捕获、压入历史快照。

## 4. 边界钳制

```js
const b = new THREE.Box3().setFromObject(g);
const w = b.max.x - b.min.x, d = b.max.z - b.min.z;
nx = clamp(nx, XMIN + w / 2, XMAX - w / 2);
nz = clamp(nz, ZFAR + 5, ZNEAR - d / 2);
```

用家具实际包围盒（含旋转后的尺寸）钳制，保证任何朝向下都不会穿墙。

## 5. 选中与旋转

- 选中：`BoxHelper` 描边 + 右侧检查面板（名称、左转/右转 90°、该件的参数控件）；
- 旋转：`g.rotation.y += ±Math.PI/2`，按钮与键盘 `R` 均可触发，旋转后入历史；
- 取消选中：点空白处或 `Esc`，隐藏描边与面板。

## 6. 快照撤销

```js
function snapshot() {
  return {
    params: /* 可变家具参数 */,
    layout: state.layoutId,
    items: draggables.map(g => ({
      id: g.userData.id,
      x: g.position.x, y: g.position.y, z: g.position.z,
      ry: g.rotation.y
    }))
  };
}
```

- 每次拖拽结束、旋转、布局切换、参数确认后压栈，栈深 ≤40；
- 撤销：弹出快照并逐件恢复位置/朝向，可变参数变化时先重建对应件；
- 撤销按钮根据栈是否为空切换禁用态；快捷键 `Ctrl/⌘+Z`。

## 7. 重置

- 恢复默认可变参数、默认布局、清空历史栈、取消选中；
- 重建可变件回到默认规格，同步所有按钮激活态。

## 8. 触屏与键盘注意

- 统一用 Pointer Events 同时覆盖鼠标与触摸；
- 键盘事件在焦点位于 input（如滑杆）时不响应，避免误触；
- 拖拽期间 `preventDefault` 防止页面滚动；页面本身 `overflow: hidden`。
