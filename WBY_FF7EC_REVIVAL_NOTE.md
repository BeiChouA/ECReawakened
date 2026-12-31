# WorkBuddy 备注 · FF7EC 手机端复活项目

Fork 日期：2026-12-31 ｜ 上游：coffinman76/ECReawakened（GPL-3.0-or-later）

## 为什么 fork
★★★ 目前最活跃的 FF7EC 开源离线服务端（最后提交 2026-12-23 v0.3.15），且是**唯一正式支持 Android 手机端**的开源方案——推翻此前「社区无手机端方案」判断。

## 关键结构
- `PC-and-Mobile/engine/`：完整 Python 服务端（net.py / rules.py / client_ingest.py / certs.py / codec.py / masterdata_patches.py），`engine/service.json` 域名与我方手机 WW 版 `dump_ww/stringliteral.json` 逐字一致。
- `PC-and-Mobile/MOBILE-EDITION.md`：手机经 PC 玩的架构（每台 PC 独立 CA、`mobile/doh.py` iOS 加密 DNS、手机设置页）。
- `Android/ECReawakenedAndroid.apk`（49.5MB）+ `PC-and-Mobile/mobile/phone/FF7EC-Reawakened-1.7-source/`（APK 源码）；`mobile/optional/android-index.pb`/`ios-index.pb` 为资产文件名+MD5 清单。
- 资产按 `blobs/by-md5/` 匹配，可喂 MasterData/LocalizeText。

## 我方复用点
本地已有 `GameLab/Revival/FF7EC/work/octo_assets`（29G，127,077 文件）、649 表 MasterData、LocalizeText、WW/JP dump 与双语语料。重点评估：① 用我方资产+表绕过 Steam/access key 依赖 ② Android APK 直连我方本地服务 ③ 用 engine/ 对照 `protocol.spec.yaml`，省掉从零写 G3 协议层。

本地底账：`D:\WorkSpace\.workbuddy\memory\MEMORY_GameRevival.md` §2026-12-31 重大发现。