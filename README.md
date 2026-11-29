# MyASUS × Google AI 資格一鍵助手

> **適用範圍聲明**：本工具僅適用於 **ASUS（華碩）主板 / 華碩整機**，且該機器已安裝並登入 Microsoft Store 版 MyASUS。
> MyASUS 讀設備資訊依賴 ASUS System Control Interface 驅動與 ASUSTeK WMI/ACPI 接口，非華碩硬件取不到序號與機型，
> 工具會在第一步（找不到 MyASUS 包）直接退出。支援 ASUS 筆記本、ASUS 台式整機、ASUS 主板自裝機；
> 不支援其他品牌整機/主板、虛擬機、未裝 MyASUS 的環境，也不提供任何繞過廠商校驗的手段。

華碩 2026 年「買指定筆記本送 Google AI Pro / Google AI Plus」活動，兌換入口只存在於 MyASUS 客戶端的
「使用者中心 → 會員專屬優惠券」裡，而且必須同時滿足三個條件才會真的發出資格查詢：

1. **客戶端地區 = HK/國際版** — 國行安裝默認 `crm_config.json` 是 `"region":"CN"`
2. **介面語言 = 繁體中文（香港）** — 否則 `RegionCode` 取到 `en`，`GetPromotion` 直接 NullReference，
   `GoProValidate` 返回空 body，日誌只寫 `JSON 字符串無效`，看起來像「沒券」
3. **已登入華碩帳號** — 未登入時同一個接口也是空響應

滿足後客戶端才會調 `AsusApi.Api.Redeem.GoProValidate`，服務端回業務碼：

| Result | 含義 |
|---|---|
| 0 / 1 | 有資格，去 App 點領券 |
| 2 | 無資格：序號已被人註冊過，或機型不在活動名單 |

本項目把這三步串成一條命令，並從 `AsusApi_*.log` 裡把業務碼讀出來。

## 為什麼會有 Result 2

華碩活動條款（FAQ 1057238）寫得很死：

> Each eligible product (identified by its serial number) entitles the User to one (1) Offer redemption,
> and only one (1) Offer may be claimed per product, **on a first-registered basis**.

也就是一機一券、先註冊先得、以序號為準不認人。所以國行機器把地區切到 HK 之後，只要該序號不在投放範圍
就是 2；同一台機器被別的帳號先綁過，也是 2。

## 用法

### 方式一：打包版（免裝 Python）

解壓 `MyASUS_GoogleAI_Helper.zip`，雙擊 `MyASUS_GoogleAI_DIR.exe`：

```
請輸入要用來查資格的 15 位序號（機器背面 / 包裝箱貼紙）
直接回車 = 用本機序號（只切地區）
```

### 方式二：源碼

```bash
python asus_googleai_oneclick.py                 # 互動輸入序號
python asus_googleai_oneclick.py --sn T9NRCX05C44038B --watch 60
python asus_googleai_oneclick.py --no-inject      # 只切地區，用本機序號查
python asus_googleai_oneclick.py --restore        # 還原地區設定
```

腳本會自動完成：關掉 MyASUS → 改 `crm_config.json` 的 `region` 為 `HK`（原檔備份為 `.bak`）→ 重啟 App
→ 等自動登入 → 設定裡把語言切成「中文 / 香港」→ 點進 使用者中心 → 優惠券 → 讀日誌裡的 Result。

報告寫在 `%LOCALAPPDATA%\MyASUS-GoogleAI-OneClick\report.txt`。

## 換序號是怎麼做的

`--sn` 走的是記憶體等長覆蓋：掃描 MyASUS 進程私有堆，只改「字串長度頭 = 目標長度」且內容等於本機序號的
.NET string，絕不動長度欄位。限制與風險：

* 只能等長替換（華碩整機序號多為 15 位，換同長度機型最穩）
* 改寫 interned string 有機率被 CLR 判定堆損壞 → `clr.dll 0xc0000005` / 退出碼 `80131506`。
  腳本檢測到進程消失會自動重啟 App 並降級為「不注入」繼續跑，同時明確告訴你：這次的 Result 只代表本機序號。
* 注入只在本次 App 運行期間有效，App 重啟即恢復真值。

## 環境

* Windows 10/11
* Microsoft Store 版 MyASUS（測試版本 4.0.82.0，登入過一次）
* Python 3.8+（源碼版）；打包版不需要
* 能訪問 asus.com 的網路（香港節點更穩）

## 活動與機型名單

* 活動頁：https://www.asus.com/hk/content/asus-googleai/
* 條款：https://www.asus.com/support/faq/1057238/
* 合格機型名單（靜態 JSON，約 680 款）：https://dlcdnwebimgs.asus.com/files/media/202607/19800b40-fe82-4c4d-b0c7-96b2e9af5ff9/model.json

## License

MIT
