# AI 老湯｜AI Persona Knowledge Interface

**當創辦人可以被複製：AI Persona 如何重構知識系統？**

![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?logo=vercel)

| 項目 | 說明 |
| --- | --- |
| 專案組織 | 臺灣吧 Taiwan Bar |
| 專案類型 | 工作專案案例 · AI 產品原型 |
| 我的角色 | Project Management & Frontend Prototype Development |
| 本 Repository | AI 老湯前端應用程式 |
| 專案成果 | 可互動的 AI Persona 網站原型（團隊共同成果） |

[網站展示（原部署網址）](https://vite-react-qa-ui.vercel.app/)

> 本作品集聚焦於我負責的專案規劃、知識資料整理、Persona 設計及前端開發。AI 後端由同事 Celine 負責開發，並透過 API 與此前端整合；後端原始碼不包含在本 Repository 中。

---

## 01｜Context — 專案背景

AI 老湯是臺灣吧行銷團隊探索知識數位化與 AI 應用的產品實驗。專案以共同創辦人蕭宇辰累積的內容、觀點與語言風格為基礎，透過 AI Persona 建立可搜尋、可對話的知識接口。

在行銷實習期間，我負責推動專案規劃及前端原型實作，與同事協作探索如何將創辦人的知識轉化為組織可利用的資產，為未來的組織數位大腦（Digital Brain）奠定基礎。

AI 老湯提供的是生成式 AI 的參考回答，不代表創辦人本人即時發言或正式決策。

## 02｜Problem — 問題定義

| 核心問題 | 專案切入方向 |
| --- | --- |
| 知識難以共享 | 將散落於 Podcast、影片與訪談的內容整理為可檢索的知識資料 |
| 內容創作依賴個人經驗 | 探索社群長文與短影音腳本生成的輔助流程 |
| 缺乏知識型 AI 實驗 | 從技術可行性評估出發，建立可操作、可測試的產品原型 |

## 03｜Solution — 前端解決方案與系統整合

整體專案透過檢索增強生成（RAG）探索知識檢索及 Persona 回答生成。我負責將 AI 服務轉化為可操作的網頁產品，設計對話介面、處理使用者互動狀態，並串接由同事開發的後端 API。

### Frontend Architecture

```mermaid
flowchart TD
    subgraph Frontend["本 Repository — 前端應用程式"]
        A["使用者輸入問題"] --> B["React 表單與狀態管理"]
        B --> C["Fetch API"]
        E["解析 API 回應"] --> F["AnswerBox 回答呈現"]
        C -.-> G["載入與錯誤狀態"]
        E -.-> G
    end
    subgraph Backend["獨立 AI 後端 — Celine 負責"]
        D["知識檢索與 AI 回答生成"]
    end
    C -->|"POST /ask"| D
    D -->|"JSON response"| E
```

### Frontend Tech Stack

| 技術 | 用途 |
| --- | --- |
| React | 元件化介面與互動狀態管理 |
| Vite | 前端開發與建置 |
| JavaScript、CSS | 互動邏輯、視覺設計與響應式版面 |
| Fetch API | 送出使用者問題並接收後端回應 |
| React Markdown | Markdown 回答呈現 |
| Vercel | 前端網頁部署 |

### Repository Structure

```text
src/
├── App.jsx          # 主要應用程式與 API 串接
├── App.css          # 應用程式樣式
├── index.css        # 全域樣式
├── main.jsx         # React 入口
└── components/      # 對話介面與共用元件
    ├── Header
    ├── QuestionInput
    ├── AnswerBox
    └── Footer
public/              # 靜態資源
package.json         # 套件依賴與開發指令
vite.config.js       # Vite 設定
```

## 04｜Product — 產品功能

### 前端實作

- **AI 對話介面：** 提供問題輸入、提交與回答呈現。
- **API 串接：** 透過 HTTP POST 將問題傳送至後端，解析 JSON 回應並更新畫面。
- **互動狀態管理：** 處理空白輸入、載入狀態、API 錯誤與回答顯示。
- **產品資訊與介面設計：** 整合專案背景、相關資訊及響應式網頁版面。

### 整體專案探索的應用情境

| 應用方向 | 使用情境 |
| --- | --- |
| 短影音腳本生成 | 協助內容企劃與腳本構思 |
| 社群長文生成 | 提供內容創作的初步素材 |
| 內部知識搜尋助手 | 透過對話檢索過往內容與觀點 |

上述為團隊探索的 AI 應用情境，並非本前端中的三個獨立功能模組。

## 05｜My Contributions — 我的角色與貢獻

我負責將專案構想轉化為可展示的 AI 產品原型，工作涵蓋產品規劃、知識資料前處理、Persona 設計、前端開發與跨職能整合。

| 工作面向 | 我的具體貢獻 |
| --- | --- |
| 專案管理 | 專案企劃、技術方案探索、可行性評估與進度回報 |
| 知識資料前處理 | 資料蒐集、Podcast 逐字稿轉換與清洗、文本切段及結構化 |
| AI Persona 設計 | Prompt Engineering、語氣設計與回答品質調整 |
| 前端開發 | UI 設計、React / Vite 網頁建置、互動邏輯及狀態管理 |
| 系統整合 | 串接同事開發的後端 API、進行前後端整合與對話測試 |
| 產品交付 | 前端部署、原型展示與 Pitch 發表 |

### Team Collaboration

- **我的負責範圍：** 專案規劃、資料前處理、Persona 設計、前端應用程式開發、API 串接與原型展示。
- **Celine：** AI 後端開發。

後端的程式實作、向量資料庫與伺服器端 RAG Pipeline 不列為我的獨立開發成果。

## 06｜Outcomes — 專案成果

- 完成具備問題輸入、API 串接、回答呈現及互動狀態管理的前端原型，並部署至 Vercel。
- 與後端開發同事協作，完成前後端整合、UI、Prompt 與對話測試。
- 團隊共同完成 AI Persona 概念原型，探索知識數位化及內容創作輔助的可行性。

以上為原型階段成果；目前未提供量化的效率提升數據，也未重新驗證線上服務的可用性。

## 07｜Local Development — 本機開發

在相容的 Node.js 環境中安裝依賴並啟動前端：

```bash
npm ci
npm run dev
```

> 本 Repository 僅提供前端程式碼。完整問答功能依賴原專案獨立部署的 AI 後端服務；若該服務停止運作，本機前端仍可啟動，但無法獨立完成 AI 問答。此處不提供後端安裝或部署指令。

## 08｜Reflection — 專案反思

這是我第一次在職場主導 AI 產品原型的規劃及前端開發。透過這次專案，我理解到知識型 AI 的價值除了模型能力，也取決於知識的整理方式、檢索品質、產品設計與實際工作情境。

從商業問題定義到跨職能協作與原型交付，這項經驗讓我進一步探索 AI 產品管理、技術整合及企業知識管理的可能性。

---

**AI 老湯 · Taiwan Bar**  
Professional Project / AI Product Development / Knowledge Management

本頁為個人職涯作品展示，專案成果為團隊協作產出；技術與素材的權利依原權利人及相關授權約定而定。
