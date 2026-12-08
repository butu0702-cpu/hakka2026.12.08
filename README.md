# 山歌研究所 — 客語字音 × 歌曲靈感

一個以繁體中文製作的客語拼音入門與歌曲創作靈感單頁網站。使用原生 HTML、CSS、JavaScript，無需建置工具或後端。

## 功能

- 搜尋客語詞條，依自然、日常、情感分類。
- 在四縣腔與海陸腔的範例拼音間切換，並對照華語拼音、英文 IPA、日語讀法與韓語羅馬字。
- 依主題、曲風、情緒篩選歌曲靈感，或隨機抽取提示。
- 將意象詞插入歌詞草稿，複製音樂描述或歌詞，收藏草稿並下載文字檔。
- 草稿存在目前瀏覽器的 localStorage，不會傳送到伺服器。

## 本機預覽

直接以瀏覽器開啟 `index.html`，或在專案資料夾執行：

```sh
python -m http.server 8000
```

接著前往 <http://localhost:8000>。

## GitHub 與 Render 部署

1. 在 GitHub 建立空白儲存庫，將本專案推送至 `main` 分支。
2. 在 Render 選擇 **New → Blueprint**，連接該 GitHub 儲存庫並部署。`render.yaml` 會建立靜態網站服務；成功後 Render 會提供 `onrender.com` 網址。
3. 之後推送至 `main` 的變更會觸發 Render 自動部署。

也可以在 Render 選 **New → Static Site**，Publish Directory 設為 `.`，Build Command 留空。

## 拼音資料說明

網站詞條與客語拼讀是供介面展示及創作的入門示例，不是完整字典或正式發音指引。其他語言欄位列出的是詞義相近詞的讀音，並非客語音節的一對一轉寫。客語有多個腔調，字音與慣用寫法可能隨地區不同；正式查音請參考[教育部臺灣客語辭典](https://hakkadict.moe.edu.tw/)及[客家委員會臺灣客語拼音方案](https://www.hakka.gov.tw/chhakka/app/data/doc?aplistdn=&detailNo=1280098538314797056&id=65&module=activityNotification&preview=&serno=5625c94e-1934-46f7-8513-1576e5c134e2&type=s)。
