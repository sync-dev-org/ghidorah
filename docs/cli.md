# Windows の command line

`ghidorah.exe` は、YAML の設定 file から mixer を作り、音を流します。利用者は exe と同じ directory に、配布物の `ghidorah-<major>.dll` を置きます。`<major>` は [C ABI の major](install.md) です。Linux の配布物は library と header を含みます。

```text
ghidorah version
ghidorah devices
ghidorah check mixer.yaml
ghidorah run mixer.yaml --interval-ms 1000
```

`version`、`--version`、引数を付けない起動は、library の build version を表示します。`--help` は command の使い方を表示します。

`devices` は、Windows の録音と再生の device の名前、ch の数、sample rate を表示します。利用者は、設定に使う device の名前を一覧から完全一致で選びます。一覧は、Windows に登録された形式と device が受け付ける形式、両者の不一致、取得時のエラーも示します。形式が食い違う時は、一覧が Windows の endpoint を作り直す案内を示します。

`check` は、YAML の欄、値、参照、音の形式、bus の輪、出口の ch の重なりを検査します。この command は音声 device と network の port を開かず、音を流しません。検査の成功は、device の実際の ch 数との整合、exclusive mode での open、指定した port への bind を保証しません。

`run` は、起動時に読み込んだ構成で mixer を開始し、Ctrl+C または停止 signal まで動かします。plugin の失敗、device の停止、network の出口の送信の失敗など、音の処理が続く失敗は、理由を標準エラーに示して動き続けます。plugin の失敗の理由は、`CLAP insert bus="main" name="effect": ` のように、strip または bus の名前と insert の名前で始まります。音の処理が止まった時は、理由を示して終了 code 1 で終わります。`--interval-ms` は正の整数を受け、統計と level の表示の間隔を ms で指定します。既定の間隔は 1000 ms です。利用者が動いている構成を操作する時は、[library](mixer.md) または [遠隔の制御の application](control.md) を使います。

### 起動時に CLAP の model を用意する

`run` は構成を一度読み、最初の mixer を作る前に、[標準の場所と `CLAP_PATH`](mixer.md#clap-の-model-を用意する) で見つけた全ての `.clap` と構成が path で指す file を読み込みます。insert が一つも無い構成も対象です。plugin が足りない model を取る間、`run` は起動を待ちます。利用者は Ctrl+C で待ちをやめて終了できます。

`run` は読み込む直前に file の path を、転送中は model の名前と受信した byte 数を標準エラーに出します。統計は標準出力で読めます。読み込めない file は理由を示して飛ばします。model を用意できない時は、理由を示し、残りを試してから起動を続けます。必要な model が無くて構成中の plugin が初期化に失敗した時は、mixer の生成が失敗します。`check`、`devices`、version と help は model を用意しません。

## YAML の例

`check` は CLAP の plugin を読み込みません。plugin の file と id の有無、入出力の ch 数は `run` と構成の変更で確かめます。`run` は program の main thread の loop で plugin の callback、timer、POSIX の file descriptor の通知を処理します。

利用者は次の設定を `mixer.yaml` に保存し、`ghidorah check mixer.yaml` で検査できます。`ghidorah run mixer.yaml` は、network の port の受ける側から音を受け、strip、send、bus を通して同じ port の出す側へ送ります。受ける UDP port の 0 は、空いている番号を OS に選ばせる指定です。

```yaml
mixer: {sample_rate: 48000}
clock: os
ports:
  peer:
    kind: network
    input: {address: 127.0.0.1, port: 0, channels: 2}
    output: {address: 127.0.0.1, port: 7001, channels: 2}
strips:
  voice:
    input: peer
    channels: 2
    layout: stereo
    eq: {high_pass: {enabled: true, frequency_hz: 80}}
    dynamics: {limiter: {enabled: true, ceiling_dbfs: -1, release_ms: 50}}
buses:
  main: {channels: 2, layout: stereo, output: peer, output_channels: [0, 1]}
sends:
  voice_to_main: {from: {strip: voice}, to: main}
```

native の parser は、省略した sample の形式、buffer、EQ、dynamics と delay_ms の設定を既定で埋めます。insert は CLAP だけを受け付け、名前を省くと `clap`、`clap-2` のように決めます。[mixer の説明](mixer.md) は、`defaults`、device、clock、ch の対応と、受け付ける欄を説明します。parser は、未知の欄や値を拒否し、理由に対象の欄名を示します。

## 運転中の表示

起動した mixer は、network の受ける側について `running input="peer" port=番号` を表示します。この番号は実際に bind した port です。YAML に宣言した `port: 0` は構成の値として残ります。

exe は、宣言した port の存在する各向きについて、`input` または `output` から始まる `key=value` の行を表示します。`name` は port の名前、`missing_frames` と `late_packets` は前の表示の後からの増分、`jitter_margin_ms` は揺れを吸収できる幅です。未使用の宣言も一覧に含まれます。`device_unavailable` と `clock_device_unavailable` は停止中に 1 となり、同じ接頭辞の `_name` と `_reason` が名前と理由を示します。network の出口が音を送れない間も `device_unavailable` が 1 となり、`device_name` が port の名前、`device_reason` が送信の失敗の理由を示します。

録音 device が渡さなかった音の量は、`capture_missing_frames` と `capture_missing_ms` が前の表示からの増分を、`total_capture_missing_frames` と `total_capture_missing_ms` が累計を示します。入口の buffer 以下の欠けは、mixer が同じ長さの 0 で埋めて後続の録音位置を保ちます。[mixer の統計と device の復帰](mixer.md#meter統計device-の復帰)

exe の `level` の行は、`kind` (`strip`、`send`、`bus`、`output`、`player`)、名前、ch を示します。`peak_dbfs`、`rms_dbfs`、`samples`、`exceeded_samples` は、前の表示の後に記録した音についての値です。`total_exceeded_samples` は運転開始からの累計です。無音の peak と RMS は `-inf` で、`samples == 0` は前の読みから音を記録していない事を示します。

mixer は、device が止まっても他の音を処理し、同じ名前と mode の device の復帰を試みます。clock の device が止まった間は、mixer は network の出口へ block を送りません。network の出口が音を送れない時は、送れなかった音だけを捨てて送信を試み続けます。利用者は表示された停止の理由を確認できます。

Recorder の port を宣言しただけでは録り始めません。録り始めと停止は、[遠隔の制御の application](control.md#recorder-の操作)、C ABI / C++ または Python から行います。exe の `run` は録音操作の入口を持ちません。
