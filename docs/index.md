# ghidorah

ghidorah は、C、C++、Python の program に組み込んで、音を受け取り、処理し、送り出す library です。strip、bus、send、insert を持つ mixer は clock と sample rate の違いを吸収します。ghidorah は CLAP の plugin を host し、音の大きさを計測できます。Windows と Linux では、C ABI、C++ の header、Python の binding から、独自の UDP protocol で network の音を送受信できます。Windows では、録音と再生の音声 device を mixer で network の音の流れにつなげます。Player は音の file を mixer に流し、試験の音の発生器は mixer に試験の音を渡します。Recorder は mixer の音を file に録ります。開発者は必要な部品を選んで組み込めます。network の音を送り受けする部品だけが要る場合は `ghidorah-protocol` を使えます。Windows の exe と遠隔の制御の application `ghidorah-control` は、この library を使う application です。

## mixer と公開 API

開発者は、Windows と Linux で C ABI、C++ の header、Python の binding から mixer を組み立てられます。録音と再生の音声 device に対応する OS は Windows です。

開発者は、外の接続に port の名前を付け、`input` と `output` の一方または両方を宣言します。YAML と型を持つ API は同じ構成を表します。Recorder は、bus の音と strip の三つの位置の音を、時刻を揃えて ch ごとの mono float32 WAV に録ります。開発者は、mixer が受け付けた完全な構成を program から読み出し、編集して反映し、YAML に保存できます。ghidorah は、構成の変更に mixer の作り直しが必要な時、呼び手が許した場合にだけ mixer を作り直します。

Windows の exe は、YAML の設定から mixer を動かし、port の向きごとに前の表示からの統計の増分を示します。exe は音の大きさも表示します。exe の `check` は音声 device と network の port を開かずに構成を検査します。遠隔の制御の application `ghidorah-control` は、REST、WebSocket とブラウザの簡易 UI を提供します。利用者は、同じ Release の `ghidorah-protocol`、`ghidorah`、`ghidorah-control` の三つの wheel を同じ Python の環境に入れて、この application を使えます。

## 使い始める

[install](install.md) で配布物の取得方法を確認できます。[C と C++ から mixer を使う](mixer.md) で mixer を組み立て、[Python から使う](python.md) の例で音声を送受信できます。[Windows の command line](cli.md) は exe の使い方を説明します。
[ブラウザと program から mixer を操作する](control.md) は、遠隔の制御の application の起動、REST、WebSocket と insert の操作を説明します。

## License

ghidorah の C++ の library、exe、Python の wheel と、遠隔の制御の application は、[MIT License](https://github.com/sync-dev-org/ghidorah/blob/main/LICENSE) で配ります。

ghidorah は、配布物に含める第三者の library と SDK を次の license の下で使います。

| library または SDK | license | 含める配布物 | license の文書 |
|---|---|---|---|
| Highway | BSD-3-Clause | `ghidorah` と `ghidorah-protocol` の Windows と Linux の archive と wheel | `highway.txt` |
| yaml-cpp | MIT License | `ghidorah` の archive と wheel | `yaml-cpp.txt` |
| CLAP SDK | MIT License | `ghidorah` の archive と wheel | `clap.txt` |
| ghidorah-io | MIT License | Windows の `ghidorah` の archive と wheel に `ghidorah-io-<abi>.dll` として入ります | `ghidorah-io.txt` |
| nanobind | BSD-3-Clause | `ghidorah` と `ghidorah-protocol` の wheel | `nanobind.txt` |

`ghidorah` と `ghidorah-protocol` の各配布物には、ghidorah の `LICENSE` と第三者の license の文書が入ります。各配布物の文書と置き場所は [install の一覧](install.md#license-の文書) で確認できます。遠隔の制御の application の MIT License の文書は、`ghidorah_control-<version>.dist-info/licenses/LICENSE` にあります。

再配布する際も、該当する著作権表示と license の文書を含めてください。
