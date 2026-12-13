# ghidorah

ghidorah は、Windows の音声 device と network の音の流れをつなぐための音声 tool です。

## mixer と公開する口

利用者は Windows と Linux の C ABI、C++ の header、Python から、独自の UDP protocol で音を送受信し、strip、bus、send、insert を持つ mixer を使えます。Windows の mixer は録音と再生の音声 device も使います。Linux の音声 device は対象に含めません。

利用者は、外の接続を名前付きの port とし、input と output の一方または両方を宣言します。YAML と型を持つ API は同じ構成を表します。Recorder の出口は、bus と strip の三つの位置の音を、時刻を揃えた ch ごとの mono float32 WAV に録ります。program は、受理済みの完全な構成を読み出し、編集して反映し、YAML に保存できます。native は、作り直しを要する変更を、呼び手が許した時だけ作り直します。

Windows の exe は、YAML の mixer を動かし、port の向きごとに前の表示の後の統計の増分を示し、音の大きさも表示します。exe の check は音声 device と network の port を開かずに構成を検査します。遠隔の制御の application ghidorah-control は、REST と WebSocket、ブラウザの簡易 UI を提供します。利用者は同じ Release の ghidorah-protocol、ghidorah、ghidorah-control の三つの wheel を同じ Python の環境に入れて使えます。

## 使い始める

[install](install.md) で配布物の取得方法を確認できます。[C と C++ から mixer を使う](mixer.md) で mixer を組み立て、[Python から使う](python.md) の例で音声を送受信できます。[Windows の command line](cli.md) は exe の使い方を説明します。
[ブラウザと program から mixer を操作する](control.md) は、遠隔の制御の application の起動、REST、WebSocket と insert の操作を説明します。

## License

ghidorah の C++ の library、exe、Python の wheel と、遠隔の制御の application は、[MIT License](https://github.com/sync-dev-org/ghidorah/blob/main/LICENSE) で配ります。

配布物には、次の第三者の物が入ります。

- yaml-cpp (MIT License): mixer の C++ の library、exe、Python の wheel
- CLAP SDK (MIT License): mixer の C++ の library、exe、Python の wheel
- ghidorah-io (MIT License): Windows の C++ の library と exe、Python の wheel。音声 device を開く共有 library で、`ghidorah-io-<abi>.dll` として入ります
- nanobind (BSD-3-Clause): Python の wheel

wheel に同梱する license の文書は、install 先の `ghidorah-<version>.dist-info/licenses/` と `ghidorah_protocol-<version>.dist-info/licenses/` にあります。Windows と Linux の archive では `licenses/` にあります。
protocol の wheel は `LICENSE` と `nanobind.txt` だけを持ちます。遠隔の制御の application の MIT License の文書は、`ghidorah_control-<version>.dist-info/licenses/LICENSE` にあります。

| 文書 | 対象 |
|---|---|
| `LICENSE` | ghidorah |
| `yaml-cpp.txt` | yaml-cpp |
| `clap.txt` | CLAP SDK |
| `ghidorah-io.txt` | ghidorah-io |
| `nanobind.txt` | nanobind |

再配布する際も、該当する著作権表示と license の文書を含めてください。
