# 單檔提示詞（給不支援 skill 機制的 AI）

這裡的檔案是**同一套規範的單檔版本**，用途只有一個：
貼給無法安裝 skill 的 AI（ChatGPT、Gemini、任何網頁版對話介面）。

## 檔案

| 檔案 | 說明 |
|------|------|
| [`3d-game-oneshot.md`](./3d-game-oneshot.md) | **通用版**。填 §0 的七行遊戲描述，其餘不動。任何 3D 遊戲類型皆適用 |
| [`3d-shooter-oneshot-v1.md`](./3d-shooter-oneshot-v1.md) | 早期版本，槍戰寫死在 §7。保留作歷史參考，新用途請用上面那份 |

## ⚠️ 真實來源是各 skill，不是這裡

這些單檔版是**快照**，不會與 skill 同步更新。各 skill 內含後續實測回填的內容，
單檔版沒有，例如：

- 側影法的兩個致命陷阱（`LatheGeometry` 原點在剖面底部、旋轉體必須非等比壓扁）→ `gamedev-3d`
- 整個手機操作層（虛擬搖桿、觸覺回饋三層降級、安全區、效能分級）→ `gamedev-mobile`
- `setPointerCapture` 拋例外會讓按鈕變死鍵、觸控層 z-index 蓋住選單 → `gamedev-mobile`

**能安裝 skill 就別用這裡的檔案。** 安裝方式見[專案根目錄的 README](../README.md)。

## 怎麼用

1. 複製整份 `.md` 的「一次複製區」
2. 填好 §0 的遊戲描述
3. 貼進對話，送出
