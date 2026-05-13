# AI英会話練習アプリ

Claude APIを使った英会話練習Webアプリです。

## 機能

- 初級・中級・上級の3レベル対応
- AIが英語で返事＋日本語解説
- 添削モードで文法ミスを指摘
- APIキーはブラウザのlocalStorageに保存（外部送信なし）

## 使い方

1. `index.html` をブラウザで開く
2. [console.anthropic.com](https://console.anthropic.com) でAPIキーを取得
3. アプリにAPIキーを入力
4. 英語で話しかけるだけ！

## 技術スタック

- HTML / CSS / JavaScript（サーバー不要・シングルファイル）
- [Claude API](https://www.anthropic.com/) (claude-haiku-4-5)
