<div align="center">

<img src="assets/logo.svg" width="160" height="160" alt="Runtime Recovery Kit logo">

# Runtime Recovery Kit · Agent 恢復工具

**agent 啟動、工具探索、終端輸入模式與任務中斷的恢復筆記和小工具：找出失敗的那一層、保留原任務、核驗修復。**

[![Synthetic recovery checks](https://github.com/lzhs1995/runtime-recovery-kit/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/lzhs1995/runtime-recovery-kit/actions/workflows/checks.yml)
![Python 3.11 · 3.14 in CI](https://img.shields.io/badge/Python-3.11_%C2%B7_3.14_in_CI-356484)
![Bash · Zsh](https://img.shields.io/badge/shell-Bash_%C2%B7_Zsh-555)

[English](README.md) · 繁體中文

[觀看示範](#demo) · [開始使用](#開始使用) · [定位與核驗](#定位與核驗) · [驗證範圍](#驗證範圍) · [更新紀錄](#更新紀錄) · [引用](#引用) · [Star 歷史](#star-歷史)

</div>

[Agent 入口](AGENTS.md) · [技能](SKILL.md)

這份指南整理 agent 啟動、工具探索、終端輸入模式及任務中斷的恢復方法。先定位失敗層、保留原任務，再以實際操作核驗修復效果。

本工具集包含通用 Markdown 文件、終端恢復函式與適配器、Codex 寫入鎖觀測、套件診斷、明確布局的客戶端管理器、啟動器、設定式派發器及 DSH 終端適配器。不包含 Codex、Herdr、DSH SDK、模型服務、私有設定或會話記錄；自動會話恢復不在這一版內。

## 功能

![三個終端畫面依序顯示游標隱藏與焦點回報開啟、重設後的模式回讀，以及缺少執行環境的診斷](assets/features.png)

*圖 1. 截取自[已發布的示範影片](https://www.youtube.com/watch?v=S-13Qtys5m4)。虛擬顯示器上的獨立 xterm 執行公開提交 `906c1f1` 的終端重設函式與工具鏈診斷程式；此後 `main` 上的 `scripts/` 沒有改動。診斷使用合成設定，應用程式候選清單為空。*

### 1. 確認故障的模式

第一個畫面顯示 xterm 對兩項模式查詢的回應。模式 25 為 reset，表示游標隱藏；模式 1004 為 set，表示終端會回報焦點變化。這兩項讀值將問題定位到終端輸入模式。

### 2. 核對重設結果

執行函式後，xterm 回報模式 25 為 set、模式 1004 為 reset。重新讀取的前五個輸入字元為 `READY`。這三項觀察分別核對了游標設定、焦點回報設定，以及此終端收到的輸入。

### 3. 診斷缺少的執行環境

提供空的應用程式候選清單時，診斷程式回報 `NEEDS_REPAIR`，原因為 `OFFICIAL_CUA_RUNTIME_MISSING`。應用程式呼叫次數為零，診斷程式傳回結束碼 1。這個案例示範如何辨識缺少的先決條件。

## 架構

![終端模式重設、寫入鎖觀察、套件診斷、CLI 啟動及套件管理的獨立路徑](assets/architecture.png)

*圖 2. 實線表示操作，虛線表示觀察結果。終端、作業系統與指定的 agent CLI 均位於本工具包之外。*

- **終端與工作階段檢查。** Shell 函式將控制序列送到目前的終端。另一個寫入鎖觀察程式核對原討論串的歷史檔標頭和原生寫入鎖。閒置讀值只反映檢查當下；外部用戶端恢復工作階段時仍須取得寫入鎖。[終端整合](references/terminal-integration.md) · [寫入鎖觀察](references/writer-observation.md)
- **診斷與啟動。** 診斷程式檢查明確指定的布局並回報讀值。一般啟動時，若標準輸入與輸出皆為 TTY，啟動器會呼叫指定的終端輔助程式，接著執行啟動診斷，最後以原參數執行指定的 CLI 並取代自身。即使啟動診斷失敗，CLI 仍可能繼續啟動。[啟動器](references/toolchain-launch.md)
- **套件變更。** 用戶端管理程式先針對選取的操作建立計畫。套用時會核對計畫摘要、布局與操作項目，才執行套件變更。[用戶端管理](references/codex-client.md)

## 開始使用

從 [lzhs1995/runtime-recovery-kit](https://github.com/lzhs1995/runtime-recovery-kit) 取得完整目錄後，請 agent 閱讀 `AGENTS.md` 與 `SKILL.md`。Codex、Claude Code、Gemini CLI 及其他可讀 Markdown 的 agent 都由同一入口閱讀；客戶端自動探索行為仍須另外確認。本工具集沒有安裝器。`SKILL.md` 裡的技能名稱是 `agent-toolchain-recovery`，不是倉庫名稱。

> 請讀我的 runtime-recovery-kit 工作副本中的 AGENTS.md 和 SKILL.md。agent 當掉後我的終端機游標不見了：告訴我先查哪一層、用哪條命令，不要往其他 agent 的輸入框送任何東西。

文件不限定平台；終端函式需要 Bash 或 Zsh 及相容的終端模擬器，手動命令使用 Bash，可選提示符 hook 使用 Zsh。觀測模組需要 POSIX Python 及符合原生鎖定契約的 Codex 版本，詳見[寫入鎖觀測](references/writer-observation.md)。這些腳本不適用於原生 Windows；macOS 簽名與原生應用仍需要另外的工具。

## 恢復終端輸入模式

<a id="demo"></a>

<a href="https://www.youtube.com/watch?v=S-13Qtys5m4"><img src="https://i.ytimg.com/vi/S-13Qtys5m4/maxresdefault.jpg" alt="觀看恢復示範" width="560"></a>
<br><sub>游標消失時，怎樣驗證終端已復原？（1:24）· English / 繁體中文字幕</sub>

[觀看恢復示範](https://www.youtube.com/watch?v=S-13Qtys5m4)，對照測試終端機在重設前後回報的游標與焦點事件模式，再查看套件診斷結果。

受影響程式已將終端交回互動 shell 提示符後，於本目錄執行：

```sh
. ./scripts/terminal_modes.sh
if [ -t 0 ] && [ -t 1 ]; then
    codex_toolchain_reset_terminal_modes
fi
```

載入檔案只定義函式。呼叫函式會寫入控制序列，重設滑鼠、焦點、括號貼上與鍵盤協議並顯示游標，不清除畫面、歷史或輸入緩衝。不要在仍運行的 TUI 裡循環執行，也不要將命令注入其他 agent 的輸入框。此函式不重設全部終端屬性，也不修復已崩潰的應用程式。

手動命令及可選的 Zsh 提示符整合見[終端接線](references/terminal-integration.md)。兩個適配器從自己的目錄載入原函式，不需要固定機器路徑。Zsh hook 保留原本的互動 TTY 與 `CMUX_SURFACE_ID` 條件；環境標記不代表身份認證。

[套件 helper 布局函式](references/package-layout.md)接收明確的套件與 entry 路徑，核對選中的 helper 是否與套件 helper 為同一檔案。這只是 client 管理工具的一個抽取函式，不驗簽，也不提供完整 updater。

[明確布局 doctor](references/doctor-layout.md)檢查提供的設定、套件 helper 與 macOS 簽名；不預設安裝位置，只有選定路徑才寫快取或報告。`--startup` 保留原非阻斷且可能仍待完整驗簽的結果。

可選的 [Codex 客戶端管理器](references/codex-client.md)分開設定驗證、原生狀態檢查、動作規劃及明確套用。它保留原 signed-package 更新交易，只支援對應的 macOS Apple Silicon 套件。所有安裝路徑及剩餘空間門檻由私有布局提供；套用更新會下載、切換別名，並可能移除精確的上一個自有套件。儲存 plan 本身不做這些檢查或變更。

## 定位與核驗

依[故障層次](references/recovery-layers.md)選擇最小檢查；[來源與範圍](references/source-scope.md)列明已收錄與延後的模組。沿用既有任務授權，保留原控制器、會話、原次與結果；未知結果先核對再決定是否重試。

設定可解析、檔案已安裝、客戶端實際載入及任務成功是不同結果。回報實際觀察及尚未驗證的邊界；應用可用或模型串流完成，不能代替研究內容的驗收。

## 驗證範圍

原函式與觀測模組逐位元組不變，沿用其 11 項合成測試及固定提交 CI 證據。新增兩個終端適配器只把函式載入路徑改為套件相對位置；獨立差量測試核對搬移目錄、非 TTY 靜默、命令錯誤、提示符 hook 去重及退出碼保留，詳見[測試邊界](references/validation.md)。測試僅使用管道與暫存目錄，不讀真實 history、不重設真實終端、不啟動客戶端、應用或模型。可在根目錄執行 `python3 -B -m unittest discover -s tests -v`。

[GitHub Actions 工作流程](https://github.com/lzhs1995/runtime-recovery-kit/actions/workflows/checks.yml)在 Linux／macOS 及 Python 3.11／3.14 執行合成測試。請由工作流程連結查看每筆提交的實際結果。2026-12-05 在 `41f9106` 本機執行，Python 測試 75 項、Node 合成測試 12 項，全部通過。

不宣稱所有 agent 或原生平台都已實測。原模組沒有授權宣告；本工具集不新增授權條款，也不散布第三方二進位。

## 明確設定的適配器派發

可選的[適配器派發器](references/agent-dispatch.md)以明確私有設定選擇 argv，原樣轉交參數，再以 `exec` 取代自身。只有設定精確標記才改寫 `HERDR_AGENT`，否則保留繼承值。它會啟動指定程式，不包含 agent CLI、模型、profile 或會話。

## 明確布局的啟動器

可選的[啟動器](references/toolchain-launch.md)執行指定 doctor，再以 `exec` 取代自身，保留原 CLI 參數與 PID。所有路徑由私有布局檔明確提供；doctor 會寫指定報告，只有 stdin、stdout 同時為 TTY 才呼叫終端恢復。啟動檢查失敗仍允許 CLI 繼續，不代表修復成功。套件不包含 CLI 二進位、會話選擇或模型預設。

## DSH 終端適配器

可選的 [DSH 適配器](references/dsh-adapter.md)啟動明確設定的外部 DSH binary 與 profile，保留原同 session 事件、收尾及只核名稱的握手；Herdr 回報明確停用或提供私有 env 視圖。npm `0.2.1-rc.2` 與 wire `0.0.1` 是不同的靜態來源值，不是真實 initialize 回執。套件不附 SDK、模型／provider 設定或會話。新增 Node 合成測試由 `node --test tests/test_herdr_dsh.mjs` 單獨執行。

## 更新紀錄

| 日期 | 改動 | 合併 PR |
| --- | --- | --- |
| 2026-12-09 | 在 README 新增功能、架構與相關專案章節。 | [#4](https://github.com/lzhs1995/runtime-recovery-kit/pull/4) |
| 2026-12-06 | 更新 README 首頁與驗證數量。 | [#3](https://github.com/lzhs1995/runtime-recovery-kit/pull/3) |
| 2026-12-01 | 在英文與繁體中文 README 連結專案影片。 | [#2](https://github.com/lzhs1995/runtime-recovery-kit/pull/2) |
| 2026-11-10 | 修正雙語 CI 驗證狀態。 | [#1](https://github.com/lzhs1995/runtime-recovery-kit/pull/1) |

目前尚無標記版本。完整紀錄見 [CHANGELOG.md](CHANGELOG.md) 與[已合併的 PR](https://github.com/lzhs1995/runtime-recovery-kit/pulls?q=is%3Apr+is%3Amerged)。

## 相關專案

![圖 3. Runtime Recovery Kit 檢查本機寫入鎖，另一個啟動器則可執行設定中指定的 Codex 用戶端。](assets/related-projects.png)

核查於臺北時間 2026-12-09 02:05。GitHub 將本工具包及下列五個儲存庫均標示為非 fork。

### 外部用戶端

| 專案 | 用途 | 星標 | SPDX | `main` 最近提交（UTC） |
| --- | --- | ---: | --- | --- |
| [openai/codex](https://github.com/openai/codex) | Codex 負責選擇並恢復工作階段。本工具包可檢查該用戶端的本機狀態，也可啟動另行安裝的執行檔。 [原始碼](https://github.com/openai/codex/blob/0078bdfe14582e0648eafc0fdf27b0d968d5cfb1/codex-rs/cli/src/main.rs#L2679-L2687) | 137,644 | Apache-2.0 | [2026-12-08 17:36:39](https://github.com/openai/codex/commit/0078bdfe14582e0648eafc0fdf27b0d968d5cfb1) |

**相同點。** 兩者都會使用既有 Codex 執行緒的識別碼。 **不同點。** Codex 恢復所選的工作階段。本工具包檢查原始歷史與寫入鎖，另由啟動器執行本機設定指定的用戶端。單獨檢查寫入鎖不會啟動 agent。 [鎖定檢查](https://github.com/lzhs1995/runtime-recovery-kit/blob/7911727fb68884fd94eae4c3ab23fb36ac6f272e/scripts/resume_check.py#L38-L64) · [啟動器](https://github.com/lzhs1995/runtime-recovery-kit/blob/7911727fb68884fd94eae4c3ab23fb36ac6f272e/scripts/toolchain_launch.py#L60-L65)

本次文件更新未複製 Codex 的原始碼。

## 引用

如果 Runtime Recovery Kit 對已發表的研究有幫助，請引用：

```text
Lu, R. Runtime Recovery Kit [Computer software]. https://github.com/lzhs1995/runtime-recovery-kit
```

```bibtex
@software{Lu_Runtime_Recovery_Kit,
author = {Lu, Ruipeng},
title = {{Runtime Recovery Kit}},
url = {https://github.com/lzhs1995/runtime-recovery-kit}
}
```

GitHub 儲存庫側欄的「Cite this repository」按鈕會根據 [CITATION.cff](CITATION.cff) 給出相同的 APA 與 BibTeX 條目。

## Star 歷史

[![Star History Chart](https://api.star-history.com/svg?repos=lzhs1995/runtime-recovery-kit&type=Date)](https://star-history.com/#lzhs1995/runtime-recovery-kit&Date)

### 同一維護者的相關工具

| 專案 | 用途 | 星標 | SPDX | `main` 最近提交（UTC） |
| --- | --- | ---: | --- | --- |
| [ccc](https://github.com/lzhs1995/ccc) | 在原終端繼續執行停住的 Codex 或 Claude Code 工作階段。 [原始碼](https://github.com/lzhs1995/ccc/blob/719b3ca9f5be710c4f3ab915fda2f9a99b46352b/cmux_codex_watch.py#L4654-L4661) | 0 | MIT | [2026-12-01 09:21:16](https://github.com/lzhs1995/ccc/commit/719b3ca9f5be710c4f3ab915fda2f9a99b46352b) |
| [agent-ops-skills-public](https://github.com/lzhs1995/agent-ops-skills-public) | 核驗百度網盤傳輸，並預覽本機磁碟維護工作。 [原始碼](https://github.com/lzhs1995/agent-ops-skills-public/blob/f80dd10d6fe0bec9664c2c44601f9c313c134e1d/agentops/netdisk.py#L526-L529) | 0 | 未標示 | [2026-12-08 17:52:57](https://github.com/lzhs1995/agent-ops-skills-public/commit/f80dd10d6fe0bec9664c2c44601f9c313c134e1d) |
| [multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration) | 協調 agent 工作階段之間的分工、交接與交付證據。 [原始碼](https://github.com/lzhs1995/multi-agent-collaboration/blob/992b4482785d07379706237338619053c01349d7/scripts/collaboration_profile.py#L40-L49) | 0 | MIT | [2026-12-08 12:59:46](https://github.com/lzhs1995/multi-agent-collaboration/commit/992b4482785d07379706237338619053c01349d7) |
| [cross-device-remote](https://github.com/lzhs1995/cross-device-remote) | 從 Mac 將已授權的工作送往 Windows，再取回結果核驗。 [原始碼](https://github.com/lzhs1995/cross-device-remote/blob/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f/scripts/wbagent.py#L396-L407) | 0 | MIT | [2026-12-05 20:52:36](https://github.com/lzhs1995/cross-device-remote/commit/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f) |
