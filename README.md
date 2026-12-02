# gamedev-skills

> 模組化的遊戲開發 AI skill 集合。一個 repo 一個 skill，依需求疊加安裝。

讓 AI 產出的遊戲**真的完整**——有紮實手感、完整音效層、不是方塊人的模型——
而不是一個能動但空洞的骨架。

---

## 為什麼需要這些 skill

「精美」「手感要好」「音效做滿」是**形容詞，而形容詞由模型自己評分**。
它放一盞燈、一次震動、一個音效，就會認定達標，然後交差。

這些 skill 做的事只有一件：把形容詞換成**可數的清單與具體數值**，
再加上一個模型無法迴避的自我驗收機制。

---

## 架構

三層疊加。基礎層所有遊戲共用，表現層依維度選，類型層依玩法選。

```
Layer 1  基礎層    gamedev-feel        手感 · 音效 · 回饋 · 兩階段流程 · 自我驗收
                        ↑
Layer 2  表現層    gamedev-2d          精靈圖 · 序列動畫
                   gamedev-3d          建模 · 渲染 · 材質 · 燈光
                        ↑
Layer 3  類型層    gamedev-shooter     槍戰
                   gamedev-farming     種田
                   gamedev-puzzle      解謎
                   gamedev-horror      恐怖
```

做「3D 殭屍射擊」＝ 裝 `gamedev-feel` + `gamedev-3d` + `gamedev-shooter`。
做「2D 種田」＝ 裝 `gamedev-feel` + `gamedev-2d` + `gamedev-farming`。

每個 skill 都能單獨運作，缺少依賴時會套用內建的最小 fallback，不會整個失效。

---

## 目前狀態

| 層級 | Skill | 狀態 |
|------|-------|------|
| 基礎 | [gamedev-feel](https://github.com/chris58530/gamedev-feel) | ✅ 可用 |
| 表現 | [gamedev-3d](https://github.com/chris58530/gamedev-3d) | ✅ 可用 |
| 表現 | gamedev-2d | 規劃中 |
| 類型 | [gamedev-shooter](https://github.com/chris58530/gamedev-shooter) | ✅ 可用 |
| 類型 | gamedev-farming | 規劃中 |
| 類型 | gamedev-puzzle | 規劃中 |
| 類型 | gamedev-horror | 規劃中 |

---

## 安裝

### Claude Code

加入 marketplace：

```bash
/plugin marketplace add chris58530/gamedev-skills
```

安裝需要的層：

```bash
/plugin install gamedev-feel@gamedev-skills
```

```bash
/plugin install gamedev-3d@gamedev-skills
```

```bash
/plugin install gamedev-shooter@gamedev-skills
```

裝好之後不需要手動呼叫——你說「幫我做一個殭屍射擊遊戲」，
AI 會依 skill 的 description 自動載入對應的層。

### Codex / Cursor / Windsurf 等

每個 skill repo 根目錄都有 `AGENTS.md` 與 `SKILL.md`。
Clone 需要的 repo，或把 `SKILL.md` 複製進專案，並在你的 `AGENTS.md` 加一行指向它。

### 其他 AI（ChatGPT、Gemini 等）

直接把需要的 `SKILL.md` 全文貼進對話，接在需求前面即可。

或使用 [`prompts/`](./prompts) 內的**單檔整合版**——把多層規範合成一份可直接貼上的提示詞。
注意那是快照，內容以各 skill 為準。

---

## 用法示範

裝好三層之後，你只需要說：

```
幫我做一個 3D 殭屍射擊遊戲，單一 HTML 檔。
大白天、有陽光，畫面不要暗。
```

AI 會自動：

1. 先問你要 Three.js 程序化建模還是 Blender 精細建模（`gamedev-3d` §0）
2. 輸出一份完整 SPEC——角色表、場景、手感數值、16 項音效表、HUD 清單（`gamedev-feel` §1）
3. 照 SPEC 實作
4. 輸出 SELF-AUDIT 逐項核對，缺項自己補完才交付

---

## 3D 外部資產驗收

若使用生成式 3D 或外部模型，而非僅在程式內組幾何，請搭配 [風格化 3D 素材驗收](guides/3d-asset-acceptance.md)。這份指南附有參考圖比較、手繪貼圖、UV、引擎匯入與手機效能的檢查清單。

---

## 設計原則

1. **鎖死可數的東西。** 「至少 16 項音效」「部件 ≥ 11 個」「四盞燈」——
   可以數的規格，模型無法用形容詞矇混。
2. **先寫規格再實作。** 直接寫程式碼的模型是想到哪做到哪；
   先被逼出一份自己的規格書，後面就有對照基準。
3. **驗收對照的是模型自己寫的 SPEC。** 這樣不論做什麼遊戲驗收都成立，
   模型也無法用「你沒要求」脫身——那份要求是它自己寫的。
4. **一個 repo 一個 skill。** 各自獨立版本、獨立更新，不想要的層就不裝。

---

## 授權

MIT
