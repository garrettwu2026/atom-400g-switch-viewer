# ATOM 400G Switch — 3D Viewer（AGY v2 精修版 · 已上線）

靜態展示站：Three.js 互動 3D 模型（AGY v2 精修版 switch.glb，150×210×50 mm，霧面黑陽極鋁）
+ 五張 AGY v2 精修版最終渲染 + 五張 v2 精修前後並排比較圖。

**狀態：已上線。** 現行上線版為 AGY v2 精修版（Round 2）
（https://atom-400g-switch-viewer.onrender.com ，repo garrettwu2026/atom-400g-switch-viewer）。
前一版為 AGY v1，三方比較 v2 以 4–1 勝 v1。

## 檔案
- `index.html` — 展示頁（Three.js 0.160 CDN、OrbitControls、RoomEnvironment；背景 #30343c、曝光 1.6，沿用 v1 的亮度修正）
- `model/switch.glb` — 由 `../switch.blend`（Round 2 精修版）用 Blender 5.3.1 匯出（11.5 MB；Metal027 2K PBR 貼圖內嵌、排除攝影棚地板/燈光/相機/氣流箭頭）
- `renders/` — AGY v2 精修版五張 1600×1200 最終渲染
- `compare/` — v2 精修前 vs 精修後五張並排比較圖
- `render.yaml` — 與 v1 相同（Render 免費靜態站，staticPublishPath 為本站根目錄）

## v2 內容（相對 v1）
- Skills 重建：FreeCAD 工程驗證 433/433（v1 為 322/322），STEP 150.00 × 210.00 × 50.00 mm
- 頂蓋斑駁修復：Metal027 / Metal050A 介電陽極模型（Base Color ~0.0085 線性、Metallic 0.0）
- 三方比較 v2 以 4–1 勝 v1（Hero、前面板、俯視、爆炸圖；v1 只贏後面），Muse 0 勝
- 爆炸視角改用 v2 模型 Frame 2 的實際拆解距離（頂蓋 +116 mm、前面板 +108 mm、散熱器 +44 mm、風扇 +54 mm），並多拆 PCB 與後方 I/O
- Round 2 精修：前面板背景交界線消除、後板拉回與側牆同深霧黑、爆炸圖新增氣流箭頭與小零件（蓋螺絲、風扇線束、PCB 走線與被動元件）、風扇轂由亮銀白壓為深槍色；頂蓋維持均勻霧黑無退步

## 已知限制（誠實清單）
1. 爆炸圖裡右邊風扇的線束被風扇殼擋住大半。
2. 爆炸圖裡 RJ45 與 48V 被升起的散熱器遮掉一些。
3. 爆炸圖裡一支藍色箭頭剛好壓到 PCB 上的白字。
4. 互動 3D 的 GLB 無法保留絲印貼圖：v2 陽極材質以 Mix 節點混合 Metal027 與貼圖，
   glTF 匯出器無法轉譯該節點鏈（第一次匯出誤把貼圖當底色、粗糙度全丟）。
   修正方式：臨時複本中把三個陽極材質改為直接接線，並把加深（×0.22）與粗糙度
   縮放（×0.8）烘進貼圖像素（Blender 5.3.1 匯出器在有貼圖連結時會省略 factor）。
   結果：3D 檢視的頂蓋是乾淨素面霧黑（已用 Cycles 預覽確認非灰色），AI TOP 與
   前後標籤字樣只出現在渲染圖。原始 `../switch.blend` 未被修改。
5. GLB 包圍盒實測 150.0 × 210.8 × 50.0 mm：深度比 CAD 的 210.00 多 0.8 mm
   （後方 QSFP 保持架略微突出於機身背面，v2 模型本身如此，非匯出誤差）。
6. 真實瀏覽器 WebGL 尚未驗證（本機只做了 http.server 200 檢查與 `node --check`；
   換版後請在雲端瀏覽器開上線頁確認互動檢視與爆炸動畫）。

## 本機預覽
`python3 -m http.server` 後開 http://localhost:8000/（Three.js 需經 HTTP 載入模組）。
