---
name: wiki
description: 維護 Obsidian vault 成為由 LLM 長期整理的 Markdown 維基，參考 Karpathy 的 LLM Wiki 模式。當 Codex 需要初始化或操作跨 vault 的知識庫、匯入原始來源、查詢 wiki、執行 lint 健康檢查、維護 index 與 log、建立 Obsidian wikilinks、整理來源摘要與概念頁時使用。若 vault agent.md 有路徑映射，優先使用映射後路徑。
---

# Wiki

把 Obsidian vault 當成持續累積的維基來維護，而不是每次查詢都重新檢索 raw 資料。先讀取 vault 內的 `agent.md`；若沒有，依本 skill 的預設規範建立或沿用使用者指定的結構。

## 預設結構

- `raw/`：不可變來源。只讀，不改寫。
- `wiki/`：LLM 維護的知識層。可建立與更新 Markdown 頁面。
- `wiki/index.md`：依內容分類的總索引。
- `wiki/log.md`：依時間追加的操作紀錄。
- `agent.md`：該 vault 的本地操作規範，可由本 skill 的 `agent.md` 範本複製後調整。

## 操作選擇

- 匯入新來源：讀取 `ingest/SKILL.md`。
- 回答 wiki 內問題：讀取 `query/SKILL.md`。
- 檢查與整理 wiki 健康度：讀取 `lint/SKILL.md`。

只讀取當前任務需要的子操作檔案。

## 觸發規則

- 使用者輸入 `/ingest <路徑>` 時，讀取 `ingest/SKILL.md` 並執行匯入流程。
- 使用者輸入 `/query <問題>` 或 `query <問題>` 時，讀取 `query/SKILL.md` 並執行查詢流程。
- 使用者雖未輸入 query 前綴，但明顯是在詢問 wiki 內既有概念、文獻、來源、索引、綜合頁的判讀或比較時，也讀取 `query/SKILL.md`。
- 使用者輸入 `/lint` 時，讀取 `lint/SKILL.md` 並執行健康檢查流程。
- 對任何 `/ingest`、`/query`、`/lint` 操作，必須先定位目標 vault，讀取該 vault 根目錄的 `agent.md`。
- 若 vault 的 `agent.md` 定義了路徑映射，該映射優先於本 skill 的預設結構。
- 若找不到 vault 的 `agent.md`，才使用本 skill 的預設結構。

## 通用規則

- 使用 Obsidian `[[wikilinks]]` 連結頁面。
- 事實性主張要能追溯到來源摘要頁或映射後的原始來源檔案路徑。
- 不覆寫使用者手寫筆記，除非使用者明確要求。
- 遇到矛盾或不確定資訊時，保留差異與來源，而不是直接抹平。
- 每次完成匯入、查詢存檔或 lint 修復後，都追加一筆到映射後的 log 檔。

