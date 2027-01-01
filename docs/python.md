# Python から mixer と音声の流れを使う

package `ghidorah` は、C ABI を包む C++ の header による binding を提供します。利用者は Python 3.12 以上で、YAML と型を持つ構成から mixer を作れます。package 自体は command line の入口を持ちません。[遠隔の制御の application](control.md) は別の package です。

protocol の送り手と受け手だけを使う利用者は、`ghidorah-protocol` を入れ、`import ghidorah_protocol` で使えます。`ghidorah` は同じ version の `ghidorah-protocol` に依り、送り手と受け手、設定と統計、返答の結果に使う公開の型を再び公開します。

## network の音を送受信する

次の program は、同じ process の送り手と受け手を localhost でつなぎ、2 ch の音を 3 block 送ります。

```python
import ghidorah_protocol as gd

stream = gd.StreamConfig(48000, 2, sample_format=gd.SampleFormat.FLOAT32, buffer_ms=40)
with gd.Receiver(stream, bind_address="127.0.0.1", port=0) as receiver:
    with gd.Sender(stream, destination="127.0.0.1", port=receiver.port) as sender:
        sender.write([0.25, -0.25] * (3 * sender.block_frames))
        for _ in range(128):
            received = receiver.read(timeout_ms=1000)
            if all(abs(value - (0.25 if index % 2 == 0 else -0.25)) < 0.02
                   for index, value in enumerate(received)):
                break
        else:
            raise RuntimeError("The receiver did not obtain the supplied audio")
        print(len(received), receiver.statistics().received_packets)
print(gd.version())
```

`StreamConfig` は sample rate、ch 数、sample の形式、`buffer_ms`、`max_datagram_bytes` を持ちます。sample の形式は `PCM16`、`PCM24`、`FLOAT32` です。既定は `FLOAT32`、40 ms、1200 byte で、buffer は有限の 20〜1000 ms を受けます。block は各 sample rate の 4 ms に最も近い整数の frame 数で、利用者は `sender.block_frames` と `receiver.block_frames` から読みます。

利用者は、同じ時刻の全 ch の sample を順に並べた float の list を `write` に渡します。`read` は同じ並びで 1 block を返します。上の例は 1152 個の sample を送り、1 回の読みで 384 個を受けます。受け手は、buffer と補間に必要な音が溜まるまで 0 を返し、clock のずれを sample rate の変換で吸収します。受けた値と block の境界は、変換のために送った値と完全には一致しません。

受信中の stream の packet が届き続けても、音として受け付けられない状態が `buffer_ms` より長く続いた時は、次の新しい packet から同じ stream を受け直します。受け手は受け直した音を buffer の長さの遅延になる位置へ置き、それまでの欠けは 0 で埋めて読み出し時刻を保ちます。clock のずれが変わり続ける間や、mixer が入力の読み位置を置き直した後は、実際の出力の遅延が buffer の長さと異なることがあります。sample rate の変換は、その後の遅延や、早着で増えた音の量を buffer の長さへ近づけます。

受け手の `statistics()` は `received_packets`、`missing_packets`、`late_packets`、`sender_sample_rate` を返します。`missing_packets` は確定した欠けた fragment 数、`late_packets` は読み終えた位置や保持範囲の外へ届いて捨てた packet 数です。送り手の `ping(timeout_ms)` は往復の時間を ms で返します。`with` は送り手と受け手を終了時に閉じます。`close()` と `with` の終了は、その後の新しい呼び出しを `RuntimeError` で断り、ほかの thread で進んでいる呼び出しの終わり (`read` と `ping` は `timeout_ms` まで) を待ち、port を空けてから戻ります。

`read(timeout_ms)` が時間切れになった時は、組み込みの `TimeoutError` を継承する `gd.TimeoutError` が発生します。`gd.version()` は library と package の version を返します。

`statistics().format_mismatch` は `FormatMismatchStats` で、宣言と違う音の packet の累計 `packets`、宣言した形式 `expected`、最後に受けた不一致の形式 `received` を持ちます。形式の `StreamFormat` は `sample_rate`、`channels`、`sample_format`、`block_frames` を持ちます。不一致の音は使いません。累計は datagram ごとなので fragment と重複も数え、不正な packet は数えません。不一致を一度も受けていなければ `received` は `None` です。正しい形式の音が来ても履歴を消さず、受け手を作り直すと累計は 0 になります。二つの型は `ghidorah_protocol` と `ghidorah` で同じ物です。

## 返答ごとに送信結果を読む

`Sender.begin_reply()` は、その送り手の中で増え続ける返答の識別子を返します。`write_reply(reply_id, samples)` は、呼び出すたびに返答の音を未送信の音の末尾に足します。`end_reply(reply_id)` は返答を閉じます。返答を開いている間、別の返答の開始や通常の `write()` は `ValueError` になります。空の書き込みは `ValueError`、buffer の空きに収まらない書き込みは `RuntimeError` になります。

```python
import time

import ghidorah_protocol as gd

stream = gd.StreamConfig(24000, 1)
with gd.Receiver(stream, "127.0.0.1", 0) as receiver:
    with gd.Sender(stream, "127.0.0.1", receiver.port) as sender:
        reply_id = sender.begin_reply()
        sender.write_reply(reply_id, [0.25] * sender.block_frames)
        sender.write_reply(reply_id, [0.125] * sender.block_frames)
        sender.end_reply(reply_id)

        deadline = time.monotonic() + 1
        result = sender.reply_result(reply_id)
        while result.last.state is gd.SampleSendState.PENDING and time.monotonic() < deadline:
            time.sleep(0.004)
            result = sender.reply_result(reply_id)
        print(result.first.state, result.first.accepted_ns)
        print(result.last.state, result.last.accepted_ns, result.last_accepted_ns)
```

`reply_result()` は、最初と最後の sample、返答の音を含み OS が受け付けた最後の datagram の時刻 `last_accepted_ns`、読み取り時刻 `observed_ns` を返します。時刻は送り手の単調 clock の ns です。結果の読み取りは送信を進めず、datagram を送っている間にも使えます。最後の sample の結果は `end_reply()` まで `PENDING` です。空の返答や取り消した返答の両端は `has_sample` が `False` になります。

| `SampleSendState` | 値の意味 |
| --- | --- |
| `PENDING` | 送信結果が未確定です。 |
| `ACCEPTED` | OS の UDP 送信関数が datagram を受け付け、`accepted_ns` にその時刻が入ります。受信や再生は別の地点で観測します。 |
| `REJECTED` | 送信されなかった理由が `reason` に入ります。 |

`REJECTED` の理由は `OS_WOULD_BLOCK`（OS の送信 queue に空きがなかった）、`SEND_FAILED`（送信関数の失敗で送れなかった）、`EXPIRED`（buffer の長さより古くなって捨てた）、`CANCELLED`（取り消した）、`SENDER_STOPPED`（結果が出る前に送る thread が止まった）です。一つも datagram を受け付けていなければ `last_accepted_ns` は `None` です。

送り手は最新の返答の結果を次の返答を始めるまで保ちます。新しい返答を始める時に、終了から 10 秒を過ぎた返答の結果を捨てます。捨てた結果と、送り手が発行していない識別子を読むと `ValueError` になります。

`cancel_reply(reply_id)` は最新の返答について、最初の sample を含む datagram を OS が受け付ける前に使えます。`cancelled` が `True` なら、送り手は返答の未送信の音を `discarded_frames` frame 捨て、開いていれば閉じます。取り消した返答の読み取りでは両端に `CANCELLED` が入ります。送信時刻と stream の識別子は続き、待っている音が無い時は 0 を送ります。

```python
# ユーザーが話し始めた時に、稼働中の送り手と最新の識別子を渡す。
def cancel_when_user_speaks(sender: gd.Sender, reply_id: int) -> None:
    cancellation = sender.cancel_reply(reply_id)
    if cancellation.cancelled:
        print(cancellation.discarded_frames, "frames discarded")
    else:
        print("First sample accepted at", cancellation.first.accepted_ns)
```

最初の sample が受け付けられていれば、結果の `cancelled` は `False` になり、送り手は残りの音を送り続けます。最初の datagram が受け付けられず、同じ block の後ろの datagram が受け付けられた場合も、取り消しが捨てるのは queue に残っている音だけです。受け付けられた datagram は OS から取り戻せません。

送る thread が送信の失敗で止まると、送り手は開いている返答を閉じ、その時までに書けた最後の sample を末尾として確定します。受け付けた時刻と既に確定した理由を保ち、まだ結果のない sample は `SENDER_STOPPED` になります。利用者は送り手を閉じるまで、保持の範囲にある結果を読めます。`write()`、`write_reply()`、`ping()` の呼び出しが進めた送信で失敗した時は、その呼び出しがエラーを返し、送り手は動き続けます。

## 型を持つ構成を作る

次の program は、一つの network port に `input` と `output` を宣言します。strip はその受ける側を指し、bus は出す側へ ch を割り当てます。

```python
import ghidorah as gd

eq = gd.EqParameters(48000)
eq.high_pass.enabled = True
eq.high_pass.frequency_hz = 80
config = gd.MixerConfig(
    48000,
    clock=gd.ClockConfig(gd.ClockKind.OS),
    ports=[gd.Port("peer", gd.PortKind.NETWORK,
                   input=gd.NetworkSide("127.0.0.1", 0, 2),
                   output=gd.NetworkSide("127.0.0.1", 7001, 2))],
    strips=[gd.Strip("voice", "peer", 2, layout=gd.AudioFormat.STEREO,
                     eq=eq, dynamics=gd.DynamicsParameters())],
    buses=[gd.Bus("main", 2, "peer", [0, 1], layout=gd.AudioFormat.STEREO)],
    sends=[gd.Send("mix", gd.NodeReference(gd.NodeKind.STRIP, "voice"), "main")],
)
# Parsing and writing a configuration do not open devices or sockets.
recalled = gd.MixerConfig.from_yaml(config.to_yaml())
models = gd.prepare_models(recalled, loading=print, skipped=print, progress=print, failed=print)
if models == gd.ModelResult.CANCELLED:
    raise SystemExit
with gd.Mixer(recalled) as mixer:
    accepted = mixer.configuration()
    assert mixer.apply_configuration(accepted) == gd.ApplyResult.UNCHANGED
    print(mixer.ports())
    print(mixer.port_state("peer", gd.PortSide.INPUT).receive_port)
    reader = mixer.statistics_reader()
    print(reader.read("peer", gd.PortSide.INPUT).total_missing_frames)

    # The list and its values are owned copies. Assign the edited list back.
    strips = accepted.strips
    strips[0].parameters.fader_db = -6
    accepted.strips = strips
    assert mixer.apply_configuration(accepted) == gd.ApplyResult.APPLIED
    assert mixer.configuration().strips[0].parameters.fader_db == -6

    accepted.sample_rate = 96000
    ports = accepted.ports
    output = ports[0].output
    output.sample_rate = 96000
    ports[0].output = output
    accepted.ports = ports
    try:
        mixer.apply_configuration(accepted)
    except gd.RebuildRequiredError as error:
        print("Rebuild permission is required:", error)
    else:
        raise RuntimeError("The rate change should require rebuild permission")
    assert mixer.apply_configuration(accepted, allow_rebuild=True) == gd.ApplyResult.REBUILT
    levels = mixer.level_reader()
    print(levels.read())
    levels.close()
```

### 最初の mixer を作る前に model を用意する

`gd.prepare_models(config)` は、[標準の場所と `CLAP_PATH`](mixer.md#clap-の-model-を用意する) にある全ての CLAP plugin と、構成の path が指す plugin を読み込み、各 plugin が対応する model を全て用意するまで待ちます。利用者は起動時に CLAP の main thread から一度呼びます。構成の読み込み、`Mixer` の生成、`apply_configuration` は、この処理を呼びません。

`loading(path)`、`skipped(path, reason)`、`progress(path, model, received_bytes, total_bytes)`、`failed(path, model, reason)`、`should_stop()` を keyword 引数で渡せます。どれも省略できます。`total_bytes` の 0 は総量が不明な場合です。`failed` の `model` が空の時は file 全体の失敗です。各 callback は呼び手の thread で動き、転送を待つ間は GIL を放します。

全て用意できた時は `gd.ModelResult.READY`、失敗がある時は `gd.ModelResult.FAILED`、`should_stop` が `True` を返して中止した時は `gd.ModelResult.CANCELLED` が返ります。失敗後の中止も `CANCELLED` です。Python の main thread で Ctrl+C を受けると、plugin が処理を終えた後に `KeyboardInterrupt` が上がります。callback の例外も用意を止め、同じ例外を呼び手へ返します。

`MixerConfig` は `sample_rate`、`clock` と、`ports`、`strips`、`buses`、`sends` の list を持ちます。書かない欄は `None` で、既定を埋める前の object から読む値も `None` です。完全な構成では native が省いた値に既定を使い、差分の merge では今の値を保ちます。完全な構成の読み出しは、確定した設定値を返します。利用者は各 list を所有するコピーとして読み、編集した list 全体を代入します。port の `input` と `output` もコピーなので、利用者は編集した側を port に代入し、その port を持つ list を構成へ戻します。mixer は明示した `apply_configuration` または parameter の操作で設定を受け付けます。

| 型 | 必須の値と主な欄 |
|---|---|
| `Port(name, kind=None, *, input=None, output=None)` | 名前と `PortKind.DEVICE` / `NETWORK` / `RECORDER` / `PLAYER` / `GENERATOR` / `PROGRAM`。device、network、program は一方または両方、Recorder は output だけ、Player と発生器は input だけを指定します |
| `NetworkSide(address=None, port=None, channels=None, sample_rate=None, ...)` | address、UDP port、ch 数。sample の形式、buffer、datagram の大きさも指定できます |
| `DeviceInput(device=None, sample_rate=None, ...)` | Windows の device 名。mode、sample の形式、buffer、clock_group、`expected_channels` を指定できます |
| `RecorderOutput(channels=None, directory=None)` | ch 数 (1〜64) と file を置く directory です |
| `DirectOut(position, output=None, output_channels=None)` | `TapPosition.INPUT` / `PRE_FADER` / `POST_MUTE`、Recorder 名と ch の割り当てです |
| `DeviceOutput(device=None, sample_rate=None, ...)` | Windows の device 名。mode、sample の形式、buffer、`expected_channels` を指定できます |
| `Strip(name, input=None, channels=None, ...)` | port 名、ch 数。first_channel、direct_outs、parameters、inserts、eq、dynamics、layout も持ちます |
| `Bus(name, channels=None, output=None, output_channels=None, ...)` | ch 数。任意の port 名、ch の割り当て、parameters、inserts、eq、dynamics、layout を持ちます |
| `NodeReference(kind, name)` | 送り元の `NodeKind.STRIP` / `BUS` と名前です |
| `Send(name, from_=None, to=None, gain_db=None, channels=None)` | 送り元と送り先 bus。完全な構成の `None` は native の既定の ch の対応、差分の merge の `None` は保持、空 list は接続なしです |
| `ChannelGain(from_, to, gain_db=None)` | ch の組ごとの gain です |
| `Insert(kind=None, *, name=None, clap=None)` | 種類は `clap`。名前を省くと native が決めます |
| `ClapSettings(*, path=None, plugin_id=None, state=None)` | plugin の id、任意の file の path と state の `bytes` です |

完全な構成の必須の値も constructor では省けますが、新しい entity の必須の値が欠けた完全な構成は native が拒否します。完全な構成で `sample_rate=None` の側は mixer の rate を使います。利用者が明示した 0 は無効です。`DeviceMode.EXCLUSIVE` が既定で、利用者は `SHARED` も選べます。

`DeviceInput("USB microphone", expected_channels=6)` と `DeviceOutput("USB speakers", expected_channels=2)` は、音声 device が示すと見込む ch の数を宣言します。初めて mixer を作る時にその device を開けない場合、mixer は宣言した幅で起動し、録音 port を無音にして再生 port へ渡す音を捨てます。mixer は同じ device と mode で開き直します。`mixer.configuration()` と YAML は指定した数を保ちます。`port_state` は port が実際に使う ch の数と device の停止理由を返します。

`AudioFormat.MONO` は 1 ch、`STEREO` は 2 ch、`MULTI_MONO` は ch ごとに独立した mono の束です。strip と bus は `layout` に形式を持ち、省略時は `MULTI_MONO` です。`StripParameters` は input_gain_db、fader_db、mute、pan、delay_ms、`BusParameters` は fader_db、mute、delay_ms、input_gain_db を持ちます。bus の `input_gain_db` は既定で 0 dB です。mono / stereo の strip は PAN を持ち、-100〜100、中央 0 を受けます。multi-mono は PAN を公開しません。

`Insert("clap", clap=settings)` は名前を省いた CLAP の insert を作り、native は `clap`、`clap-2` のように処理順と明示名から名前を決めます。strip と bus の `eq` と `dynamics` は固定部品を表し、`None` なら省略です。`EqParameters()` と `DynamicsParameters()` の書かない parameter は `None` です。native は完全な構成で mixer の rate に合う既定を使います。`EqParameters(rate)` は、全設定を渡す `update_eq` に使う rate の既定を内部に用意します。[mixer の説明](mixer.md#eq-と-dynamics) は、処理順と数値の範囲を説明します。

## 構成の差分を一括で渡す

利用者は `gd.Insert("clap", clap=gd.ClapSettings(path="/path/to/effect.clap", plugin_id="com.example.effect", state=b""))` で CLAP の insert を組み立てます。`state=None` は省略、`state=b""` は初期設定を使う明示値です。完全な構成の読み出しは現在の plugin state を `bytes` で返します。[CLAP の説明](mixer.md#clap-の-insert) は、id の探索と state の扱いを説明します。

`ConfigurationOperation` の kind は `OperationKind.MERGE`、`RESET`、`REMOVE`、`ORDER` です。merge と reset は `MixerConfig` を渡します。`None` は未指定で、削除と reset はそれぞれの操作で指定します。false、0、空 list は未指定と異なります。次の program は四つの操作を一括で渡し、固定 EQ の値を変え、fader を既定に戻し、send を外して strip の順を指定します。

```python
import ghidorah as gd

with gd.Mixer.from_yaml("""
mixer: {sample_rate: 16000}
clock: os
ports: {peer: {kind: network, input: {address: 127.0.0.1, port: 0, channels: 2}}}
strips:
  voice: {input: peer, channels: 2, eq: {}, dynamics: {}}
buses: {main: {channels: 2, eq: {}}}
sends: {mix: {from: {strip: voice}, to: main}}
""") as mixer:
    eq = gd.EqParameters()
    eq.peak1.gain_db = 6
    edit = gd.MixerConfig(strips=[gd.Strip("voice", parameters=gd.StripParameters(fader_db=-9),
                                        eq=eq)])
    defaults = gd.MixerConfig(strips=[gd.Strip("voice", parameters=gd.StripParameters(fader_db=0))])
    result = mixer.apply_patch([
        gd.ConfigurationOperation(gd.OperationKind.MERGE, edit),
        gd.ConfigurationOperation(gd.OperationKind.RESET, defaults),
        gd.ConfigurationOperation(gd.OperationKind.REMOVE, path=["sends", "mix"]),
        gd.ConfigurationOperation(gd.OperationKind.ORDER, path=["strips"], names=["voice"]),
    ], allow_rebuild=False)
    print(result, mixer.configuration().strips[0].parameters.fader_db)
```

reset は指定した欄だけを既定にし、上の例の fader は 0 になります。send の channels は、merge で `None` なら保持、`[]` なら接続なし、reset で `[]` を指定すれば既定の対応に戻ります。port の片側は `path=["ports", 名前, "input"]` または `"output"`、bus の出口は `path=["buses", 名前, "output"]` を remove で外します。native は最後の構成だけを検査し、無効な参照、輪、ch の重なり、資源を開けない失敗では元の構成を保ちます。値だけの変更と並べ替えは、設定値と処理の状態を保ちます。

## device と clock を宣言する

次の例は構成を検査して YAML にするだけで、音声 device を開きません。利用者は device を使って mixer を作る時、`device` の値を Windows の一覧にある名前へ置き換えます。

```python
import ghidorah as gd

config = gd.MixerConfig(
    48000,
    clock=gd.ClockConfig(gd.ClockKind.PORT, "capture", gd.PortSide.INPUT),
    ports=[gd.Port("capture", gd.PortKind.DEVICE,
                   input=gd.DeviceInput("Microphone", 16000,
                                        sample_format=gd.SampleFormat.PCM16,
                                        mode=gd.DeviceMode.SHARED, clock_group="array"))],
    strips=[gd.Strip("voice", "capture", 1, layout=gd.AudioFormat.MONO)],
)
print(config.to_yaml())
```

`ClockKind.AUTOMATIC` は、strip の順で最初の録音 device を選び、該当する strip が無ければ OS を選びます。`ClockKind.PORT` は port と向きで device を選びます。network の出す側は、mixer の sample rate と選んだ clock で block を送ります。

同じ clock で動く録音 device は、同じ `clock_group` の名前を持つ `DeviceInput` で宣言します。mixer は group の clock 補正を共有します。利用者は完全な構成から group の指定を外す時、clock_group に `None` を設定します。差分では reset で clock_group を指定します。network と device の出す側は clock_group を受けません。

## 完全な構成を読む、反映する、保存する

`mixer.configuration()` は、受理済みの完全な `MixerConfig` を返します。`mixer.to_yaml()`、`MixerConfig.from_yaml(text)`、`MixerConfig.from_file(path)`、`config.to_yaml()` は、同じ構成と名前、順、parameter、選んだ clock、宣言した port を保ちます。利用者は、完全な読み出しをそのまま `apply_configuration` に渡せます。構成には計測値、device の実際の ch 数、port 0 の実際の受信番号を含めません。

`apply_configuration(config, allow_rebuild=False)` は、一度の構成の全てを受け付けるか拒否します。返り値は `ApplyResult.UNCHANGED`、`APPLIED`、`REBUILT` です。同じ構成は何も変えず、live で反映できる変更は音を止めずに反映します。native が作り直しを要すると判定し、利用者が許さなかった時は、呼び出しは `RebuildRequiredError` を投げ、元の構成を保ちます。この例外は `ValueError` の派生です。`ApplyResult.REBUILD_REQUIRED` は、C ABI の拒否の結果に対応する値 4 です。

利用者が `allow_rebuild=True` を渡すと、mixer は必要な時だけ作り直します。作り直す間は音が止まります。無効な設定は `ValueError`、資源を開けない失敗は `RuntimeError` で理由を返し、元の mixer を保ちます。mixer は、資源を開けない失敗を受けて自動的に作り直しへ切り替えません。

## 一覧、値一つの操作、状態と計測

利用者は `mixer.set_parameter_text("buses/main/inserts/effect/41", "250.00 ms")` で、CLAP の plugin の表示と同じ単位の文字を値に変えて書けます。plugin の `text_to_value` が文字を変換し、native は数値の書き込みと同じ範囲の検査と反映を行います。変換を持たない parameter、変換できない文字、範囲を外れる変換結果は `ValueError` で理由を返し、値を変えません。この操作も plugin の main thread で呼びます。

`ParameterInfo.accepts_text` は、同じ snapshot の `value_text` を plugin が値に変換できた時に `True` を返します。一覧の読み出しは変換結果を捨て、値を書きません。callback、表示の文字、またはその文字の変換が無い時と、組み込みの parameter、削除された行では `False` です。書けるかどうかは別に `writable` で確かめます。`accepts_text` が変わると、数値が同じでも parameter の revision が進みます。

CLAP の parameter は `name` と path に十進文字列の parameter id を使い、`display_name` に表示名を返します。`writable=False` の出力の parameter は読むことができ、書く操作は拒否されます。`order` は plugin が列挙した順を示します。一覧は mixer が受け付けた値を返します。構成の読み出しと YAML の書き出しは保存時点の plugin state を返します。

OS や音声 device を clock にした mixer が動いている間、`configuration()` と `to_yaml()` は、受け付けた parameter の値を全ての insert の plugin が受け取るのを待ってから state を保存します。待つ時間は普通は次の block までで、上限は全ての insert を合わせて 250 ms です。待つ間に済ませる plugin の restart が長い時は、その分だけ上限を超えます。250 ms の間に値を受け取れない insert がある時は、その時点の state を返し、insert の名前を `CLAP parameter delivery timed out` の log に出します。処理の開始に失敗した insert の値は待たず、待つ間に音の処理に失敗した insert の値はそこで待つのをやめます。待つ間も音の処理は続きます。plugin が restart を求めている時、mixer は、その restart を待つ間に済ませて値を渡します。restart は plugin の native GUI の window を閉じます。`clock: program` の mixer では、値を待たずに state を返します。

`ParameterInfo.default_value` は、strip、bus、send の組み込みの parameter では、構成でその欄を省いた時の値です。bool の parameter では 0 または 1、send の ch の組の gain では、組の `gain_db` を省いた時の値で、同じ組を重ねて書いた時は重ねた全体の gain です。CLAP の parameter では、plugin が報告する既定の値です。plugin の parameter かどうかは、`default_value` の有無ではなく `entity_kind` で見分けます。

`ParameterInfo` は、CLAP の flag をそのまま持つ `clap_flags`、`/` で階層を表す `module` を返します。`value_text` は同じ snapshot の `real_value` を表示する文字列で、plugin が変換できない時は `None` です。`value_texts` は `value` と `text` を持つ読み取り専用の `ParameterValueText` の list で、`STEPPED` の範囲の全整数値が 256 個以下なら、文字列を得られた値だけを持ちます。それを超える範囲と連続値には空の list を返し、現在値の文字列は別に返します。組み込みの parameter は `clap_flags=0`、`module=""`、`value_text=None` と空の list を返します。plugin が文字列や属性を変えて rescan を求めると、数値が同じでも `parameters(previous.revision)` に変化した parameter が現れます。

`ClapSettings(ahead_blocks=N)` は 0〜250 の整数を受け、既定の 0 では同期して処理します。1 以上では別の thread が処理し、N block の遅延が加わります。`ahead_blocks=None` は差分での省略、0 は明示値です。一覧の insert は `ahead_blocks` と N を含む `latency_frames` を返します。OS や音声 device を clock にした mixer で実 block の処理が続く間、先行処理の worker は、変更を受け付けた後に取り込む最初の実 block の先頭で、その時点の最新の parameter の値を plugin に渡します。同じ clock の同期処理中は次の block で反映します。

`clock: program` を選んだ時に mixer が parameter を plugin へ渡す時期は、[program を clock にする](mixer.md#program-を-clock-にする) を参照してください。

差分が、mixer の作り直しや `ahead_blocks` の変更などで insert を作り直す時、新しい instance は、mixer が変更の準備で取得した plugin の state を使います。OS や音声 device を clock にした mixer が動いている間、`apply_patch` は、構造を変える差分と、許された作り直しの差分で、`configuration()` と同じ条件で値の受け渡しを待ってから state を取得します。state を書かずに値だけを変える差分と、作り直しを許さずに拒否する差分では待ちません。

`apply_configuration` に渡した構成の state と、`apply_patch` の差分に書いた state は、先に受け付けた parameter の値に代わります。plugin が受け取っていない値がある時、mixer は同じ条件で受け渡しを待ってから、渡された state と今の plugin の state を比べます。同じなら instance と処理の状態を保ち、違えば渡された state で新しい instance を作ります。`allow_rebuild=True` の `apply_configuration` で mixer を作り直す時は、渡された state だけを使うので待ちません。

mixer が state を取得した後に古い instance が受け取った値は、新しい instance に引き継がれません。`clock: program` の mixer で処理待ちの値を残すには、`configuration()` や `to_yaml()` で保存する前、または insert を作り直す変更を適用する前に、`process_program()` でその insert に 1 block 処理させてください。値を書く前に読んだ構成へ戻す時も、先に `process_program()` で 1 block 処理させてください。処理させずに `apply_configuration()` へ渡すと、mixer はその insert の state を今と同じと判定し、書いた値が残ります。

CLAP の insert を持つ mixer のアプリは、生成、start / stop、構成の変更、state の保存と復元、close、plugin の parameter と GUI の操作を program の main thread で行い、その loop から `mixer.check()` を周期的に呼びます。`check()` は plugin の main-thread callback、timer、POSIX の file descriptor の通知と Windows の window の message を処理します。例外が示す plugin の失敗の理由は、`CLAP insert bus="main" name="effect": ` のように、strip または bus の名前と insert の名前で始まります。ただし、insert か parameter を指定した操作で、指定した insert 自身が失敗した時は、理由だけを示します。状態の `failure_reason` も、理由だけを持ちます。plugin を持たない mixer の controller の操作は、どの thread からでも、一度に一つずつ行えます。

動作中の mixer では、アプリは別の一つの thread から、`set_parameter` で strip、bus、既存の send の内蔵の値を書き、試験の音の発生器の設定変更、開始、停止、Recorder の録り始め、切り替え、停止、Player の再生開始、一時停止、seek、停止を行えます。`update_strip`、`update_bus`、`update_eq`、`update_dynamics` も同じ thread で使えます。アプリはこれらの操作を一度に一つずつ行い、`check`、plugin の parameter の書き込み、state の保存（構成の読み出しと YAML の書き出しを含む）、plugin の native GUI の開閉と並行して呼べます。mixer の生成、開始、停止、構成の変更、破棄とは重ねないでください。Player の seek は plugin の処理を行いません。plugin の再起動やエラーの確認には main thread で `check` を呼んでください。insert の値の操作、`set_parameter_text`、send の入れ替えは引き続き main thread で行います。

利用者は `mixer.open_insert_gui(gd.NodeKind.BUS, "main", "effect")` で、指定した insert の native GUI を mixer のアプリが動く Windows の desktop に開き、`close_insert_gui` に同じ引数を渡して閉じます。strip は `gd.NodeKind.STRIP` で指定します。同じ plugin の複数の insert は別の window を持ちます。GUI の拡張、埋め込み、desktop が使えない時は、開く操作が `ValueError` で理由を返します。Linux の native GUI には対応していません。一覧の insert の `gui_open` と revision の差分で開閉を追えます。開閉状態は構成と YAML に含みません。insert の削除、plugin の restart、mixer の作り直し、stop、close で GUI を閉じます。

`mixer.configuration_revision()` は plugin を呼ばずに構成の版を返します。書ける parameter の同じ値を plugin が繰り返し出力した時など、構成の内容が同じでも版が進む場合があります。`mixer.configuration_revision(structure=True)` は、最後に構造を変えたか mixer を作り直した時の版を返します。どちらも起きていない時は最初の版を返します。

`mixer.parameters()` は entity と parameter の名前、path、型、範囲、目標値、revision を返します。`mixer.parameters(previous.revision)` は変わった値と削除の記録を返します。利用者は読み手ごとに revision を保持します。一覧の path は先頭の `/` を持たず、名前の中の `/` と `%` を含め UTF-8 の要素として percent encode 済みです。

`EntityInfo.layout` は strip / bus の形式、`channels` はそれぞれの構成の ch 数です。strip は input、first_channel、direct_outs、bus は output と output_channels を持ちます。出口のない bus は空の名前と空 list を返します。insert は parent_kind、parent_name、insert_kind、枠内の order を持ちます。EQ と dynamics の parameter は strip / bus entity に帰属し、name は `eq/peak1/gain_db`、path は `strips/voice/eq/peak1/gain_db` の形です。`ParameterInfo.order` は同じ entity 内で input gain、EQ、dynamics、delay、fader、mute、PAN の処理順で、範囲の端を含むかは minimum_inclusive / maximum_inclusive が示します。以前に得た snapshot は、構成を変えた後も自分の値を保ちます。

利用者は `mixer.set_parameter("strips/voice/fader_db", -6)` と `mixer.set_parameter("buses/main/mute", True)` で一つの値を変えられます。bool は BOOL、float と bool 以外の int は REAL として扱います。native は型と範囲を検査し、拒否した時は値と revision を保ちます。`update_strip` / `update_bus` は parameter 全体、`update_sends` は send の list 全体、`update_eq(kind, node, parameters)` / `update_dynamics(kind, node, parameters)` は指定した strip または bus の固定部品の全設定を変えます。

`mixer.ports()` は PortInfo の list (`name`、`kind`、`has_input`、`has_output`) を返します。`mixer.port_state(name, PortSide.INPUT / OUTPUT)` は、実際の channels、receive_port、device と clock_device の停止と理由を返します。

利用者は `mixer.statistics_reader()` を読み手ごとに作り、`reader.read(name, side)` を選んだ間隔で呼びます。missing_frames / late_packets はその読み手の前の読みからの増分、total_missing_frames / total_late_packets は累計です。jitter_margin_ms は揺れを吸収できる幅、device / clock_device は停止の状態と理由です。各累計は現在の counter の履歴の値で、port の資源や入力の read view の live の交代でも 0 から始まります。reader は各 counter の履歴を識別して交代した counter だけを 0 を基準に読み、保った履歴の前回値を保ちます。古い履歴の未読の値は繰り越しません。reader は作り直しと stop 後の start にも対応し、別の読み手の値を消費しません。

録音 device が渡さなかった音の量は `capture_missing_frames` と `capture_missing_ms` が増分を、`total_capture_missing_frames` と `total_capture_missing_ms` が累計を返します。入口の buffer 以下の欠けは、mixer が同じ長さの 0 で埋めて後続の録音位置を保ちます。[mixer の統計と device の復帰](mixer.md#meter統計device-の復帰)

`reader.read_insert(NodeKind.STRIP, "voice", "effect")` は CLAP insert の `InsertStatistics` を返します。bus の場合は `NodeKind.BUS` を指定します。`queue_full_blocks` は先行処理へ出せなかった block、`deadline_missed_blocks` は出した block の結果が期限に間に合わなかった block、`process_error_blocks` は plugin が音の処理で `CLAP_PROCESS_ERROR` を返した block の、読み手ごとの増分です。`total_queue_full_blocks`、`total_deadline_missed_blocks`、`total_process_error_blocks` は現在の insert の累計です。処理の失敗は `ahead_blocks` が 0 の時も数えます。mixer は失敗の件数と発生時刻を insert ごとにまとめて log に出します。[CLAP の insert と先行処理](mixer.md#clap-の-insert)

network の入口は `mixer.port_state(name, side).format_mismatch` と `reader.read(name, side).format_mismatch` に、受け手と同じ不一致の累計と形式を返します。network の入口以外は `packets=0`、`expected=None`、`received=None` です。device の ch の数が停止前と違って戻った時は、その device を mixer を作り直すまで復帰させず、名前、前と後の ch の数と作り直す必要を `device.reason` と log に示します。

利用者は `mixer.level_reader()` で、読み手ごとの peak、RMS、samples、exceeded_samples、total_exceeded_samples を得ます。native の無音は `-inf` で、samples が 0 なら前の読みから音を記録していません。利用者は mixer を作り直した後、新しい運転の level reader を取り直します。以前の reader は以前の運転の記録を保持し、`close()` で閉じられます。

`start` は開始、`stop` は停止、`close` は破棄です。音の処理が失敗で止まった mixer への `start` は、その失敗の理由を例外で返します。`with Mixer(...)` は開始し、終了時に破棄します。利用者は一つの mixer の controller の操作を直列に行います。独立した reader は音の処理と並行して読めます。構成、snapshot、取得した測定値は所有するコピーですが、statistics reader は mixer の破棄後に読むと理由付きで拒否します。

`StripParameters(delay_ms=12.5)` と `BusParameters(delay_ms=12.5)` は、node の全ての ch を同じ時間だけ遅らせます。単位は ms、範囲は 0〜3000、完全な構成での既定は 0 です。`None` は差分での省略を表します。利用者は `mixer.set_parameter("strips/voice/delay_ms", 12.5)` で動作中に変更でき、一覧と変化の知らせ、完全な構成、YAML は同じ値を返します。[内蔵の delay](mixer.md#内蔵の-delay) は処理順と変更時の音を説明します。

## program の port

`gd.Port("app", gd.PortKind.PROGRAM, input=gd.ProgramInput(channels=2, sample_rate=16000, buffer_ms=40), output=gd.ProgramOutput(channels=2, buffer_ms=40))` で宣言できます。この port を構成の `ports` に追加し、strip と bus で使う方向を配線します。出力は mixer の sample rate を使います。

次の例では [mixer の設定例](mixer.md#program-の-port) を `program-port.yaml` に保存し、OS の clock で 16 kHz の mixer を動かします。program は 2 ch の音を書き、処理済みの音を一度に 64 frame ずつ読みます。入口の rate の変換が始まるまで、mixer はその入口の音を 0 として処理します。

```python
from array import array

import ghidorah as gd

channels = 2
block_frames = 64
input_frames = 10 * block_frames
source = array("f", [0.125, -0.125]) * input_frames
destination = array("f", [0.0]) * (block_frames * channels)
incoming = memoryview(source).cast("B").cast("f", shape=(input_frames, channels))
outgoing = memoryview(destination).cast("B").cast("f", shape=(block_frames, channels))

with gd.Mixer.from_file("program-port.yaml") as mixer:
    mixer.write_program("app", incoming)
    peak = 0.0
    for _ in range(20):
        mixer.read_program("app", outgoing, timeout_ms=1000)
        peak = max(peak, max(map(abs, destination)))
    print("Peak:", peak)
    print("Dropped frames:", mixer.program_output_dropped_frames("app"))
```

| 操作 | 結果 |
|---|---|
| `mixer.write_program(port, samples)` | 全 frame をコピーし、`None` を返します。全 frame が buffer の空きに入らない時は何も書かず、空きを待たずに `RuntimeError` を送出します。この時は、同じ音を後で書き直します。入力の `buffer_ms` より長い音は、一度には受け付けません。入力と mixer がともに 48 kHz の時、満杯になるまで書き続けると、`buffer_ms` が 40 ms 以上なら、その 2 倍より約 12 ms 多いところまで音が溜まります。上限は既定の 40 ms で 92 ms、最小の 20 ms で 72 ms です。呼び出しが返ったら配列を使い直せます |
| `mixer.read_program(port, samples, timeout_ms)` | 次の 1 block を配列に書き、読んだ frame 数を `int` で返します。時間切れでは配列を変えず `gd.TimeoutError` を送出します。待たずに確認する時は `timeout_ms=0` を指定します |
| `mixer.program_output_dropped_frames(port)` | 出力の buffer から捨てた音の累計を frame 単位の `int` で返します |

読み書きには C 連続の float32 の配列を `(frames, channels)` の形で渡します。読む側の配列は書き込み可能で、mixer の 1 block と同じ frame 数が必要です。dtype、ch 数、形が合わない時は `TypeError` または `ValueError` を送出し、音を読み書きしません。Python の binding は読み書きの処理中と読み出しを待つ間に GIL を外します。同じ port の同じ方向は一度に一つの thread から呼びます。別の thread を使う時は mixer を停止し、読み書きの thread が終わってから `close()` または `with` の終了に進みます。書き込みを止めて欠けが入口の buffer の長さを超えた後は、mixer の起動時と同じように buffer の長さを目安に音を溜め、復帰後に受け付けた音を先頭から一度だけ出します。

mixer の停止、port の削除や宣言の変更、mixer の作り直しが起きると、待っていた `read_program` は配列を変えずに理由付きの `RuntimeError` を送出します。停止後の読み書きも `RuntimeError` を送出し、外した port の方向を指定した場合は `ValueError` を送出します。同じ名前で置き直した時や mixer を作り直した時は、次の読み書きから新しい port を使います。

### program を clock にする

[program を clock にする構成](mixer.md#program-を-clock-にする) で mixer を start してから、`mixer.process_program(frames, inputs, outputs)` を呼びます。`frames` は 1 block の整数倍です。`inputs` と `outputs` は port 名から配列を引く `dict` で、それぞれ宣言した入力、出力を全て渡します。配列は port の ch 数に合う `(frames, channels)` の形の C 連続の float32 です。出力の配列は書き込み可能で、他の配列と領域を重ねずに用意します。

mixer は呼び出し元の thread で音を処理し、出力の配列に書いて `None` を返します。Python の binding は処理中に GIL を外します。呼び手は一度に一つの thread から呼びます。frame 数、port、配列の指定が条件を外れた時は、`TypeError` または `ValueError` を送出し、音の位置と出力の配列を保ちます。mixer を start する前や stop した後に呼ぶと `RuntimeError` を送出します。

次の例は、リンク先の YAML を `program-clock.yaml` に保存して使います。`with` で mixer を start し、2 block 分の音を通します。この構成では左右の ch に渡した値がそのまま出力に出ます。

```python
from array import array

import ghidorah as gd

channels = 2
frames = 2 * 64
source = array("f", [0.25, -0.125]) * frames
destination = array("f", [0.0]) * (frames * channels)
incoming = memoryview(source).cast("B").cast("f", shape=(frames, channels))
outgoing = memoryview(destination).cast("B").cast("f", shape=(frames, channels))

with gd.Mixer.from_file("program-clock.yaml") as mixer:
    mixer.process_program(frames, {"app": incoming}, {"app": outgoing})
    assert mixer.clock().frames == frames

assert all(abs(actual - expected) < 1e-6 for actual, expected in zip(destination, source))
print(list(destination[:channels]))  # [0.25, -0.125]
```

## Recorder の操作

[Recorder の設定例](mixer.md#mixer-の音を-file-に録る) のように宣言した mixer を動かし、`start_recorder(port, name="", pre_roll_ms=0)` で録り始めます。

```python
start = mixer.start_recorder("ISO", "take-01", pre_roll_ms=100)
print(start.takes[0].name, start.requested_frame, start.frame)
```

`start_recorders(starts, pre_roll_ms=0)` は、`[gd.RecorderStart("ISO"), gd.RecorderStart("mix")]` のような Recorder の組を同じ frame から始めます。`switch_recorders(starts, pre_roll_ms=0)` も `gd.RecorderStart(port, name="")` の一覧を受けます。名前を省くと、ghidorah は実際の開始時刻と Recorder の名前を使って名前を作ります。指定した名前の folder が既にある場合など、録音先の準備に失敗した理由は状態で確認できます。

録り始めと切り替えの `pre_roll_ms` は 0〜10,000 ms の整数です。符号付き 32 bit の整数で 0 ms 未満または 10,000 ms を超える値を渡すと、呼び出しは `ValueError` を送出します。符号付き 32 bit の整数に収まらない値は、引数を変換する段階で `TypeError` になります。いずれの場合も録音先の準備は始まらず、Recorder の状態は変わりません。受け付けた長さだけ take の開始を前に置きます。そこまで音が残っていなければ、全ての対象 Recorder に残る最も古い共通の位置を使います。

単体でも一括でも、切り替えには全ての対象 Recorder が録音中で、実際に使う共通の境界が各 Recorder の現在の take の開始位置より後にあることが必要です。一つでも条件を満たさなければ、呼び出しは `ValueError` を送出して要求全体を拒否します。録音中の Recorder は現在の take を録り続けます。次の例は `recorder_state("ISO")` の `preparing` が `False`、`recording` が `True` で、50 ms を超える長さの frame を書いた後に実行します。

```python
switch = mixer.switch_recorders([gd.RecorderStart("ISO", "take-02")], pre_roll_ms=50)
```

受け付けた切り替えは、全ての次の take の準備ができた時に、全てを同じ frame で切り替えます。一つでも録音先の準備に失敗した時は、各 Recorder が前の take を録り続け、`recorder_state(port).switch_error` に理由を示します。`pending_switch` は準備中の切り替え先の名前、`take_name` は現在の take の名前です。`take_name` が `"take-02"` になった後、その take を次のように止められます。

```python
stop = mixer.stop_recorder("ISO")
print(stop.takes[0].name, stop.frame)
```

録り始め、切り替え、停止は、境界の位置を決め、disk への書き込みや file を閉じる処理の完了を待たずに `RecordingOperation` を返します。`takes` の各要素は `port` と `name` を持ちます。録り始めと切り替えでは `requested_frame` が求めた開始位置、`frame` が実際に受け付けた境界です。停止ではどちらも終了の境界を示します。

`RecorderState` の `requested_start_frame` は求めた開始位置、`start_frame` は mixer の frame での実際の開始位置、`frames` は writer が書いた frame の数です。状態は `recording`、`folder`、`reason`、`files`、`gaps` も持ちます。各 gap は録音開始からの `frame` と長さ `frames` を持ちます。停止した take の状態と、切り替えで閉じる take の `previous` の項目は、閉じている間は `closing` を示します。録音を読む時は、対象の take の `finalized` が `True` になってから `recording.json` や WAV を開きます。書き込みや終了処理に失敗した場合は `reason` に理由が出て、`finalized` は `False` のままです。録音中の値と停止後の値は構成に含みません。

型で組み立てる時は `gd.Port("ISO", gd.PortKind.RECORDER, output=gd.RecorderOutput(channels=2, directory="recordings"))` を使います。strip の `direct_outs` は `gd.DirectOut(gd.TapPosition.INPUT, "ISO", [0, 1])` などの list です。`None` と `direct_outs=[]` は MERGE の差分で今の対応を保ちます。全ての位置を外す時は、`direct_outs=[]` を選んだ RESET、または空の list を持つ完全な構成を使います。一覧の strip の `EntityInfo.direct_outs` も同じ値を返します。

## Player の操作

利用者は `gd.Port("take", gd.PortKind.PLAYER, input=gd.PlayerInput(channels=2))` で Player を宣言します。[YAML の設定例](mixer.md#file-を-mixer-の入口として流す) と同じ構成です。mixer を始めてから、Recorder の録音の folder または一つの音の file を指定します。

```python
mixer.start()
mixer.start_player("take", "recordings/take-1")
state = mixer.player_state("take")
mixer.stop_player("take")
mixer.start_players([gd.PlayerStart("take", "music.wav", loop=True)])
```

`loop` の既定は False で、終わりに達すると音が 0 になり、`PlayerState.ended` と `reason == "end of file"` を返します。複数の `PlayerStart` を一度に渡すと、全ての Player の全 ch が同じ mixer の frame から始まります。ch の数が port と違う file と、受けない sample の形式は、理由を返して拒否します。

`PlayerState` は playing、loop、ended、path、reason、sample_rate、start_frame、position_frames、total_frames、gaps を持ち、mixer を閉じた後も読める値の copy です。位置と全長は file の sample_rate の frame です。`start_frame` と `PlaybackGap.frame` / `frames` は mixer の frame を使い、gap の位置は Player の開始から数えます。file の読み込みが間に合わない位置では音を 0 にして位置を進め、読み込みの失敗はその Player だけを止めます。再生状態と file の path は、保存する構成に含みません。

## 試験の音の発生器

`gd.Port("tone", gd.PortKind.GENERATOR, input=gd.GeneratorInput(...))` で 1 ch の発生器を宣言します。構成の strip で `tone` の ch 0 を受け、send を通して bus へ送ります。設定の範囲と既定値は [mixer の設定例](mixer.md#試験の音を-mixer-の経路に流す) を参照してください。

```python
port = gd.Port(
    "tone", gd.PortKind.GENERATOR,
    input=gd.GeneratorInput(waveform=gd.GeneratorWaveform.SINE, level_dbfs=-24),
)
# Route this port in the mixer configuration before opening the mixer.
mixer.start()
mixer.update_generator("tone", gd.GeneratorInput(frequency_hz=1000))
mixer.start_generator("tone", limit_seconds=3.0)
settings = mixer.generator_settings("tone")
state = mixer.generator_state("tone")
mixer.stop_generator("tone")
```

`update_generator` は渡した欄だけを変えます。無効な値があれば更新全体を `ValueError` で拒否します。構成の差分で欄を reset すると既定に戻ります。`start_generator` の `limit_seconds` には、開始から mixer が進める音の長さの上限を正の有限な秒数で指定します。上限を省くと、明示的な停止、一回の sweep の終了、port の削除、mixer の停止や作り直しのいずれかで音が止まります。port を外した後も、同じ名前で発生器を宣言し直すまでは、`generator_state` で発生器の状態を読めます。音量が下がっている間は `playing` が `True` のままです。

`GeneratorState.elapsed_seconds` は、開始から mixer が進めた音の長さを秒で示します。音の進行が中断すると経過時間も止まり、再開すると残りの長さだけ鳴ります。中断中に `stop_generator` を呼ぶと、再開後に fade が終わるまで `playing` は `True` のままです。停止後は `elapsed_seconds` が終了時の値を保ちます。`reason` は最後の停止理由で、`GeneratorStopReason` の `NONE`、`STOPPED`、`SWEEP_FINISHED`、`TIME_LIMIT`、`CONFIGURATION_CHANGED` を取ります。

`start_generator` は発生中の開始を拒否します。停止後に開始を受けると、発生器は前の音の末尾を出してから新しい音を出します。短い音を続けて開始し、二つ前の音が残っている場合は `ValueError` になります。
