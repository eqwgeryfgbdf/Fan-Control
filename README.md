<div align="center">

<img src="Resources/AppIcon.png" width="112" alt="Fan Control 圖示">

# Fan Control

**原生 macOS 風扇轉速與溫度監測工具**

Native SwiftUI fan and temperature monitor for the macOS menu bar.

<p>
  <img src="https://img.shields.io/badge/version-1.0.4-0A6CFF" alt="版本 1.0.4">
  <img src="https://img.shields.io/badge/macOS-15%2B-0A6CFF" alt="macOS 15 以上">
  <img src="https://img.shields.io/badge/Universal-arm64%20%7C%20x86__64-0A6CFF" alt="Universal：Apple Silicon 與 Intel">
  <img src="https://img.shields.io/badge/Swift-SwiftUI-0A6CFF" alt="SwiftUI">
</p>

[官網](https://fancontrol.emo-lab.com/) · [下載 DMG](https://github.com/eqwgeryfgbdf/Fan-Control/releases/tag/v1.0.4) · [使用說明](docs/使用說明.md) · [開發文件](docs/development.md)

</div>

![主視窗：Mac mini M4 風扇轉速曲線與溫度](docs/main-window.png)

<sub>Mac mini M4 實機畫面，擷取自改名前的版本。1.0.4 主畫面改為風扇卡片，見[版面預覽（模擬資料）](docs/multi-fan-dashboard.md)。</sub>

## 特色

| | |
| --- | --- |
| **每秒更新** | 顯示風扇轉速、CPU 與 GPU 感測器平均溫度，曲線可看最近 1、5、15 分鐘。 |
| **所有風扇並排** | 每顆風扇各有轉速、曲線、硬體上下限與目標輸入。 |
| **選單列面板** | RPM、CPU、GPU 可分別開關，附迷你走勢圖與常用轉速快捷鍵。 |
| **自動恢復** | 連線中斷、感測器失效、系統過熱或正常結束時，控制服務會嘗試恢復自動模式。 |
| **資料留在本機** | 歷史只存在記憶體，不會上傳。監測不需要管理員權限。 |

<p align="center"><img src="docs/menu-bar-chart.png" width="300" alt="選單列面板：轉速、溫度與最近一分鐘走勢"></p>

## 安裝

1. 從 [v1.0.4 Release](https://github.com/eqwgeryfgbdf/Fan-Control/releases/tag/v1.0.4) 下載 Universal DMG。
2. 將 **Fan Control.app** 拖到 Applications 後開啟。
3. 只看數值不需授權。要調速時，按「啟用風扇控制」，並依 macOS 提示在「登入項目與延伸功能」允許。

從舊版升級時，先恢復自動控制並結束舊版。安裝後移除舊名稱的 App，再到設定按「重新啟動控制服務」。

> [!IMPORTANT]
> 此版本使用 Apple Development 簽署，尚未經 Apple 公證。

## 相容性

| 項目 | 狀態 |
| --- | --- |
| Mac mini M4 監測與手動調速 | 已在 v1.0.1 至 v1.0.3 實機驗證 |
| v1.0.4 實機調速 | 待驗證 |
| 實體多風扇調速 | 待驗證，版面以模擬資料測試 |
| macOS 15、Intel 與其他機型 | 已建置，待實機驗證 |

風扇寫入依硬體而異，並非 Apple 公開的穩定 API。無法讀取的溫度會顯示 `—`。

## 從原始碼建置

需要 Xcode 26 以上，以及鑰匙圈中的 Apple Development 或 Developer ID 簽署憑證。

```sh
swift test
./scripts/build-app.sh
open 'dist/Fan Control.app'
```

打包、授權機制、安全恢復與測試細節見[開發文件](docs/development.md)。

## 文件

- [v1.0.4 版本紀錄](docs/release-v1.0.4.md)
- [實機驗證紀錄](docs/validation.md) · [手動控制測試](docs/manual-control-validation-2026-10-24.md) · [選單列與圖表驗證](docs/menu-bar-chart-validation-2026-10-24.md) · [v1.0.3 安裝實測](docs/v1.0.3-install-validation-2026-10-26.md) · [v1.0.3 改善紀錄](docs/v1.0.3-local-improvements.md)
- [第三方聲明](THIRD_PARTY_NOTICES.md)
