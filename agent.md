# Wiki Agent 總攬

這份檔案可放在任何 Obsidian vault 根目錄，作為 LLM 維護該 vault 的本地規範。

## 目標

從不可變來源建立一層可累積、可查詢、可維護的 Markdown wiki。LLM 負責摘要、交叉連結、更新索引、標記矛盾與整理綜合頁；使用者負責提供來源、審閱方向與提出問題。

## 目錄

```text
raw/                  原始來源，只讀
raw/assets/           圖片與附件
wiki/index.md         內容索引
wiki/log.md           操作紀錄
wiki/sources/         每個來源一篇摘要
wiki/entities/        人物、組織、地點、產品、專案
wiki/concepts/        概念、方法、理論、術語
wiki/synthesis/       跨來源分析、比較、時間線、主題整理
wiki/questions/       值得保存的查詢回答
```

## 路徑映射

若本 vault 使用不同資料夾名稱，請在這裡明確宣告。以下是預設值，可依 vault 實際結構修改：

- 通用規範中的 `raw/` 在本 vault 對應為：`raw/`
- 通用規範中的 `raw/assets/` 在本 vault 對應為：`raw/assets/`
- 通用規範中的 `wiki/` 在本 vault 對應為：`wiki/`
- 通用規範中的 `wiki/index.md` 在本 vault 對應為：`wiki/index.md`
- 通用規範中的 `wiki/log.md` 在本 vault 對應為：`wiki/log.md`
- 通用規範中的 `wiki/sources/` 在本 vault 對應為：`wiki/sources/`
- 通用規範中的 `wiki/entities/` 在本 vault 對應為：`wiki/entities/`
- 通用規範中的 `wiki/concepts/` 在本 vault 對應為：`wiki/concepts/`
- 通用規範中的 `wiki/synthesis/` 在本 vault 對應為：`wiki/synthesis/`
- 通用規範中的 `wiki/questions/` 在本 vault 對應為：`wiki/questions/`

## 維護規則

- 映射後的原始來源資料夾是事實來源，不修改。
- 映射後的 wiki 資料夾是 LLM 維護層，可以新增與更新。
- 建立新頁前先讀映射後的 index 檔，避免重複頁。
- 匯入來源時要更新相關 entity、concept 或 synthesis 頁，不只新增來源摘要。
- 使用 `[[頁名]]` 或 `[[資料夾/頁名]]` 建立 Obsidian 連結。
- 重要主張要附來源摘要頁、原始來源路徑或清楚引用。
- 映射後的 log 檔只追加，不重寫歷史。

## 頁面格式

來源摘要頁建議包含：摘要、關鍵主張、證據、提到的實體與概念、與既有頁面的連結、矛盾或更新、待查問題。

實體與概念頁建議包含：簡短定義、目前綜合、證據與引用、相關頁面、未解問題。

綜合頁建議包含：範圍、主要結論、比較表或時間線、支持證據、限制與後續來源建議。

## 紀錄格式

```markdown
## [YYYY-MM-DD] operation | 簡短標題

- Inputs: `<映射後原始來源路徑>/example.md`
- Changes: `<映射後 sources 路徑>/example.md`, `<映射後 concepts 路徑>/topic.md`
- Notes: 矛盾、缺口或後續問題。
```
