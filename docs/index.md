# ghidorah

ghidorah は、Windows の音声 device と network の音の流れをつなぐための音声 tool です。

## mixer と公開 API

利用者は Windows と Linux の C ABI、C++ の header、Python から、独自の UDP protocol で音を送受信し、strip、bus、send、insert を持つ mixer を使えます。Windows の mixer は録音と再生の音声 device も使います。Linux の音声 device は対象に含めません。

利用者は、外の接続を名前付きの port とし、input と output の一方または両方を宣言します。YAML と型を持つ API は同じ構成を表します。Recorder の出口は、bus と strip の三つの位置の音を、時刻を揃えた ch ごとの mono float32 WAV に録ります。program は、受理済みの完全な構成を読み出し、編集して反映し、YAML に保存できます。native は、作り直しを要する変更を、呼び手が許した時だけ作り直します。

Windows の exe は、YAML の mixer を動かし、port の向きごとに前の表示の後の統計の増分を示し、音の大きさも表示します。exe の check は音声 device と network の port を開かずに構成を検査します。遠隔の制御の application ghidorah-control は、REST と WebSocket、ブラウザの簡易 UI を提供します。利用者は同じ Release の ghidorah-protocol、ghidorah、ghidorah-control の三つの wheel を同じ Python の環境に入れて使えます。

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
