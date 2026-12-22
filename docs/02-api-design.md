# RESTful API 設計

使用者把追蹤的創作者歸入單層資料夾，從目錄選定一人，再查這個人的作品與影片署名；需要存檔或離線觀看時，再下載單支影片。

| operationId | Method / Path | 可取得的資源 | 成功 | 錯誤 | 需求 |
|---|---|---|---|---|---|
| listCreatorGroups | `GET /groups` | 資料夾、各資料夾的創作者，以及未分類名單 | 200 | — | FR-05 |
| setCreatorGroup | `PUT /creators/{creatorId}/group` | 指定一位創作者的資料夾，或移回未分類 | 200 | 404、422 | FR-04、FR-05 |
| listCreatorVideos | `GET /creators/{creatorId}/videos` | 作品清單、主發或合作身分、下載摘要、各帳號最後成功更新時間 | 200 | 404、422 | FR-01、FR-02、FR-04、FR-06、FR-07、FR-08 |
| listVideoParticipants | `GET /videos/{videoId}/participants` | 一支影片的參與帳號及主投稿身分 | 200 | 404、422 | FR-02、FR-03、FR-04 |
| createVideoDownload | `POST /videos/{videoId}/downloads` | 為一支影片建立下載工作，或取回既有的工作 | 202、200 | 404、422 | FR-04、FR-08 |
| getDownload | `GET /downloads/{downloadId}` | 一個下載工作的狀態、檔案連結或失敗原因 | 200 | 404、422 | FR-04、FR-08 |

路徑中的 ID 均為必填正整數。GET 與 POST 下載無 request body；PUT 的 JSON body 為必填。六個操作皆無 query parameter，回應為 `application/json`。

驗證順序固定：先檢查路徑 ID 與 request body，任一無效即回 422，不查詢資料；格式正確才查資源是否存在，查無則回 404。例如 `PUT /creators/0/group` 回 422 `INVALID_ID`，`PUT /creators/999/group` 帶有效 body 則回 404 `CREATOR_NOT_FOUND`。

## 用資料夾找人

把阿澄放進「音樂」時，前端向 `PUT /creators/7/group` 傳送 `{"groupName":"音樂"}`，成功時回傳相同設定。名稱區分大小寫，限 1–50 個字元，不能有首尾空白；空字串、純空白及缺少欄位都回 422。新名稱會建立資料夾，重複指定同名資料夾結果相同。改送其他名稱可移動創作者；傳送 `{"groupName":null}` 可移回未分類。移出最後一位成員後保留空資料夾。

接著查 `GET /groups` 取得整份目錄，例如 `{"groups":[{"name":"音樂","creators":[{"creatorId":7,"displayName":"阿澄"}]}],"ungrouped":[{"creatorId":9,"displayName":"小禾"}]}`。前端展開「音樂」後，使用者點選阿澄才呼叫作品查詢。

## 一次查看主帳、小號與平台限定投稿

以 `GET /creators/7/videos` 查阿澄的作品。每筆摘要中的 `role` 專指「被查的創作者」在該片的身分；`videoId` 供前端查參與名單。`publishedAt` 以含時區的 RFC 3339 時間表示。`download` 是這支影片最近一筆下載工作的摘要（`downloadId` 與 `status`），從未下載時為 `null`。影片下架或過期後，前端可依此找到存檔，不必再送 POST。

```json
{
  "videos": [
    {"videoId":104,"title":"週三練唱台","platform":"twitch","publishedAt":"2026-06-10T10:00:00Z","role":"publisher","download":{"downloadId":1,"status":"completed"}},
    {"videoId":103,"title":"排練花絮","platform":"youtube","publishedAt":"2026-06-09T10:00:00Z","role":"publisher","download":null},
    {"videoId":101,"title":"週末交換歌單","platform":"youtube","publishedAt":"2026-06-08T10:00:00Z","role":"collaborator","download":null},
    {"videoId":102,"title":"練習室日記","platform":"bilibili","publishedAt":"2026-06-07T10:00:00Z","role":"publisher","download":{"downloadId":2,"status":"failed"}}
  ],
  "accounts": [
    {"platform":"youtube","platformUid":"cheng","lastSuccessfulSyncAt":"2026-06-10T12:00:00Z"},
    {"platform":"youtube","platformUid":"cheng-alt","lastSuccessfulSyncAt":"2026-06-10T12:00:00Z"},
    {"platform":"bilibili","platformUid":"7007","lastSuccessfulSyncAt":"2026-06-10T11:50:00Z"},
    {"platform":"twitch","platformUid":"9007","lastSuccessfulSyncAt":"2026-06-10T12:00:00Z"}
  ]
}
```

同一支影片以「平台＋平台影片 ID」識別，收錄時即去重，每支影片只有一個 `videoId`；多個帳號命中仍只回一筆。作品清單一次回傳全部影片，不分頁，讓前端能以完整的 ID 集合比對「本次新增」。排序先比發布時間（新到舊），時間相同再比影片 ID（小到大）。已存在的創作者沒有作品時回 200，`videos` 為空陣列，`accounts` 仍包含已關聯帳號；從未同步成功的帳號回 `lastSuccessfulSyncAt: null`，前端顯示「尚無更新紀錄」。例如 `GET /creators/9/videos` 回傳：

```json
{"videos":[],"accounts":[{"platform":"youtube","platformUid":"hehe","lastSuccessfulSyncAt":null}]}
```

前端按創作者保存上次成功顯示的影片 ID 集合。本次成功開啟時，先比較兩份集合並標記新增項目，再保存本次集合供下回使用。第一次開啟只建立基準；背景更新及失敗的查詢都不改變查看紀錄。

## 從影片確認參與帳號

查 `GET /videos/103/participants` 會得到一筆 `publisher`，其 `platformUid` 為 `cheng-alt`，可確認花絮發在阿澄的 YouTube 小號。查 102 則可確認是 Bilibili 帳號 `7007` 發布的限定片。

以 `GET /videos/101/participants` 查上一個回應中的合作影片。這一層以帳號為單位，因此兩個帳號可以有相同的 `creatorId`。未追蹤的主投稿者也保留其平台帳號識別碼。

```json
[
  {"platform":"youtube","platformUid":"weekend","creatorId":null,"role":"publisher"},
  {"platform":"youtube","platformUid":"cheng","creatorId":7,"role":"collaborator"},
  {"platform":"youtube","platformUid":"cheng-alt","creatorId":7,"role":"collaborator"}
]
```

兩個操作共用同一套身分判定。依署名決定主投稿帳號；沒有明示主投稿帳號才採用來源帳號。主投稿帳號列在最前，同身分依 `platformUid` 字串升冪。平台提供的「剪輯」「美術」等細分職務不在此次回應欄位內。

## 下載影片存檔與離線觀看

線上觀看仍使用各平台的內嵌播放器；下載只用於存檔與離線觀看，以免 Twitch 直播存檔過期，或 YouTube、Bilibili 影片下架後就看不到。三個平台已收錄的影片都可以下載。下載需要數十秒到數分鐘，因此 `POST /videos/103/downloads` 不等檔案完成，而是建立一個下載工作：

```json
{"downloadId":3,"videoId":103,"status":"pending","startedAt":null,"completedAt":null,"fileUrl":null,"fileSize":null,"failureReason":null}
```

新建工作回 202，並以 `Location: /downloads/3` header 指出查詢進度的位置，再排入下載佇列。佇列依建立順序（`downloadId` 遞增）先進先出，一次只下載一支，上一支完成或失敗後才接著下一支，因此排在後面的工作會維持 `pending`。同一支影片已有 `pending`、`running` 或 `completed` 的工作時，回 200 與該工作，不重複下載；只有最近一次是 `failed` 時才建立新工作。下載是在伺服器建立資源，不是讀取，因此使用 POST；下載資源以 `downloads` 集合表示。

前端以 `GET /downloads/{downloadId}` 輪詢狀態。完成時回傳檔案連結與大小，例如查工作 1：

```json
{"downloadId":1,"videoId":104,"status":"completed","startedAt":"2026-06-10T12:01:00Z","completedAt":"2026-06-10T12:03:20Z","fileUrl":"/files/1","fileSize":734003200,"failureReason":null}
```

`fileUrl` 固定為 `/files/{downloadId}`，由伺服器依工作找到檔案後回傳，不暴露磁碟上的存放路徑，也不受創作者改名或重名影響。取得檔案本身不屬於本契約的 JSON 操作。失敗時 `status` 為 `failed`，`failureReason` 說明原因。下載不會改變作品清單的影片與排序、查看基準與帳號更新時間，只更新該影片的 `download` 摘要。平台刪除、下架影片或 VOD 過期時，已收錄的影片與下載紀錄都保留，存檔照常可取得。

## 錯誤回應

| HTTP | code | 觸發條件 |
|---|---|---|
| 404 | `CREATOR_NOT_FOUND` | 正整數創作者 ID 查無資料。 |
| 404 | `VIDEO_NOT_FOUND` | 正整數影片 ID 查無已收錄的影片。 |
| 404 | `DOWNLOAD_NOT_FOUND` | 正整數下載工作 ID 查無資料。 |
| 422 | `INVALID_ID` | ID 不是整數或小於 1。 |
| 422 | `INVALID_GROUP` | body 缺少 `groupName`，或其值既不是 `null`，也不是 1–50 字、首尾無空白的字串。 |

例如查影片 999 回傳 `{"code":"VIDEO_NOT_FOUND","message":"找不到指定影片。"}`。用戶端依穩定的 `code` 處理錯誤；`message` 供人閱讀。完整 Schema 與範例見 [OpenAPI 契約](03-openapi.yaml)。
