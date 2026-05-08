---
name: ingest
description: 將不可變原始來源匯入 Obsidian LLM wiki。當使用者輸入 /ingest <路徑>，或 Codex 需要處理文章、論文、網頁剪藏、筆記、逐字稿、PDF、圖片或其他來源，並產生來源摘要、實體頁、概念頁、綜合頁、更新 index 與 log 時使用。若 vault agent.md 有路徑映射，優先使用映射後路徑。
---

# Ingest

用於把新來源編譯進 wiki，而不是只做一次性摘要。若 vault 的 `agent.md` 定義了路徑映射，以下所有 `raw/`、`wiki/`、`wiki/index.md`、`wiki/log.md` 都使用映射後的實際路徑。

## 流程

1. 找到 vault，讀取 `agent.md`、映射後的 index 檔與近期 log 檔。
2. 讀取使用者指定來源或映射後原始來源資料夾內的新來源；不要修改來源。
3. 擷取主張、證據、人物/組織/地點、概念、日期、矛盾與待查問題。
4. 在映射後的 sources 資料夾建立或更新來源摘要頁。
5. 更新受影響的 entities、concepts、synthesis 頁面，使用映射後的實際資料夾；新增 entities/concepts 時遵守「繁體中文(English)」命名規則。
6. 補上雙向有用的 `[[wikilinks]]`。
7. 更新映射後 index 檔的條目與一句話描述。
8. 在映射後 log 檔追加 `ingest` 紀錄。

## 判斷原則

- 新來源若修正舊知識，要明確標出來源與時間差異。
- 常會再次出現的名詞、人物或方法，建立獨立頁面。
- 檔名保持穩定、可讀、適合 Obsidian。
- 圖片若影響理解，優先檢查本地附件或映射後的 assets 資料夾。

## 來源摘要骨架

```markdown
---
type: source
status: processed
source_path: <映射後原始來源路徑>/example.md
---

# 來源標題

## 摘要

## 關鍵主張

## 證據

## 實體與概念

## 與既有 wiki 的連結

## 矛盾或更新

## 待查問題
```
## Entities 與 Concepts 命名規則

新增或重命名 `wiki/entities/` 與 `wiki/concepts/` 的筆記時，檔名與頁面 H1 必須採用：

```text
繁體中文(English)
```

例如：

- `洪水風險評估(Flood risk assessment).md`
- `洪水條件因子(Flood conditioning factors).md`
- `建築功能脆弱度(Building function vulnerability).md`
- `隨機森林(Random Forest).md`
- `廣州(Guangzhou).md`
- `珠江三角洲(Pearl River Delta).md`

### 命名細則

- 繁體中文名稱放在前面，讓使用者在 Obsidian 中容易理解與瀏覽。
- 英文原文放在半形括號中，保留文獻檢索、跨語言對照與術語精確性。
- 英文大小寫保留原術語慣例，例如 `Random Forest`、`TELEMAC-2D`、`CatBoost`。
- 縮寫或模型名稱若本身就是主要術語，仍要補一個可理解的繁體中文說明，例如 `隨機森林(Random Forest)`、`二維水動力模型(TELEMAC-2D)`。
- 地名使用常見繁體中文譯名；若無穩定譯名，使用音譯或保留英文並加簡短中文類別，例如 `研究區名(Original English Name)`。
- 不要建立只有英文名稱的 concept/entity 頁，除非完全無法合理翻譯；若如此，應在頁內註明原因。

### 更新連結

建立或重命名 concept/entity 頁後，必須同步更新：

1. `wiki/concepts.md` 或 `wiki/entities.md` 的索引條目。
2. vault 中所有指向舊名稱的 `[[wikilinks]]`。
3. 相關 source、synthesis、question 頁中的連結。
4. `wiki/log.md`，記錄新增或改名的頁面。

若是從既有英文頁改名，必須確認沒有殘留舊連結，例如 `[[Flood risk assessment]]`、`[[Random Forest]]` 或 `[[Guangzhou]]`。

