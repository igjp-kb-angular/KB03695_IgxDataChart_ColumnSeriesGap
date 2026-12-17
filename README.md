# IgxDataChart 縦棒グラフの棒の太さを調整する

IgxDataChart の縦棒グラフ (`igx-column-series`) で、棒の太さを調整するサンプルです。
縦棒グラフには、棒の太さを直接指定するプロパティはありません。
X 軸 (`igx-category-x-axis`) の `gap` プロパティで、棒と棒の間隔を調整して、間接的に棒の太さを変えます。
`gap` は 0 から 1 の範囲で指定します。0 なら棒と棒の間に隙間がなく、1 なら隙間が棒の幅と等しくなります。
このサンプルでは、`gap` が 0 と 1 の 2 つのグラフを並べて表示します。

詳しい解説は、KB 記事「[IgxDataChart 縦棒グラフの棒の太さを調整する](https://kb.jp.infragistics.com/?p=3695)」を参照してください。

## ポイント

- [src/app/home/home.html](src/app/home/home.html): `igx-category-x-axis` の `gap` を `0` と `1` にした 2 つの `igx-data-chart` を配置しています。それぞれに 2 系列の `igx-column-series` を表示します。
- [src/app/home/home.ts](src/app/home/home.ts): 国ごとの人口のデータを用意しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
