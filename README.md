# タロットカード画像

タロットカード全78枚の正位置・逆位置PNGを、ChatGPTなどのLLMやTarot MCP、その他のプログラムから個別に参照できるようにする静的サイトです。[一覧ページ](./index.html)では、カード名とカードIDを確認し、各画像をクリックして元のPNGを開けます。

## GitHub Pagesでの公開方法

1. このリポジトリのファイルを `main` ブランチにコミットし、GitHubにプッシュします。
2. リポジトリの **Settings → Pages → Build and deployment** で、**Source** に **Deploy from a branch** を選びます。
3. **Branch** を `main`、フォルダーを `/(root)` に設定して保存します。
4. デプロイ完了後、Pages設定に表示されるHTTPS URLを開きます。

`.nojekyll` により、保存済みのHTML、CSS、JSON、PNG、XMLがそのまま配信されます。追加のビルドや依存関係のインストールは不要です。[GitHub Pagesの公開元の設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 画像URLの構成

既定のドメインを使う場合、このリポジトリの公開URLは `https://kitsune363.github.io/tarot-card-images/` になります。各画像のURLはサイトのURLに以下の相対パスを加えたものです。公開後は認証なしで個別に取得できます。

| リソース | サイトルートからの相対パス | 太陽（`major_19`）の例 |
| --- | --- | --- |
| 正位置 | `images/upright/{card_id}.png` | `images/upright/major_19.png` |
| 逆位置 | `images/reversed/{card_id}.png` | `images/reversed/major_19.png` |
| マニフェスト | `manifest.json` | `manifest.json` |

## manifest.jsonの仕様

[`manifest.json`](./manifest.json)はUTF-8のJSONです。トップレベルの `cards` 配列に1カードにつき1項目が入り、計78項目あります。

| キー | 内容 |
| --- | --- |
| `card_id` | 既存ファイル名の拡張子を除いた一意のID。例は `major_19` と `cups_ace`。 |
| `name` / `name_ja` | 英語名 / 日本語名。 |
| `arcana` | 大アルカナは `major`、小アルカナは `minor`。 |
| `suit` | 小アルカナのみ。値は `wands`、`cups`、`swords`、`pentacles` のいずれか。 |
| `images.upright` / `images.reversed` | 正位置 / 逆位置のPNGパス。どちらも `manifest.json` のURLを基準とする相対パス。 |

## 外部プログラムからの参照

`manifest.json` を取得し、`card_id` と向きで画像パスを選びます。相対パスをマニフェストのURLで解決して得られるHTTPS URLを、画像を利用するLLMやTarot MCPに渡すか、直接取得します。

```js
const manifestUrl = "https://kitsune363.github.io/tarot-card-images/manifest.json";
const response = await fetch(manifestUrl);
if (!response.ok) {
  throw new Error(`Manifest request failed (${response.status})`);
}

const { cards } = await response.json();
const card = cards.find(({ card_id }) => card_id === "major_19");
const imageUrl = new URL(card.images.reversed, response.url).href;
console.log(imageUrl);
```

既定のドメインで公開した場合、上の例は `https://kitsune363.github.io/tarot-card-images/images/reversed/major_19.png` を返します。

## Google Search Consoleへの登録

[`sitemap.xml`](./sitemap.xml) には、一覧ページに掲載している正位置78枚・逆位置78枚の画像URLが含まれます。

1. [Google Search Console](https://search.google.com/search-console/about?hl=ja) にログインし、「プロパティを追加」で「URL プレフィックス」を選びます。末尾のスラッシュまで含めて `https://kitsune363.github.io/tarot-card-images/` を入力します。[プロパティの追加手順](https://support.google.com/webmasters/answer/34592?hl=ja)
2. 所有権の確認方法として「HTML ファイル」を選び、指定された確認用ファイルをリポジトリのルートに配置して公開します。公開先でファイルを開けることを確かめ、Search Consoleで「確認」を押します。確認用ファイルは確認後も残します。[所有権の確認手順](https://support.google.com/webmasters/answer/9008080?hl=ja)
3. GitHub Pagesで `https://kitsune363.github.io/tarot-card-images/sitemap.xml` を開けることを確認します。Search Consoleの「サイトマップ」で「新しいサイトマップの追加」に `sitemap.xml` を入力して送信し、ステータスが「成功」になったことを確認します。[サイトマップの送信手順](https://support.google.com/webmasters/answer/7451001?hl=ja)
