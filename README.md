# AI 老湯｜AI Persona Knowledge Interface

**當創辦人可以被複製：AI Persona 如何重構知識系統？**

![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![RAG](https://img.shields.io/badge/AI-RAG-475569)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?logo=vercel)

| 項目 | 說明 |
| --- | --- |
| 專案組織 | 臺灣吧 Taiwan Bar |
| 專案類型 | 工作專案案例 · AI 產品原型 |
| 我的角色 | PM + AI Prototype Builder |
| 本 Repository | AI 老湯前端應用程式 |
| 專案成果 | 可互動的 AI Persona 網站原型 |

[網站展示（原部署網址）](https://vite-react-qa-ui.vercel.app/)

---

## 01｜Context — 專案背景

AI 老湯是臺灣吧行銷團隊探索知識數位化與 AI 應用的產品實驗。專案以共同創辦人蕭宇辰累積的內容、觀點與語言風格為基礎，透過 AI Persona 建立可搜尋、可對話的知識接口。

在行銷實習期間，我負責推動專案規劃與原型實作，探索將創辦人的知識轉化為組織可利用的資產，為未來的組織數位大腦（Digital Brain）奠定基礎。

AI 老湯提供的是生成式 AI 的參考回答，不代表創辦人本人即時發言或正式決策。

## 02｜Problem — 問題定義

| 核心問題 | 專案切入方向 |
| --- | --- |
| 知識難以共享 | 將散落於 Podcast、影片與訪談的內容整理為可檢索的知識資料 |
| 內容創作依賴個人經驗 | 探索社群長文與短影音腳本生成的輔助流程 |
| 缺乏知識型 AI 實驗 | 從技術可行性評估出發，建立可操作、可測試的產品原型 |

## 03｜Solution — 解決方案與技術架構

專案採用檢索增強生成（Retrieval-Augmented Generation, RAG）架構，結合語意搜尋、LLM 與 Persona Prompt，讓使用者以自然語言探索知識內容。

```mermaid
flowchart TD
    A["知識來源：Podcast、訪談等"] --> B["逐字稿整理、文本清洗與切段"]
    B --> C["OpenAI Embeddings"]
    C --> D["ChromaDB 向量資料庫"]
    D -.-> G["Google Cloud Storage 備份"]
    E["React + Vite 對話介面"] --> F["FastAPI 後端"]
    F --> H["語意搜尋"]
    D --> H
    H --> I["LLM + Persona Prompt"]
    I --> J["生成回答"]
    J --> E
```

### Tech Stack

| 技術層級 | 使用技術 | 用途 |
| --- | --- | --- |
| 前端 | React、Vite、JavaScript、CSS | 響應式對話介面 |
| 前端整合 | Fetch API、React Markdown | API 請求與回答呈現 |
| 資料處理 | Podcast 逐字稿、文本清洗與切段、OpenAI Embeddings | 建立可檢索知識資料 |
| 知識儲存 | ChromaDB、Google Cloud Storage | 向量資料庫與備份 |
| AI 後端 | FastAPI、語意搜尋、LLM、Persona Prompt | 知識檢索與回答生成 |
| 部署 | Docker、Google Cloud Run、Vercel | 後端容器化與前端雲端部署 |

> 本 Repository 為前端程式碼。資料處理、向量資料庫與 RAG 後端屬整體專案架構，並非全部包含在此 Repository 中。

## 04｜Product — 產品功能

### 已實作的前端原型

- **AI 對話介面：** 輸入問題、串接後端 API、顯示 AI 回答。
- **互動狀態管理：** 處理載入狀態、錯誤提示與空白輸入。
- **產品資訊：** 提供 AI 老湯的背景介紹及相關資訊。
- **響應式設計：** 支援不同裝置的網頁互動體驗。

### 專案探索的三項 AI 應用

| 應用方向 | 使用情境 |
| --- | --- |
| 短影音腳本生成 | 協助內容企劃與腳本構思 |
| 社群長文生成 | 提供內容創作的初步素材 |
| 內部知識搜尋助手 | 透過對話檢索過往內容與觀點 |

上述三項為整體專案的實驗型應用方向，不代表本前端具備三個獨立功能模組。

## 05｜My Contributions — 我的角色與貢獻

我在專案中同時擔任 PM 與 AI Prototype Builder，負責從需求定義、技術探索到產品展示的執行工作。

| 工作面向 | 具體貢獻 |
| --- | --- |
| 專案管理 | 專案企劃、技術方案探索、可行性評估與進度回報 |
| 資料工程 | 知識資料蒐集、Podcast 逐字稿轉換與清洗、文本切段及結構化 |
| AI 設計 | Prompt Engineering、Persona 語氣設計、回答品質調整 |
| 前端開發 | UI 設計、React / Vite 網頁建置、後端 API 串接 |
| 協作與交付 | 協助後端 AI Pipeline 開發、原型測試、Demo 與 Pitch 發表 |

## 06｜Outcomes — 專案成果

- 完成可運作的 AI Persona 網站原型，並部署至 Vercel。
- 建立知識資料處理、AI Pipeline 與前端串接的產品實作流程。
- 完成 UI、Prompt 與對話測試，驗證以 AI 對話探索組織知識的可行性。
- 提供過往知識檢索及內容創作輔助的新途徑。

以上為原型階段成果；目前未提供量化的效率提升數據，也未重新驗證線上服務的可用性。

## 07｜Getting Started — 本機開發

在已安裝相容版本 Node.js 的環境中：

```bash
npm ci
npm run dev
```

其他開發指令：

```bash
npm run build
npm run lint
npm run preview
```

前端的完整 AI 問答功能依賴原專案的後端服務；本 Repository 不包含後端服務與知識資料庫。

## 08｜Reflection — 專案反思

這是我第一次在職場主導 AI 產品原型的開發。透過這次專案，我理解到知識型 AI 的價值除了模型能力，也取決於知識的整理方式、檢索品質、產品設計與實際工作情境。

從商業問題定義到技術原型交付，這項經驗讓我進一步探索 AI 產品管理、知識工程及企業流程整合的可能性。

---

**AI 老湯 · Taiwan Bar**  
Professional Project / AI Product Development / Knowledge Management

本頁為個人職涯作品展示，專案成果為團隊協作產出；技術與素材的權利依原權利人及相關授權約定而定。
