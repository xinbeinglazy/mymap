# mymap
An Interactive Map with Taiwan Emotional &amp; Nostalgic Vibe

# 台灣感性地圖 Taiwan Sensibility Map 🗺️✨

一個結合「台灣在地文化景點」、「感性詩意文學敘事」、「五感聲景（Soundscapes）」與「雙語介面」的互動式 Web App。

透過這張地圖，使用者可以探索台灣各地的古蹟、百年廟宇、熱鬧夜市、懷舊老街與傳統小吃，並在沉浸式的環境音效與詩意敘事中，感受獨特的「台灣人情味」與歷史記憶。

---

## 🌟 主要特色與功能 (Key Features)

### 1. 📍 嚴選台灣感性景點 (Curated Nostalgic Spots)
* **多元文化類別**：涵蓋「廟宇」、「古蹟」、「老街」、「夜市」、「傳統美食」等五大主題。
* **跨區域涵蓋**：包含北部、中部、南部、東部及離島地區（含金門、澎湖等）。
* **感性故事與五感標籤**：每個景點皆附有專屬的詩意引言（Nostalgic Quotes）、背景故事以及覺知標籤（視覺、聽覺、嗅覺、味覺體驗）。

### 2. 🎧 沉浸式 Web Audio 情境音（Sensory Soundscapes）
* **免載音檔的純 Web Audio 合成器**：使用瀏覽器原生 `AudioContext` 動態合成音效，無需外載大檔。
* **三種感性情境音**：
  * ⛩️ **廟宇梵鐘**：多諧波金屬餘音與自然衰減，重現古煞深沉梵鐘。
  * 🌧️ **舊街細雨**：撫平躁動的綿綿細雨白噪音與雨滴聲。
  * 🍃 **巷弄微風**：低頻風聲帶出老街與木窗間的陣陣微風。
* **即時控制與試聽**：支援音量動態調節、單獨試聽敲鐘與播放切換。

### 3. 🌐 中英雙語無縫切換 (Bilingual Support TW / EN)
* 全站介面（包含按鈕標籤、篩選器、感性靈感籤、景點簡介、情境音控制選單及漫遊清單）皆支援 **繁體中文與英文** 即時切換。

### 4. 🗺️ 互動式地圖與卡片檢視 (Leaflet.js Map & Cards)
* **動態定位與跳轉**：點擊區域篩選按鈕（如「離島」）可流暢平移至對應地理座標。
* **客製化地圖圖標**：採用質感懷舊色調 Pin 點，點擊可開啟自訂 Popup 彈窗。
* **雙模式呈現**：提供地圖互動模式與卡片列表模式，方便隨時切換觀看。

### 5. 🧧 感性靈感抽籤 (Sensibility Fortune Generator)
* 內建懷舊抽籤功能，為旅人提供當日的感性旅行靈感與隨機景點推薦。

### 6. 🎒 漫遊行程清單 (Itinerary Planner)
* 支援「加入漫遊清單」功能，可在地圖上記錄個人的感性足跡，並透過點對點連線繪製旅程路線。

---

## 🛠️ 使用技術 (Tech Stack)

* **前端框架 / 語言**：Pure HTML5, Vanilla JavaScript (ES6+), CSS3
* **CSS 樣式庫**：Tailwind CSS (CDN) + 自訂 CSS3 經典懷舊樣式
* **地圖套件**：Leaflet.js + OpenStreetMap 地圖圖資
* **圖示庫**：Font Awesome 6
* **音效合成**：Web Audio API (OscillatorNode, GainNode, BiquadFilterNode)
* **佈署規範**：單一 HTML 檔案架構（Single-File Web App / Vibe Coding style），無須繁複建置流程，隨點隨開。

---

## 🔌 API 與資料結構 (Data & Architecture)

本專案採用 **零外部 Backend API** 設計，完全以前端資料結構與原生 API 驅動：

### 1. 景點資料模型 (Spot Data Schema)
```javascript
{
  id: "spot-id",
  name: { tw: "景點名稱", en: "Spot Name" },
  category: "temple" | "monument" | "street" | "nightmarket" | "food",
  region: "north" | "central" | "south" | "east" | "islands",
  city: { tw: "縣市名稱", en: "City Name" },
  lat: 25.0369,
  lng: 121.4999,
  address: { tw: "詳細地址", en: "Address" },
  sensoryTags: {
    tw: ["視覺標籤", "聽覺標籤"],
    en: ["Visual Tag", "Auditory Tag"]
  },
  quote: {
    tw: "感性短句...",
    en: "Poetic quote..."
  },
  description: {
    tw: "詳細文化故事敘事...",
    en: "Detailed cultural story..."
  }
}
