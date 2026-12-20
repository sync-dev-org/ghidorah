# ghidorah

ghidorah は、C、C++、Python の program に組み込んで、音を受け取り、処理し、送り出す library です。strip、bus、send、insert を持つ mixer は clock と sample rate の違いを吸収します。ghidorah は CLAP の plugin を host し、音の大きさを計測できます。Windows と Linux では、C ABI、C++ の header、Python の binding から、独自の UDP protocol で network の音を送受信できます。Windows では、録音と再生の音声 device を mixer で network の音の流れにつなげます。Player は音の file を mixer に流し、試験の音の発生器は mixer に試験の音を渡します。Recorder は mixer の音を file に録ります。開発者は必要な部品を選んで組み込めます。network の音を送り受けする部品だけが要る場合は `ghidorah-protocol` を使えます。Windows の exe と遠隔の制御の application `ghidorah-control` は、この library を使う application です。

利用者は、外の接続を名前付きの port として宣言し、`input` と `output` の一方または両方を設定します。YAML と組み立ての API は同じ構成を表し、動いている mixer の完全な構成を読み出して書き戻せます。遠隔の制御の application は、REST、WebSocket とブラウザの簡易 UI を提供します。

利用者は [GitHub Release](https://github.com/sync-dev-org/ghidorah/releases) から配布物を取得できます。[install](docs/install.md) は、OS ごとの library、exe、wheel の入れ方を説明します。

protocol の送受信だけを組み込む利用者は、Windows または Linux の `ghidorah-protocol` の archive (C ABI と C++ の header)、または Python の `ghidorah-protocol` の wheel 一つを使えます。Python では `import ghidorah_protocol` で使います。mixer を Python から使う時は、同じ Release の `ghidorah-protocol` と `ghidorah` の wheel を一緒に install してください。

Windows の zip の exe と DLL、および `ghidorah` と `ghidorah-protocol` の wheel の native module は、Visual C++ の再頒布 package (x64) 14.44 以上を必要とします。最低の version は、build に使う Visual Studio 2022 17.14 の MSVC 14.44 の toolset に合わせています。利用者は [Microsoft が配る最新の対応 version](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) を入れてください。再頒布 package が無いと、exe の起動や `import ghidorah` が DLL の不足で止まります。[Windows の前提](docs/install.md#windows-の前提) に従って再頒布 package を入れると解消できます。

## 文書

- [概要](docs/index.md)
- [配布物と install](docs/install.md)
- [Windows の command line](docs/cli.md)
- [YAML、C と C++ の mixer](docs/mixer.md)
- [Python から使う](docs/python.md)
- [ブラウザ、REST と WebSocket](docs/control.md)

## License

[MIT License](LICENSE)
