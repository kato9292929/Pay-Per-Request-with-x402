# Pay-Per-Request with x402

x402プロトコルを使用したAPIリクエストごとの課金システムです。Messari AIスキルを統合し、暗号資産・ブロックチェーンデータへのリアルタイムアクセスを提供します。

## 概要

このリポジトリは、[x402プロトコル](https://x402.org)を活用したペイ・パー・リクエスト型のAPI課金基盤です。リクエストごとにマイクロペイメントを処理することで、従来のサブスクリプション型とは異なる柔軟な課金モデルを実現します。

Messari AIスキルにより、以下のデータへのアクセスが可能です：
- 34,000以上の暗号資産のマーケットデータ
- DeFiプロトコルのTVL・流動性情報
- トークンアンロックスケジュール
- ファンドレイジングラウンド・投資家情報
- ソーシャルセンチメント・トレンド分析

## インストール

### Messari AIスキルのインストール

```bash
npx skills add messari/skills
```

### 支払いコネクタのセットアップ（x402）

```bash
npx @coinbase/payments-mcp --client claude-code --auto-config
```

セットアップ後、AIクライアントを再起動してウォレットにBase USDCを入金してください（リクエストあたり数分の1セント）。

### APIキーを使用する場合

Messari APIキーを取得し、環境変数に設定します：

```bash
export MESSARI_API_KEY=your_api_key_here
```

## 使い方

Messariスキルは、暗号資産に関する質問を自動的に検出して活用します。明示的に指定しなくても、以下のような質問に対してリアルタイムデータを取得します：

- 「ビットコインの現在価格は？」
- 「今月のトークンアンロックは？」
- 「TVL上位のDeFiプロトコルは？」
- 「最新のa16z暗号資産投資は？」
- 「イーサリアムの最新ニュースは？」

## インストールされたファイル

```
.agents/skills/messari/     # Messariスキル本体（42エージェント）
.claude/skills/messari      # Claude Code用シムリンク
skills-lock.json            # スキルバージョン管理
```

## 対応サービス

| サービス | 説明 | 認証 |
|---|---|---|
| AI | 暗号資産に関する総合的な質問・リサーチ | APIキー, x402 |
| Metrics | 価格・出来高・時価総額・ROI | APIキー, x402 |
| Signal | ソーシャルセンチメント・マインドシェア | APIキー, x402 |
| News | 最新ニュース・ヘッドライン | APIキー, x402 |
| Research | アナリストレポート・セクター分析 | APIキーのみ |
| Token Unlocks | トークンアンロックスケジュール | APIキー, x402 |
| Fundraising | 資金調達ラウンド・投資家情報 | APIキー, x402 |
| Networks | L1/L2ネットワーク活動量 | APIキー, x402 |
| Protocols | DeFiプロトコルデータ | APIキーのみ |

## 関連リンク

- [Messari API ドキュメント](https://docs.messari.io)
- [x402 プロトコル](https://x402.org)
- [Messari](https://messari.io)
