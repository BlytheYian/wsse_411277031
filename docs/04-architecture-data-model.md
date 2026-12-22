# 架構與資料模型

## 設計依據

作品清單以影片為單位，參與名單以帳號為單位。阿澄用主帳和小號參與同一支影片時，他的作品清單只列一支影片，點開署名則列出兩個帳號。因此資料模型分別識別創作者、平台帳號和影片，並另外保存每支影片的帳號署名。

兩個查詢共用同一套主投稿者判定規則。下表說明各層如何接收請求、套用規則和讀取資料；每一步都可用[需求中的模擬資料](01-requirements.md)逐步驗收。

觀看頁面依來源載入 YouTube、Bilibili 或 Twitch 的內嵌播放器。本契約涵蓋整理創作者、找到影片、確認參與帳號，以及下載影片供存檔與離線觀看。

| 元件 | 責任 |
|---|---|
| Router | 處理四個 GET、分類設定的 PUT 與建立下載的 POST。先驗證路徑 ID 與 JSON body，無效即回 422，不呼叫 Service；再依 Service 結果選擇 200、202 或 404 的回應 Schema。 |
| Service | 組裝資料夾目錄，決定移入資料夾或移回未分類；作品清單按影片去重，參與名單按帳號去重。建立下載時，判斷沿用既有工作（200）或新建工作（202）。 |
| Repository | 讀取創作者、影片與署名。變更分類時，在同一交易確認創作者存在、依名稱取得或建立資料夾，並更新創作者的外鍵；失敗時回滾。建立下載時，在同一交易確認影片存在、查詢未失敗的工作，沒有才新增。 |
| Download Worker | 依 `id` 先進先出處理 `pending` 的工作，一次只執行一支，依平台下載檔案並寫回狀態、檔案資訊或失敗原因；不改寫 ContentItem 與 WatchTarget。 |

## Request Flow：一次查阿澄所有帳號的新片

1. 前端送出 `GET /creators/7/videos`。Router 確認 ID 為正整數；不合格回 422。
2. Repository 查 `Creator(7)` 及其平台帳號。創作者不存在時 Service 通知 Router 回 404。若存在，取來源帳號或署名帳號屬於 7、且 `item_type = video` 的已收錄影片，涵蓋 YouTube、Bilibili 及 Twitch VOD。沒有額外署名的 Twitch VOD 依來源帳號歸入創作者的清單。
3. Repository 一併取回這些影片的來源帳號、全部署名，以及每支影片最近一筆 DownloadItem（依 `id` 取最大者）。保留其他人的署名才能判定阿澄是否主發；在範例裡，未追蹤的 `weekend` 才是主投稿者。
4. Service 依 FR-02 判定各帳號身分，再合併為「創作者在這支片的身分」。對 `ContentItem.id` 去重，依發布時間降冪、影片 ID 升冪排序。
5. Router 回傳 200 與 `CreatorVideoList`。其中 `videos` 是作品清單，`accounts` 包含每個關聯帳號最後成功更新的時間。前端依創作者 ID 讀取本機保存的上次查看紀錄，比對這次多出的影片 ID。只有成功開啟並顯示整份清單才更新紀錄。

## 帳號關聯與背景更新

使用者手動登錄頻道連結並指定創作者。系統將連結解析為平台帳號 ID，以「平台＋帳號 ID」防止重複關聯。作品頁讀取本地收錄資料，無須等三個平台同步回應。

背景工作依平台使用不同的資料來源：YouTube 與 Twitch 以 yt-dlp 取得頻道資料、影片清單與署名；Bilibili 改用自行撰寫的請求邏輯，附帶裝置簽章，並拉長查詢間隔以避免觸發風控。線上播放一律使用各平台的內嵌播放器；下載工作採用相同的分工，YouTube 與 Twitch 以 yt-dlp 下載，Bilibili 使用自行撰寫的請求邏輯。

| 背景工作 | 時機與行為 |
|---|---|
| 頻道資料與近期影片 | 每 10 分鐘檢查。已完成歷史補收的帳號每次取最近 5 筆，依「平台＋平台影片 ID」比對後寫入，已存在就略過；尚未完成的帳號繼續分頁補收。 |
| 歷史補收 | 新增帳號時啟動；服務啟動時及每 10 分鐘檢查未完成的帳號，以游標續取。歷史請求依序執行，Bilibili 頁間等待 45 秒，YouTube、Twitch 等待 1 秒。 |
| 三平台直播狀態 | 每 2 分鐘檢查。開播狀態與作品同步各自計時。 |
| 影片下載 | 單一佇列，依 `id` 先進先出。同時最多一筆 `running`；開始時改為 `running` 並寫入 `started_at`，結束時寫入 `completed` 或 `failed` 與 `completed_at`，再取下一筆 `pending`。服務重啟時，中斷的 `running` 工作改回 `pending`，因 `id` 最小而排在佇列最前面。 |

每個帳號各自保存影片資料最後成功更新的時間。成功取得資料並提交後才推進時間，即使該次沒有新增影片；失敗則保留已有內容與上次成功時間。開播狀態檢查和開啟作品頁都不會改寫這個值。

## 資料模型

創作者、平台帳號、影片構成作品查詢的主體。另以資料夾保存分類，以署名表記錄參與帳號，以 DownloadItem 記錄存檔進度。

| 實體／關聯表 | 主鍵與核心欄位 | 關係與用途 |
|---|---|---|
| Group（資料夾） | `id` PK、`name` 唯一（區分大小寫） | 一層資料夾，可包含零至多位創作者。唯一約束保證同時建立同名資料夾時也只會有一個；Repository 依名稱查找，查無才新增。 |
| Creator（創作者） | `id` PK、`display_name`、`group_id` 可空 FK → Group.id（ON DELETE SET NULL） | 每人可有多個平台帳號，但最多歸入一個資料夾；空值表示未分類。移動分類只需更新此欄位。`display_name` 不唯一，允許重名。 |
| WatchTarget（追蹤帳號） | `id` PK、`creator_id` FK → Creator.id（ON DELETE CASCADE）、`platform`、`external_id`、`channel_url`、`history_sync_cursor`、`content_checked_at` 可空 | 多對一連到 Creator；`(platform, external_id)` 唯一，避免把不同平台的同名 ID 混為一人。`content_checked_at` 對外映射為 `AccountSync.lastSuccessfulSyncAt`，空值表示尚無更新紀錄。 |
| ContentItem（收錄內容） | `id` PK、`watch_target_id` 必填 FK → WatchTarget.id（ON DELETE CASCADE）、`platform`、`external_id`、`item_type`（`video`／`live`）、`title`、`published_at` | `(platform, external_id)` 唯一：同一支影片不論從幾個追蹤帳號的頻道抓到，都只收錄一筆。`platform` 與來源 WatchTarget 的平台相同。先收錄到的帳號就是來源帳號；之後從其他頻道抓到同一支影片時不新增、也不改來源。每筆內容都必須有來源追蹤帳號，其他參與者存在 ContentItemCollaborator。同一位創作者在兩個平台發布相同內容，平台不同，算兩支影片。平台刪除、下架影片或 VOD 過期時，不刪除 ContentItem。本次只選 `item_type = video` 的內容；Twitch VOD 也以 `video` 收錄，`live` 是直播當下的紀錄，不列入作品清單。內部 ID 對外成為 `videoId`；來源帳號提供平台，影片署名提供主發身分。 |
| ContentItemCollaborator（影片署名） | `id` PK、`content_item_id` FK → ContentItem.id（ON DELETE CASCADE）、`platform`、`platform_uid`、`is_primary`、`role` | 一支影片可有多筆署名。帳號以平台和 UID 對應 WatchTarget，未追蹤時也可獨立存在。表中的 `role` 保存平台職務文字，API 的 `role` 由主投稿規則推導。 |
| DownloadItem（下載工作） | `id` PK、`content_item_id` FK → ContentItem.id（ON DELETE CASCADE）、`type`（本次固定為 `vod`）、`status`（`pending`／`running`／`completed`／`failed`）、`triggered_by`（`manual`）、`file_path` 可空、`file_size` 可空、`started_at` 可空、`completed_at` 可空、`failure_reason` 可空 | 一支影片可有多筆下載工作，但同時最多一筆不是 `failed`（部分唯一約束）。`id` 對外成為 `downloadId`，遞增的 `id` 即佇列順序；`file_path` 只在伺服器內部使用，存放路徑為 `{下載根目錄}/{platform}/{creator.display_name}/{external_id}.{副檔名}`；檔名用平台影片 ID，避免重名創作者的檔案互相覆蓋。對外的 `fileUrl` 固定為 `/files/{downloadId}`，不暴露磁碟路徑，也不受創作者改名影響。`vod` 指已發布、可隨選觀看的影片，涵蓋 YouTube、Bilibili 影片與 Twitch 直播存檔，相對於直播當下的錄製（`live_recording`）。本次只有手動觸發的影片下載；直播錄製與自動下載（`auto`）不在範圍內。影片在平台下架後，下載紀錄與檔案都保留。 |

查參與名單時，先將同帳號署名合併（任一筆標為主投稿者即保留此身分），補入缺少的來源帳號。全片沒有明示主投稿者時才把來源帳號標為主投稿者。查作品時再把同一創作者的多個帳號折成一筆影片。這兩個層級分別保留「誰用哪個帳號參與」及「這個人共有幾支作品」。

## 需求追蹤

前端的查看紀錄不是伺服器端實體。它以 `creatorId` 為鍵，值為上次成功顯示的完整影片 ID 集合；從未查看與查看過空清單分開處理。

| FR | API（operationId） | OpenAPI Schema | 負責元件 | 使用實體 |
|---|---|---|---|---|
| FR-01 | listCreatorVideos | VideoSummary 的 videoId、publishedAt | Repository 收集來源與署名，Service 以影片去重與排序 | Creator、WatchTarget、ContentItem、ContentItemCollaborator |
| FR-02 | listCreatorVideos、listVideoParticipants | ParticipationRole | Service 共用帳號身分規則，作品清單再按人合併 | WatchTarget、ContentItem、ContentItemCollaborator |
| FR-03 | listVideoParticipants | Participant 的 platformUid、creatorId | Repository 保留未追蹤帳號，Service 合併重複署名 | ContentItem、ContentItemCollaborator、WatchTarget |
| FR-04 | listCreatorVideos、listVideoParticipants、setCreatorGroup、createVideoDownload、getDownload | Error、PositiveId | Router 先檢查 ID（422）；Repository 再檢查存在性（404） | Creator、ContentItem、DownloadItem |
| FR-05 | listCreatorGroups、setCreatorGroup | GroupDirectory、GroupAssignment、GroupName、Error（INVALID_GROUP） | Service 組裝含未分類成員的目錄；Repository 在交易中更新分類 | Group、Creator |
| FR-06 | listCreatorVideos | CreatorVideoList.videos、VideoSummary.videoId | 前端比對前一次成功開啟時保存的影片 ID | ContentItem.id（基準存於前端，以 creatorId 為鍵） |
| FR-07 | listCreatorVideos | CreatorVideoList.accounts、AccountSync | 排程逐帳號更新，Repository 讀取各帳號最後成功時間 | WatchTarget |
| FR-08 | createVideoDownload、getDownload、listCreatorVideos | Download、DownloadStatus、VideoSummary.download（DownloadRef） | Service 決定沿用或新建工作，Download Worker 執行下載 | ContentItem、DownloadItem |

例如 FR-03 對應 `GET /videos/101/participants` → `Participant.creatorId` → Repository 左連接 → `ContentItemCollaborator.platform_uid = weekend` 無對應 WatchTarget。因此仍有一筆主投稿帳號，且 `creatorId` 為 null。
