# PianoTranscription（ピアノ採譜）

Windows 10 / 11 (64bit) 向けのローカル実行型アプリです。ピアノ音声を MIDI に採譜し、右手／左手の分離やピアノロールでの簡易編集が行えます。

## ダウンロード

最新のインストーラーは [Releases](https://github.com/N3eMe/PianoTranscription/releases/latest) からダウンロードしてください。

- 未署名アプリのため、初回起動時に Windows SmartScreen の警告が出ることがあります。添付の `.sha256.txt` でハッシュを確認したうえで、「詳細情報 → 実行」を選んでください。

## 主な機能

- **音声 → MIDI 変換（ローカル処理）**：WAV / MP3 / FLAC / OGG / M4A / AAC / MP4 に対応
- **右手／左手の分離**：固定分割・自動推定・分離なし・1トラック版同時出力・ペダル（CC64）振り分け
- **簡易 MIDI 編集**：GPU 描画対応ピアノロール（追加・削除・移動・長さ変更・Undo/Redo・Space 再生・別名保存）
- **UI**：日本語 / 英語、ライト / ダークテーマ対応

## 動作環境・通信について

- **OS**：Windows 10 / 11 (64bit)
- **GPU**：CUDA 13.0 対応 NVIDIA GPU（RTX 20 系以降）で高速処理。非対応環境では自動で CPU に切り替わります。
- **プライバシー**：音声ファイルや変換結果が外部サーバーに送信されることはありません。
- **初回通信**：初回採譜時のみ、AI モデル（約 172 MB）を Zenodo から自動ダウンロードします。

## 不具合報告・要望

[Issues](https://github.com/N3eMe/PianoTranscription/issues) からお知らせください。

## ライセンス・帰属表示

本リポジトリは Windows インストーラーの配布用です。アプリ本体のソースコードは非公開です。

利用しているサードパーティ製コンポーネントのライセンス全文は、インストール先の `license\` フォルダおよびアプリ内「設定 → このアプリについて → OSS・ライセンス情報」から確認できます。

- **FFmpeg (LGPLv2.1+)**  
  This software uses code of [FFmpeg](https://ffmpeg.org) licensed under the [LGPLv2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) and its source can be downloaded [here](https://github.com/N3eMe/PianoTranscription/releases/download/v1.2.0/n8.1.4.tar.gz).
- **Qt 6 / PySide6 / Shiboken6 (LGPL-3.0-only)**  
  動的リンク構成（PyInstaller `--onedir`）。公式ソース：[download.qt.io](https://download.qt.io/official_releases/qt/)
- **採譜 AI モデル (CC BY 4.0)**  
  Qiuqiang Kong et al., *High-resolution Piano Transcription with Pedals by Regressing Onsets and Offsets Times* (2020) — [Zenodo](https://zenodo.org/records/4034264) (DOI: `10.5281/zenodo.4034264`) / Reference: [bytedance/piano_transcription](https://github.com/bytedance/piano_transcription) (Apache 2.0)  
  ※ 学習データ [MAESTRO](https://magenta.withgoogle.com/datasets/maestro) は CC BY-NC-SA 4.0 です。
