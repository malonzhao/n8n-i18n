# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | **日本語** | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

エディター UI がさらに 12 言語に対応した [n8n](https://github.com/n8n-io/n8n) のコンテナイメージです。各イメージは n8n 公式安定版のソースコードからビルドされるため、同じバージョンの公式イメージとまったく同じように動作します。

> [!NOTE]
> これは非公式のコミュニティプロジェクトです。n8n GmbH とは一切関係がなく、同社の承認も受けていません。UI の翻訳はすべて大規模言語モデルによる機械翻訳で生成されており、ネイティブスピーカーによる確認を経ていないため、不正確な表現が含まれる場合があります。この README の翻訳も機械生成です。内容に相違がある場合は英語版が優先されます。

## 対応言語

| 言語 | コード |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> 言語は [Ethnologue](https://www.ethnologue.com/) による世界の総話者数（母語話者と第二言語話者の合計）の多い順に並べています。ページ上部の言語リンクも同じ順序です。

英語（`en`）は n8n に組み込まれており、引き続き既定の言語です。

## イメージの使い方

`N8N_DEFAULT_LOCALE` に言語コードを指定して n8n を起動します。

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=ja \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

その後 <http://localhost:5678> を開きます。Docker Compose では同じイメージと変数を設定します。

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=ja
```

- `N8N_DEFAULT_LOCALE` を設定しない場合、または上の表にないコードを指定した場合、エディターは英語で表示されます。
- ポート、実行ユーザー、エントリーポイント、データディレクトリは公式イメージと同じです。既存のデプロイを切り替えるには、公式イメージ名を `ghcr.io/malonzhao/n8n-i18n` に置き換え、その他の設定はそのままにします。アップストリームのすべてのバージョンがここで公開されるわけではないため、[Releases](https://github.com/malonzhao/n8n-i18n/releases) ページに掲載されているバージョンタグを選んでください。
- 翻訳の対象はエディター UI です。ノードやパラメーターの説明など、ノード定義に由来するテキストは英語のままです。

## イメージタグ

| タグ | 意味 |
| --- | --- |
| `X.Y.Z` | n8n のリリース `n8n@X.Y.Z`。タグはアップストリームのバージョンから `n8n@` 接頭辞を除いたものです。 |
| `latest` | このリポジトリが公開した最新のアップストリーム安定版。 |

- 各タグで `linux/amd64` と `linux/arm64` のイメージを提供します。
- 公開されるのはアップストリームの安定版のみです。プレリリースや旧バージョン系列は自動ではビルドされません。
- 公開済みのバージョンは [Releases](https://github.com/malonzhao/n8n-i18n/releases) ページで確認できます。本番環境ではバージョンタグを固定し、アップグレードは自分で判断したときにだけ行われるようにしてください。

## 仕組み

GitHub Actions のパイプラインが 6 時間ごとに実行され、4 つのステージを順に進みます。

1. **同期**: n8n の最新安定版を取得し、このリポジトリの `n8n` サブモジュールをそのリリースタグのコミットに移動します。サブモジュールは後続ステージのバージョン基準になります。
2. **翻訳**: そのバージョンの英語 UI メッセージを抽出し、新規または変更されたメッセージだけを各言語に翻訳します。アップストリームで削除されたメッセージは翻訳からも削除されます。結果は `locales/` にコミットされます。
3. **公開**: `n8n@X.Y.Z` のようにアップストリームと同名のタグと、GitHub Release を作成します。
4. **ビルド**: そのバージョンのアップストリームのソースコードをチェックアウトし、i18n overlay を適用します。overlay はエディターに小さな起動スクリプトと言語ローダーを追加し、翻訳を静的ファイルとして同梱します。その後 n8n 全体をコンパイルし、アップストリームの Docker ビルドで両アーキテクチャ向けにパッケージ化します。

最新リリースが公開済みの場合、パイプラインは最初のステージで終了します。実行時には、エディターがサーバー設定から既定の言語を読み取り、起動前に対応する翻訳を読み込みます。

リポジトリ構成:

- `config.json`: 言語、各言語の用語集、翻訳の設定。
- `scripts/`: 翻訳元の生成、翻訳、結果のマージ、overlay の適用を行うスクリプト。
- `overlay/`: overlay がエディターに追加するファイル。
- `locales/` と `state/`: 各言語の翻訳と翻訳状態。
- `n8n/`: サブモジュールとして取り込んだアップストリームの n8n リポジトリ。
- `.github/workflows/`: パイプラインと各ステージ。各ステージは手動でも実行できます。

## ライセンス

n8n は n8n GmbH が開発しています。そのソースコード、したがってそこからビルドされたイメージには、アップストリームのライセンスである [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) と [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md) が適用されます。イメージは公式 n8n イメージと同じ条件で利用してください。「n8n」は n8n GmbH の商標であり、本プロジェクトはアップストリームのソフトウェアを指すためにのみこの名称を使用しています。
