# ATOM 400G Switch — 3D Viewer (AGY 主版本)

靜態展示站：Three.js 互動 3D 模型（AGY 版 switch.glb，150×210×50 mm，霧面黑陽極鋁）
+ 五張 AGY 最終渲染 + 五張 Muse vs AGY 並排比較圖。

## 檔案
- `index.html` — 展示頁（Three.js 0.160 CDN、OrbitControls、RoomEnvironment）
- `model/switch.glb` — 由 `../switch.blend` 用 Blender 5.3.1 匯出（1K PBR 貼圖內嵌、排除攝影棚地板與氣流箭頭）
- `renders/` — AGY 五張 1600×1200 最終渲染
- `compare/` — Muse vs AGY 五張並排比較圖

## 部署
Render 免費靜態站（`render.yaml` 已附，staticPublishPath 為本站根目錄）。
本機預覽：`python3 -m http.server` 後開 http://localhost:8000/（Three.js 需經 HTTP 載入模組）。
