# Ultimate Vocal Remover 6

![UVR6](docs/images/UVR6_screenshot.png)

[![Release](https://img.shields.io/github/release/anjok07/ultimatevocalremovergui.svg)](https://github.com/anjok07/ultimatevocalremovergui/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/anjok07/ultimatevocalremovergui/total.svg)](https://github.com/anjok07/ultimatevocalremovergui/releases)

## 關於本專案

Ultimate Vocal Remover（UVR）可將歌曲分離為各個音軌，例如人聲、伴奏、鼓與貝斯。它採用最先進的 AI 模型，且完全在你的本機電腦上運作，免費且開源。

UVR6 是 UVR5 的完全重寫版本，帶來全新介面、集結社群模型的下載中心（Download Center）、新式神經網路架構、全新的音訊工具（Audio Tools），以及「完成結果（Finished Results）」視窗，讓你在儲存前先試聽並混音各個分軌。

- **贊助本專案**
    - [贊助（Donate）](https://www.buymeacoffee.com/uvr5)

## 新增功能

- **全新介面**：從零重新打造，內建佈景主題與無障礙選項。
- **完成結果**：在儲存之前，即可試聽各個分軌、靜音（Mute）與獨奏（Solo），並進行混音。「練習模式」還可讓你循環播放特定片段並升降調。
- **全新下載中心**：將所有模型整合在同一張表格中，支援排序、搜尋，下載前即可查看各模型的用途。
- **全新模型架構**：除了原有的 MDX-Net、VR 與 Demucs 之外，新增支援 BS-Roformer、Mel-Band Roformer、SpatialFormer、DeFormer、SCNet、Bandit、Apollo 等架構。
- **支援權重的模型融合（Ensemble）**：在同一首歌曲上執行多個模型並融合結果，還能為不同模型設定權重比例。
- **音訊工具（Audio Tools）**：將 14 種工具集中於一處，從時間伸縮（Time Stretch）、Matchering 到 AutoMashup 與音訊轉 MIDI（Audio to MIDI）應有盡有。
- **支援更多顯示卡**：涵蓋 NVIDIA GTX 900 系列至 RTX 50 系列、AMD Radeon 與 Intel Arc。
- **內建七國語言**：包含英文、西班牙文、法文、簡體中文、韓文、巴西葡萄牙文與日文（含說明指南），同時支援自行安裝他人製作的語言包。
- **命令列工具**：`UVR_CLI.exe` 可透過腳本直接分離歌曲，無須開啟圖形視窗。

## 下載

所有版本皆可於 [發行頁面（Release page）](https://github.com/Anjok07/ultimatevocalremovergui/releases/latest) 下載。

### Windows

UVR6 需要 64 位元的 Windows 10 或 Windows 11，請依你的顯示卡選擇對應的安裝檔：

| 安裝檔 | 支援顯示卡 |
|---|---|
| **UVR6** | NVIDIA GeForce GTX 900 系列至 RTX 40 系列。若電腦沒有支援的顯示卡，也請選擇此版本（UVR 將改用處理器 CPU 運作）。 |
| **UVR6 for RTX 50 Series** | NVIDIA GeForce RTX 50 系列 |
| **UVR6 for AMD Radeon** | AMD Radeon RX 7000 與 RX 9000 系列 |
| **UVR6 DirectML** | 較舊的 AMD Radeon 顯示卡（RX 400 至 RX 6000 系列）與 Intel Arc，需 Windows 10 版本 2004 或更新版本 |

注意事項：
- 若你選錯了與顯示卡不符的安裝檔，安裝程式會在正式安裝前提醒你應該改用哪一個版本。
- 每個安裝檔皆內建一個預設模型，讓你安裝完就能立即分離歌曲；其餘模型可透過 UVR6 內的下載中心取得，請預留額外的硬碟空間。
- 請僅從本頁面或我們的官方網站下載 UVR：[uvr6.ai](https://uvr6.ai)、[ultimatevocalremover.com](https://ultimatevocalremover.com) 與 [ultimatevocalremover.ai](https://ultimatevocalremover.ai)。這些是僅有的官方下載來源。

### Mac

Mac 版 UVR6 提供兩種應用程式，請依你的 Mac 機型選擇：

| 下載項目 | 適用 Mac | macOS 版本需求 |
|---|---|---|
| **UVR6 for Apple Silicon**（arm64 檔案） | 配備 M1 晶片或更新晶片的 Mac | Ventura 13.4 或更新版本 |
| **UVR6 for Intel**（x86_64 檔案） | 配備 Intel 處理器的 Mac | Monterey 12 或更新版本 |

由於目前尚未經過 Apple 簽章，首次開啟時 macOS 會阻擋 UVR6。請參閱 [如何開啟應用程式](docs/INSTALLATION.md#mac)。

### Linux

將於 Mac 版本之後推出。

### 尋找 UVR5？

UVR v5.6 仍持續提供給想繼續使用的使用者。你可以同時並存安裝 UVR5 與 UVR6，安裝 UVR6 不會移除或更動 UVR5。

- [UVR v5.6 下載（Windows、Mac、Linux）](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v5.6)
- [UVR v5.6 原始碼](https://github.com/Anjok07/ultimatevocalremovergui/tree/uvr5)

## 了解更多

UVR6 內建的說明指南（Help Guide）已大幅擴充，詳細解釋每個選項的功能、使用時機，以及不確定時該怎麼選，因此本頁面不再重複贅述。點擊 UVR6 內的問號按鈕或按下 F1 即可開啟，也可以將滑鼠游標停留在任何選項上檢視簡短說明。

- [安裝指南（Installation）](docs/INSTALLATION.md)：安裝檔選擇、Windows 警告說明與首次啟動步驟。
- [功能簡介（Features）](docs/FEATURES.md)：快速瀏覽 UVR6 的各項功能。
- [音訊工具（Audio Tools）](docs/AUDIO_TOOLS.md)：14 種工具的說明，以及如何取得音訊轉 MIDI 模型。
- [命令列（Command Line）](docs/COMMAND_LINE.md)：完整的 `UVR_CLI` 指令與範例。
- [疑難排解（Troubleshooting）](docs/TROUBLESHOOTING.md)：日誌檔、GPU 安全模式與問題回報方式。
- [從原始碼建置（Building From Source）](docs/BUILDING_FROM_SOURCE.md)：供開發者參考。

## 隱私權：UVR 何時會連線？

你的音訊絕對不會離開你的電腦，所有模型都在你本機的處理器或顯示卡上運作。UVR 沒有帳號系統、無追蹤、無分析、無廣告，也絕對不會傳送你的檔案、檔名、資料夾、設定或任何硬體資訊。

UVR 僅會在少數情況下連網，且每次都只是單純的檔案下載，不會附帶任何與你有關的資料。唯一會附加在請求中的只有版本號（例如 `UVR6/v6.0.3`）。如同所有網路下載一樣，回應請求的伺服器會看到你的 IP 位址。這些伺服器幾乎都是 GitHub，部分模型則來自 Hugging Face、Google Drive、Zenodo 與 Meta 的檔案伺服器。

**UVR 啟動時會自動執行的連線**

| 項目 | 用途 | 如何關閉 |
| --- | --- | --- |
| 簡短檢查 github.com 連線 | 判斷下載中心是否可用 | 使用 `--offline` 參數啟動 UVR |
| 公告（Bulletin） | 開發者最新消息，顯示於說明指南中 | 使用 `--offline` 參數啟動 UVR |
| 更新檢查 | 有新版本推出時通知你 | 使用 `--offline` 參數啟動 UVR |
| 模型資訊表 | 讓 UVR 掌握的各模型設定保持最新 | 使用 `--offline` 參數啟動 UVR |
| 每日計數（每天一次） | 讓開發者大致了解每天開啟了多少份 UVR。原理是下載一個極小的檔案並由 GitHub 計算下載次數，不含任何 ID 或個人資訊 | 在「一般（General）」頁面取消勾選 **Count this copy** |

**僅在你主動操作時連線**

- **下載中心**：開啟時載入模型清單，以及下載你所選擇的模型。
- **從 Hugging Face 連結安裝**：下載你貼上連結中的檔案。
- **更新**：當你點擊 **下載並安裝（Download and Install）** 時下載新版本。僅在你同意自動更新時才會自動執行，可於「一般」頁面更改設定。
- **外部連結**：贊助、回報問題以及說明指南中的連結，會以你自己的瀏覽器開啟。

**絕對不會發生的事**

- 當機報告與支援日誌僅會儲存在你的本機電腦，UVR 絕不會自動上傳。若你要分享，需由你自行傳送。
- 在分離、轉檔或播放音訊的過程中，不會傳送任何資料。

加上 `--offline` 參數啟動後，UVR 將完全不會對外連線，除了下載之外的所有功能都能照常運作。

## 授權條款

**Ultimate Vocal Remover** 的程式碼採用 [MIT 授權條款](LICENSE)。

注意事項：
- MIT 授權僅涵蓋 UVR 本身的程式碼，不涵蓋 UVR 所整合的函式庫、程式、字型、神經網路架構或模型。這些項目各自保留其原作者所訂定的授權條款，完整清單、作者與授權可於 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 檢視。
- MIT 授權僅涵蓋程式碼，不含名稱。**Ultimate Vocal Remover**、**UVR**、**UVR5**、**UVR6** 等名稱以及 UVR 標誌皆未授權給他人使用。歡迎基於程式碼進行開發，但請勿將這些名稱或標誌用於你自己的應用程式、網站、服務或下載頁面，或以任何方式暗示該專案為官方或由我們製作。我們僅有的官方網站為 [uvr6.ai](https://uvr6.ai)、[ultimatevocalremover.com](https://ultimatevocalremover.com) 與 [ultimatevocalremover.ai](https://ultimatevocalremover.ai)。UVR 是免費軟體，任何其他使用 UVR 名稱或收費的網站皆非官方所有。唯一例外是經授權使用 UVR 名稱的獨立網站 UVR Online（uvronline.app）。
- 下載中心內的模型來自社群中的眾多作者。在將模型用於你自己的作品之前，請確認該模型的授權條款並標註原作者。
- 若第三方應用程式開發者希望使用 UVR 的程式碼或模型，請遵守 MIT 授權，註明來源自 UVR 及其開發者。

## 致謝

- **核心開發者**
    - [Anjok07](https://github.com/anjok07)

- ⭐ **特別感謝**
    - [aufr33](https://github.com/aufr33)：共同開發 UVR5，並訓練了許多讓 UVR 聞名的模型。沒有 aufr33 就不會有今天的 UVR。

- **測試人員**
    - 感謝所有在 UVR6 發布前參與測試的夥伴，特別感謝 becruily 與 isling。

- **翻譯貢獻**
    - [KB-FW](https://github.com/KB-FW)：將 UVR6 翻譯成韓文，非常感謝！

- **UVR5 致謝名單**
    - [ZFTurbo](https://github.com/ZFTurbo)：建立並訓練 MDX23C 模型。
    - [DilanBoskan](https://github.com/DilanBoskan)：你在專案初期的貢獻對 UVR 的成功至關重要，非常感謝！
    - [Bas Curtiz](https://www.youtube.com/user/bascurtiz)：為 UVR5 與 UVR6 設計官方標誌、圖示、橫幅與啟動畫面。
    - [tsurumeso](https://github.com/tsurumeso)：開發原始 VR Architecture 程式碼。
    - [Kuielab & Woosung Choi](https://github.com/kuielab)：開發原始 MDX-Net AI 程式碼。
    - [Adefossez & Demucs](https://github.com/facebookresearch/demucs)：開發原始 Demucs AI 程式碼。
    - [KimberleyJSN](https://github.com/KimberleyJensen)：提供建議並協助實作 MDX-Net 與 Demucs 的訓練腳本，非常感謝！
    - [Hv](https://github.com/NaJeongMo/Colab-for-MDX_B)：協助在 MDX-Net AI 程式碼中實作分段（chunks）處理，非常感謝！

<details>
  <summary>神經網路與研究論文</summary>

UVR6 支援執行以下神經網路架構，感謝所有原作者。

- [vocal-remover (VR Architecture)](https://github.com/tsurumeso/vocal-remover): tsurumeso
- [KUIELab MDX-Net](https://github.com/kuielab/mdx-net): KUIELab and Woosung Choi
- [Demucs](https://github.com/facebookresearch/demucs): Alexandre Defossez and Meta Platforms, Inc.
- [Music Source Separation Training](https://github.com/ZFTurbo/Music-Source-Separation-Training): Roman Solovyev (ZFTurbo) — MDX23C、Roformer、SCNet 與 Bandit 的訓練與參考程式碼。
- [BS-RoFormer and Mel-Band RoFormer](https://github.com/lucidrains/BS-RoFormer): Phil Wang (lucidrains)，依 ByteDance 論文實作。
- [DeFormer](https://github.com/facebookresearch/DeFormer): Or Tal and Yossi Adi (Meta) — UVR6 以自有程式碼執行 DeFormer 模型。
- [SCNet](https://github.com/starrytong/SCNet): Weinan Tong (starrytong) 與共同作者
- [Bandit](https://github.com/kwatcharasupat/bandit): Karn N. Watcharasupat
- [Bandit v2](https://github.com/kwatcharasupat/bandit-v2): Karn N. Watcharasupat, Chih-Wei Wu and Iroro Orife
- [Dynamic Band Splitting (DBS-BSRNN)](https://github.com/JusperLee/Dynamic-Band-Splitting): Kai Li (JusperLee)
- [SubRoformer](https://github.com/ArchiMickey/SubRoformer): ArchiMickey
- [Music source separation (ViT Mel RoFormer reference)](https://github.com/qiuqiangkong/music_source_separation): Qiuqiang Kong
- [Apollo](https://github.com/JusperLee/Apollo): Kai Li (JusperLee)
- [MedleyVox](https://github.com/jeonchangbin49/MedleyVox): Chang-Bin Jeon 與共同作者
- [AudioSR](https://github.com/haoheliu/versatile_audio_super_resolution): Haohe Liu 與共同作者
- [UniverSR](https://github.com/woongzip1/UniverSR): Woongjib Choi 與共同作者
- [Historical recordings denoiser](https://github.com/eloimoliner/bwe_historical_recordings): Eloi Moliner and Vesa Välimäki
- [Matchering](https://github.com/sergree/matchering): Sergree
- [MuScriptor](https://github.com/muscriptor/muscriptor): Simon Rouard, Michael Krause, Axel Roebel, Carl-Johann Simon-Gabriel and Alexandre Defossez

</details>

<details>
  <summary>模型作者</summary>

下載中心提供來自以下作者的模型，感謝你們無私分享作品。

- [ZFTurbo](https://github.com/ZFTurbo/Music-Source-Separation-Training)：MDX23C、SCNet 與 BS-Polarformer 模型、MVSep，以及許多新架構所依循的訓練程式碼。
- viperx：BS-Roformer 與 Mel-Band Roformer 人聲模型。
- [Kimberley Jensen](https://huggingface.co/KimberleyJSN/melbandroformer)：Kim Vocal 1 與 2、Kim Inst 與 MelBand Roformer Kim。
- [unwa](https://huggingface.co/pcunwa)：BS-Roformer 與 Mel-Band Roformer 模型。
- [Gabox](https://huggingface.co/GaboxR67/MelBandRoformers)：Mel-Band Roformer 模型。
- jarredou：與 aufr33 合作的 DrumSep，以及 BigShifts 方法。
- becruily：Mel-Band Roformer Deux。
- Lew：Apollo Universal 與 Vocal Enhancer 模型。
- [JusperLee](https://github.com/JusperLee/Apollo)：Apollo MP3 修復模型。
- [anvuew](https://huggingface.co/anvuew)：BS-Roformer 卡拉 OK 與去殘響（dereverb）模型。
- [gilliaan](https://huggingface.co/gilliaan/Stereoize-Models)：SpatialFormer 架構與其模型，以及 Duality 和 Stereoize 模型。
- wesleyr36：幻象中置（phantom centre）與相似度（similarity）模型。
- [Lambda001](https://huggingface.co/Lambda001/BandSplitPolarFormers)：BS-Polarformer 獨唱人聲模型。
- [XLANCE Lab](https://huggingface.co/chenxie95/xlance-msr-ckpt)：xlance MSR 模型。
- [GiantAILab](https://huggingface.co/GiantAILab/YingMusic-SVC)：BS-Roformer Karaoke 3 Stem。
- FoxJoy：去回音（de-echo）、去殘響（de-reverb）與降噪（denoise）模型。
- drypaint：VR6 貝斯與女高音模型。
- aname：SCNet Huge 4 Stem。
- [Cyru5](https://huggingface.co/Cyru5/MedleyVox)：MedleyVox 人聲權重。
- [pitbulldale305](https://huggingface.co/pitbulldale305/pitbull_UniverSR_EDM_epoch206)：專為 EDM 訓練的 UniverSR 檢查點。

</details>

## 有遺漏致謝嗎？

UVR 建構在許多人的心血之上，我希望每位貢獻者都能獲得應有的署名。如果 UVR 中的任何模型、功能或方法遺漏了致謝，或是資訊有誤，請通知我！

請發送 Pull Request，將名稱新增至上方的 [致謝（Credits）](#致謝) 區塊並附上相關連結，說明其用途與來源，我便會將其加入此處與 UVR 程式內的致謝名單中。

## 參與貢獻

- 歡迎任何對持續開發 **Ultimate Vocal Remover** 有興趣的夥伴發送 Pull Request，我們將會進行審閱。
- 本專案 100% 開源且免費，任何人皆可依需求自由使用與修改。
- 我們僅負責維護 **Ultimate Vocal Remover** 應用程式本身的開發與支援；社群提供的模型則由各模型原作者負責支援。

## 開發歷程

促成 UVR6 誕生的開發進度更新紀錄位於 [Issue 2399](https://github.com/Anjok07/ultimatevocalremovergui/issues/2399)。

## 參考文獻

- [1] Takahashi et al., "Multi-scale Multi-band DenseNets for Audio Source Separation", https://arxiv.org/pdf/1706.09588.pdf
