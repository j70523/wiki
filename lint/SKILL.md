---
name: lint
description: 檢查並維護 Obsidian LLM wiki 的健康度。當使用者輸入 /lint，或 Codex 需要找出壞掉的 wikilinks、孤兒頁、過時或矛盾主張、缺少 index 條目、缺少 frontmatter、引用不足、重複頁、概念連結不足，或提出後續來源搜尋與待查問題時使用。若 vault agent.md 有路徑映射，優先使用映射後路徑。
---

# Lint

用於檢查 wiki 是否仍可導航、可追溯、可累積。若 vault 的 `agent.md` 定義了路徑映射，以下所有 `wiki/`、`wiki/index.md`、`wiki/log.md` 都使用映射後的實際路徑。

## 流程

1. 找到 vault，讀取 `agent.md`、映射後的 index 檔與近期 log 檔。
2. 列出映射後 wiki 資料夾底下所有 Markdown 頁面。
3. 檢查壞連結、孤兒頁、缺少索引條目、重複頁、標題不清、必要 frontmatter 缺漏。
4. 檢查內容品質：過時主張、矛盾、無引用事實、應互連但未連的頁面、反覆出現卻沒有頁面的概念。
5. 先回報高/中/低風險發現。
6. 對小型機械修復可直接處理；對大範圍重整先取得使用者同意。
7. 修復後更新映射後 index 檔，並追加映射後 log 檔。

## 檢查項目

- `[[Page]]` 是否能對應到實際頁面或 vault 約定的 alias。
- 重要頁是否有入站連結。
- 每個主要頁是否出現在映射後 index 檔。
- 事實主張是否能追溯來源。
- 新來源是否讓舊頁過時或產生矛盾。
- 常見但沒有頁面的概念是否應新增。

## 回報格式

```markdown
# Wiki Lint Report

## 高風險

## 中風險

## 低風險

## 建議新增頁面

## 建議尋找來源
```
