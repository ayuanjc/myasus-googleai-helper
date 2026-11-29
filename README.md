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

## 序號長度不一致怎麼辦

先講結論：**不需要變長注入**。華碩整機序號基本都是 15 位，挑一個同為 15 位、且機型在活動名單內的序號，
就能全程等長替換，零風險。

### 為什麼等長是安全的

.NET 的 `System.String` 對象佈局是固定的：

```
[0..7]   MethodTable*
[8..11]  length (int32)
[12..]   chars (UTF-16LE) + 結尾 \0\0
```

對象的分配大小由 `length` 當場決定，`chars` 內聯在對象頭之後，不指向外部緩衝區。所以等長替換只改 `chars` 那段，
`length`、MethodTable、對象大小全都不動 —— 任何指向它的引用都還有效，GC 也感知不到。這是腳本裡
`SAFE_MODE=True`（空格補齊、絕不改長度頭）的原理。

### 為什麼變長會崩

長度一變，`length` 欄位和對象大小都變，舊對象無法原地擴容，只能新建一個對象，再把全內存裡所有指向舊對象的
指針改成新地址。問題是指針散落在：

* 線程棧與寄存器裡的 JIT 棧根表（GC 用精確表掃描，要逐線程逐幀識別）
* 託管堆對象字段、數組元素
* GC Handle 表（靜態字段的 handle）
* 非託管緩存、interop 封送緩衝

盲改任何一個位置（一個恰好等於舊地址的整數、長度欄位、結構體成員）就是 `clr.dll 0xc0000005`。實測本項目
的變長重定向腳本 `hits=74 / relinked=0 / failed=18`，之後進程反覆崩潰，事件查看器記錄：

```
AsusMyASUS.exe 3.0.0.0 / clr.dll 4.8.9300.0 / 0xc0000005
.NET Runtime：由於 .NET 運行時中出現內部錯誤，進程終止 … 退出代碼為 80131506
```
這是 CLR 自身崩潰，不是可捕獲的異常。正確的變長做法是「主動構造對象給調用方」而不是改已有引用，
例如 Frida hook JIT 後的方法入口、在託管堆裡 new 一個 String 返回 —— 成本約等於自建一套 CLR 注入框架，不划算。

### 機型名也要一起換

服務端看的是 `SN + model` 這一組。本機 model 是 `G615LM`（6 字符），所以目標機型名必須也是 6 字符，
否則 model 自身也要變長替換：

| 目標機型 | model 長度 | 能否等長替換 |
|---|---|---|
| G615LW / G615LR / G635LX / G815LW / G835LX … | 6 字符 | ✅ SN 與 model 全等長 |
| FA608FP / FA608FM … | 7 字符 | ❌ model 要多 1 字符，回到變長問題 |

合格名單裡 6 字符的 Pro 檔機型共 30 款：

```
G614FH G614FM G614FP G614FR G614PH G614PM G614PP G614PR G614PW
G615JH G615LH G615LM G615LP G615LR G615LW
G635LR G635LW G635LX
G814FM G814FP G814PH G814PM G814PP
G815LM G815LP G815LR G815LW
G835LR G835LW G835LX
```

找任意一台這些機型的真機序號（15 位），SN 與 model 一起等長注入即可。

### 第三條路：根本不改內存

日誌裡出現過帶序號的明文請求名：`gsmProductInfoBySys-T5NRKD030977209`，說明序號會拼進 URL。
於是也可以走鏈路層：用 mihomo 的 `hosts:` 把該域名映射到 `127.0.0.1`（mihomo 是用戶級進程，不需要管理員），
本地起 HTTPS 服務、用**用戶級根證書**簽發（`certutil -addstore -user Root` 就行），直接返回偽造 JSON ——
序號長度隨便寫，根本不進 App 內存。代價是要復刻接口的 AES-GCM 加密與 RSA 公鑰封裝
（`EncryptWithAesGcm`、`RsaPublicKeyPem`），工程量比注入大。

### 腳本裡的那一行

```python
if target != real_sn and len(target) != len(real_sn):
    log("⚠ 長度和本機序號不一致，內存注入只能等長覆蓋，這次跳過注入。")
```

這就是唯一的長度限制。把 model 也納入等長替換（`RULES` 裡加一條 `("G615LM", "G615LW")`）即可開通同長度機型。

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
