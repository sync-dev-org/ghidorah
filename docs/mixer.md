# YAML、C と C++ から mixer を使う

mixer は、port の受ける側から strip が選んだ ch を受け、insert、EQ、dynamics、delay で処理し、send で bus へ送ります。bus は音を足し合わせ、port の出す側へ ch を割り当てます。利用者は bus から別の bus への send も作れます。native は bus の輪を拒否します。出口の一つの ch は、一つの bus または一つの strip の一つの direct out が持ち、別の持ち主との重なりを拒否します。同じ持ち主の複数の ch を一つの出口の ch へ割り当てると、音を足し合わせます。

## 構成、一覧、状態

| 情報 | 内容 |
|---|---|
| 構成 | 利用者が決めた port、strip、bus、send、insert、parameter、sample rate、clock です |
| 一覧 | 構成から導く名前、path、型、範囲、帰属、処理順です |
| 状態 | port が使う ch 数、受信 port、device と network の入口と出口の停止と理由、読み手ごとの計測です |

native は受理済みの構成を一つ持ち、YAML、C の struct、C++ の header、Python と REST は同じ設定を表します。利用者は完全な構成を読み出し、そのまま作成や書き込みへ渡せます。読み書きは、設定値、strip と insert の順、選んだ clock、確定した insert 名、宣言した port、既定の ch の対応を保ちます。

## YAML で組み立てる

次の文書は、受ける側と出す側を一つの network port に宣言します。利用者は文書を `mixer.yaml` に保存し、`ghidorah check mixer.yaml` で資源を開かずに検査できます。

```yaml
mixer: {sample_rate: 48000}
defaults:
  device:
    input: {mode: exclusive, sample_format: pcm16, buffer_ms: 40}
    output: {mode: shared, sample_format: float32, buffer_ms: 40}
  network:
    input: {sample_format: float32, buffer_ms: 40, max_datagram_bytes: 1200}
    output: {sample_format: float32, buffer_ms: 40, max_datagram_bytes: 1200}
clock: os
ports:
  peer:
    kind: network
    input: {address: 127.0.0.1, port: 0, channels: 2}
    output: {address: 127.0.0.1, port: 7001, channels: 2}
strips:
  voice:
    input: peer
    first_channel: 0
    channels: 2
    layout: stereo
    input_gain_db: 0
    fader_db: 0
    mute: false
    pan: 0
    eq: {high_pass: {enabled: true, frequency_hz: 80}}
    delay_ms: 12.5
    dynamics: {limiter: {enabled: true, ceiling_dbfs: -1, release_ms: 50}}
buses:
  main: {channels: 2, layout: stereo, output: peer, output_channels: [0, 1]}
sends:
  mix:
    from: {strip: voice}
    to: main
    channels: [{from: 0, to: 0, gain_db: 0}, {from: 1, to: 1, gain_db: 0}]
```

`mixer.sample_rate` は mixer の rate です。`ports`、`strips`、`buses`、`sends` は名前を key にする mapping で、省略すると空になります。native は `null` を省略として扱わず、未知の欄とともに拒否します。

port の `kind` が `device`、`network`、`program` の時は、`input` と `output` の一方または両方を指定します。`recorder` は `output` だけ、`player` と `generator` は `input` だけを持ちます。strip の `input` と bus の `output` は port の名前を指します。同名の port の input と output は、それぞれ別の設定を持ちます。native は、同じ endpoint と向きの exclusive device の二重 open と、同じ address と 0 以外の UDP port への二重 bind を拒否します。複数の `port: 0` は、それぞれ空いている番号を使えます。

| 設定する場所 | 欄 |
|---|---|
| device の各側 | `device` または `endpoint_id`、`mode`、`sample_rate`、`sample_format`、`buffer_ms`、見込む ch の数 `expected_channels` (1〜64) |
| device の input だけ | 同じ clock の録音 device の `clock_group` |
| network の各側 | `address`、`port`、`channels`、`sample_rate`、`sample_format`、`buffer_ms`、`max_datagram_bytes` |
| Recorder の output | `channels` (1〜64)、`directory` |
| Player の input | `channels` (1〜64) |
| 発生器の input | 波形、音量、周波数、sweep の範囲・長さ・繰り返し |
| program の input | `channels` (1〜64)、`sample_rate`、`buffer_ms` |
| program の output | `channels` (1〜64)、`buffer_ms` |
| strip | `direct_outs`、`input`、`first_channel`、`channels`、`layout`、`input_gain_db`、`fader_db`、`mute`、`pan`、`delay_ms`、`inserts`、`eq`、`dynamics` |
| bus | `channels`、`layout`、`input_gain_db`、`fader_db`、`mute`、`delay_ms`、任意の `output` と `output_channels`、`inserts`、`eq`、`dynamics` |
| send | `from`、`to`、`gain_db`、任意の `channels` |

device と network の各側の sample_rate の省略は mixer の rate を使います。明示した 0 は無効です。sample_format は pcm16 / pcm24 / float32 で、省略時は float32 です。buffer は有限の 20〜1000 ms、既定 40 ms です。network の max_datagram_bytes の既定は 1200 です。各側の値は `defaults.<kind>.<input|output>` の値を上書きし、その指定も無ければ native の既定を使います。defaults は sample_format、buffer_ms と、device の mode または network の max_datagram_bytes を受けます。

network の input の `buffer_ms` は、packet の到着の揺れより長くします。揺れを吸収できる幅は、統計の `jitter_margin_ms` (24 kHz と 48 kHz では `buffer_ms` より約 10 ms 短い値) です。次の表は、Tailscale で直接つないだ host の間で、24 kHz 1 ch と 48 kHz 18 ch を 5 分ずつ送った計測からの目安です。揺れの値は、測った回ごとの値の範囲です。

| 経路 | 揺れの 99.9 % の値 | 揺れの最大 | 遅延を短くしたい時 | 欠けを避けたい時 |
|---|---|---|---|---|
| 同じ拠点の別の host | 3〜35 ms | 19〜76 ms | 40 ms | 100 ms |
| インターネットを経る別の拠点 | 12〜186 ms | 16〜259 ms | 100 ms | 300 ms |

揺れは回線と時刻で変わるので、使う経路で `late_packets` の増え方を見て決めます。buffer を長くしても、途中で失われた UDP の packet は戻りません。中継 (DERP) を通る経路と、Tailscale を通さない経路は測っていません。

利用者は Windows の一覧と完全に一致する名前を `device` に指定するか、一覧が返す Windows の endpoint の ID を `endpoint_id` に指定します。一つの側はどちらか一つだけを受けます。同じ名前の device が複数ある時、native は設定を拒否して候補の ID を返します。開き直す時は、名前で指定した側は名前を探し直し、ID で指定した側は同じ ID だけを開きます。YAML の書き出しは指定した形式を保ちます。mixer は指定した mode で device が持つ全 ch を開きます。mode は exclusive / shared で、native の既定は exclusive です。mixer は open の失敗を受けて別の mode を試しません。shared mode の録音 device に要る Windows の version は [Windows の前提](install.md#windows-の前提) にあります。

音声 device に見込む ch の数は、port の `input` と `output` に任意で指定できます。

```yaml
ports:
  mic:
    kind: device
    input: {device: USB microphone, mode: shared, expected_channels: 6}
  speakers:
    kind: device
    output: {device: USB speakers, mode: shared, expected_channels: 2}
```

mixer を初めて作る時に音声 device を開けなければ、mixer は `expected_channels` で指定した ch 数で port を作り、他の経路の処理を続けます。mixer は止まった録音 port を無音にし、止まった再生 port に渡す音を捨てます。mixer は名前と失敗の理由を log と状態に示し、同じ名前または endpoint の ID と同じ mode で開き直します。開き直した device が別の ch 数を示す時は、port を停止状態に保ち、指定した数と device が示した数を報告します。この device が mixer の clock なら、復帰するまで network の出口は audio block を送信しません。

`expected_channels` を指定しなかった音声 device を開けない時は、mixer の作成が失敗します。初回に開けた音声 device が指定と異なる ch 数を示す時も、mixer の作成が失敗します。動作中の変更や YAML の再読み込みで必要になった device を開けない時は、mixer が変更を拒否して元の構成で動き続けます。YAML と構成の読み出しは `expected_channels` に指定した値を返します。

strip は first_channel (既定 0) と channels で連続する ch を選びます。複数の strip が同じ ch を受けても構いません。bus の output_channels の n 番目は、bus の ch n を渡す出口の ch です。出口を持たない bus は output と output_channels を省略します。ch の番号は 0 から数えます。

layout は mono (1 ch)、stereo (2 ch、ch 0 が左)、multi-mono (独立した mono の束) で、既定は multi-mono です。send の from は `{strip: 名前}` または `{bus: 名前}`、to は bus の名前です。channels の各要素は from / to の ch と gain_db を指定します。空の列は ch をつなぎません。channels を省略すると、mono strip から stereo bus は ch 0 を左右へ 0 dB でつなぎ、それ以外の組は同じ ch 数の同じ番号を 0 dB でつなぎます。異なる ch 数の組は明示した対応を使います。

mono / stereo の strip の pan は有限の -100〜100、中央の既定は 0 です。multi-mono の strip と bus は PAN を持ちません。PAN は stereo bus への send の gain に掛かり、mono は等電力、stereo は左右の釣り合いを変えます。mono の中央は左右とも約 -3.01 dB、stereo の中央は左右とも 0 dB です。

parser は、`inputs` / `outputs`、`defaults.sample_rate`、`format`、`connect`、ch の組の `source` / `destination` を構成の欄として受け付けず、対象の key を示して拒否します。利用者は、上の表の ports、mixer、sample_format / layout、channels と from / to を使います。

## mixer の音を file に録る

利用者は Recorder の port を宣言し、bus の出口または strip の direct out から録る ch を割り当てます。次の設定は、一つの strip の三つの位置と bus の音を、一つの Recorder の別々の ch に送ります。

```yaml
mixer: {sample_rate: 48000}
clock: os
ports:
  incoming:
    kind: network
    input: {address: 127.0.0.1, port: 0, channels: 1}
  ISO:
    kind: recorder
    output: {channels: 4, directory: recordings}
strips:
  voice:
    input: incoming
    channels: 1
    direct_outs:
      input: {output: ISO, output_channels: [0]}
      pre_fader: {output: ISO, output_channels: [1]}
      post_mute: {output: ISO, output_channels: [2]}
buses:
  main: {channels: 1, output: ISO, output_channels: [3]}
sends:
  mix: {from: {strip: voice}, to: main}
```

`input` は入口の ch の範囲を選んだ後で input gain の前、`pre_fader` は insert、EQ、dynamics、delay の後で fader の前、`post_mute` は mute の後から音を取り出します。三つを同時に使え、strip と send の音は変えません。`output_channels` の n 番目は strip の ch n を渡す Recorder の ch です。一つの位置は一つの Recorder を指します。

Recorder は mixer の sample rate で、値を範囲の端に揃えずに float32 を書きます。Recorder の output は sample_rate、sample_format、buffer_ms を持たず、clock に選べません。bus は出口を一つ持ちます。同じ mix を再生しながら録る時は、別の bus を作って bus から bus へ送り、その bus を Recorder に割り当てます。

利用者は C ABI / C++、[Python](python.md#recorder-の操作)、[遠隔の制御の REST](control.md#recorder-の操作) から、録り始め、停止、take の切り替えを行います。各操作は mixer の frame で録音の境界を決め、disk への書き込みや file を閉じる処理の完了を待たずに返ります。一度に始める複数の Recorder は共通の frame から書き始め、一つの Recorder の全 ch は同じ frame で止まります。宣言だけでは録り始めません。

録り始めと切り替えでは、take の始まりを前に置く長さを `pre_roll_ms` に整数で指定できます。既定は 0 ms、範囲は 0〜10,000 ms です。0 ms 未満または 10,000 ms を超える値を渡すと、C ABI は `GHIDORAH_INVALID_ARGUMENT` を返し、C++ は `std::invalid_argument` を送出します。この場合、録音先の準備は始まらず、Recorder の状態は変わりません。ghidorah は受け付ける長さを最も近い整数の frame 数に丸め、操作を受けた位置から引きます。その位置の音が全ての対象 Recorder に残っていない場合は、全てに残る最も古い共通の位置から書き始めます。

切り替えには、全ての対象 Recorder が録音中で、実際に使う共通の境界が各 Recorder の現在の take の開始位置より後にあることが必要です。一つでも条件を満たさなければ、単体でも一括でも要求全体を拒否します。C ABI は `GHIDORAH_INVALID_ARGUMENT` を返し、C++ は `std::invalid_argument` を送出します。録音中の Recorder は現在の take を録り続けます。

受け付けた切り替えは、全ての次の take の準備ができた時に成立します。前の take の全 ch は次の take が始まる frame で終わります。始まりを前に置いた場合も、全ての対象 Recorder が同じ境界を使います。一つでも録音先の準備に失敗した場合は、各 Recorder が前の take を録り続け、状態の `switch_error` に理由を示します。切り替えが成立した後に前の take を閉じる処理が失敗した場合は、その take の状態に理由を示し、次の take は録音を続けます。

一回の録音は一つの folder に入り、全 ch がそれぞれ mono float32 WAV を持ちます。つないでいない ch も0を書き、長さを揃えます。file 名は `ch-1` からの番号と、開始時の bus / strip と ch、tap の名前から作ります。一つの Recorder の ch につなぐ bus または strip の tap は一つなので、その名前を一度だけ書き、足し合わせる ch の番号を `+` でつなぎ、3 つ以上続く番号を `~` で縮めます。例えば、64 ch の bus `b` の全 ch を一つの ch に足すと `ch-1_bus-b-0~63.wav`、strip `s` の ch 3 の `pre_fader` は `ch-2_strip-s-3-pre_fader.wav` になります。file 名に入れる bus と strip の名前は 64 byte までにし、全てのつなぎ先は `recording.json` が持ちます。構成と説明の file の ch 番号は0から数えます。通常の WAV は IEEE float の fmt と frame 数を持つ fact を含み、32 bit の大きさの上限を超えた file は閉じる時に RF64 になります。一つの ch の file は分割しません。

folder の `recording.json` は開始時刻、sample_rate、各 ch の file と開始時のつなぎ先、録音中のつなぎ先の変更と frame、0を書いた欠けの位置と長さを持ちます。途中の frame と gap は録音開始からの相対位置です。書き込みが追いつかない時も mixer は音を流し、writer は同じ長さの0で録音の時刻を保ちます。書き込みそのものが失敗した時は、その Recorder の録音だけが止まり、状態に理由と file を閉じられたかを返します。

Recorder は録音の準備で `recording.inprogress.json` を一度だけ書き、開始時刻、Recorder の名前、ch 数、各 ch の WAV 名を記録します。Recorder は全 ch の WAV を書き終えて閉じると、`finalized: true` を持つ説明を同じ folder の `recording.json.tmp` に書いて閉じ、`recording.json` の名前へ移して一度だけ公開します。Recorder は公開した説明を読み取り専用の記録として扱います。書き込みや終了処理が失敗した時は、Recorder は状態に理由を示し、書ける範囲で `finalized: false` の説明を公開します。

録音の準備や一括の開始に失敗した時は、Recorder は準備した WAV を先に片付けます。Recorder は、準備で作った録音の folder に作業中の記録だけが残った時に、その記録と空の folder を片付けます。親と子の録音を別々の要求で準備した時も、両方の取り消しが済んだ段階で、準備が作った空の階層を子から親へ片付けます。既存の folder や補足の file は残り、削除できない file が残る録音には作業中の記録が残ります。録音の folder を片付けた後は、同じ名前で録り直せます。

`recording.json` の `files` は ch ごとの `{channel, name}`、`initial_connections` は take の開始位置でのつなぎ先を ch 順に並べた配列です。つなぎ先は `kind` (`bus` / `strip`)、`name`、`channel` を持ち、strip では `position` も持ちます。`routing_changes` は `{frame, connections}`、`gaps` は `{frame, frames}` の配列です。`started_at` は時差付きの時刻、`requested_start_frame` は求めた開始位置、`start_frame` は mixer の frame での実際の開始位置、`frames` は書いた frame 数、`reason` は終了の理由です。切り替えと前の take の終了処理が成功すると、前の take の `start_frame + frames` は次の take の `start_frame` と一致します。

bus の出口と direct out は録音中も変更できます。触れる ch は短く0へ下がって戻り、ほかの ch と録音の長さを保ちます。Recorder の ch 数または directory を変える変更と mixer の作り直しは、対象の録音を止めて file を閉じ、状態に理由を残します。録音中か、録っている folder と停止理由は状態であり、構成や YAML の保存には入りません。

### C ABI と C++ の Recorder 操作

| 操作 | C ABI | C++ の `Mixer` |
|---|---|---|
| 指定した Recorder で録り始める | `ghidorah_mixer_recorders_start_at` | `start_recorder_at(port, name, pre_roll_ms)` または `start_recorders_at(starts, pre_roll_ms)` |
| 指定した Recorder の take を切り替える | `ghidorah_mixer_recorders_switch` | `switch_recorders(starts, pre_roll_ms)` |
| 一つの Recorder を止める | `ghidorah_mixer_recorder_stop_at` | `stop_recorder_with_boundary(port)` |
| 一つの Recorder の状態を読む | `ghidorah_mixer_recorder_state` | `recorder_state(port)` |

録り始めと切り替えでは、C ABI に `ghidorah_recorder_start` の配列と要素数を、C++ に `RecorderStart` の vector を渡します。各要素は、Recorder の `port` と新しい take の `name` を持ちます。名前を空にすると、ghidorah は実際の開始時刻と Recorder の名前を使って名前を作ります。C ABI では `name` に NULL も渡せます。

C ABI の利用者は `out` で受け取った `ghidorah_recording_operation` を `ghidorah_recording_operation_get` で読み、`ghidorah_recording_operation_destroy` で破棄します。C++ は同じ境界と take の情報を `RecordingOperation` として返します。操作結果の `takes` は Recorder の `port` と take の `name` の組を持ち、C ABI の `take_count` はその組の数です。録り始めと切り替えでは、`requested_frame` が求めた開始位置、`frame` が実際に受け付けた境界です。停止では、両方の欄に終了の境界が入り、`takes` は止めた take を示します。

C ABI の `ghidorah_mixer_recorders_start` と `ghidorah_mixer_recorder_stop`、C++ の `start_recorder`、`start_recorders`、`stop_recorder` も使えます。これらの録り始めは 0 ms で行います。境界が必要な場合は表の操作を使います。

C ABI の状態は `ghidorah_recorder_snapshot_get` と `ghidorah_recorder_snapshot_details` で読み、`ghidorah_recorder_snapshot_destroy` で破棄します。利用者は切り替えの準備中に `pending_switch` で次の take の名前を、準備に失敗した場合は `switch_error` で理由を確認できます。停止した take の状態と、切り替えで閉じる take の `previous` の項目は、閉じている間は `closing` を示します。停止後や切り替え後に録音を読む時は、対象の take の状態で `finalized` が真になってから、その take の `recording.json` や WAV を開きます。

## file を mixer の入口として流す

Player の port は input だけを持ち、strip はほかの入口と同じように ch の範囲を選びます。宣言しただけの Player と停止中の Player は 0 を流します。

```yaml
mixer: {sample_rate: 48000}
ports:
  take: {kind: player, input: {channels: 2}}
strips:
  music: {input: take, first_channel: 0, channels: 2}
```

利用者は、動かした mixer の `start_player("take", path)` に、Recorder の録音の folder、または一つの WAV / AIFF の file の path を渡します。folder は `recording.json` の ch 番号の順、単体の file は中の ch の順を使います。ch の数は port の宣言と一致する必要があります。Player の input は sample_rate、sample_format、buffer_ms を持たず、mixer の clock に選べません。file の sample rate が mixer と異なる時は、core の rate の変換を一回行い、clock の補正を加えません。

[遠隔の制御の application](control.md#player-の操作) は、REST とブラウザから Player を宣言して流し始め、止め、状態を読みます。ブラウザの簡易 UI は、strip の左に Player の列を常に示し、列の上で Play / Pause、Stop、Loop と seek を受けます。利用者は列の file を開く icon から WAV または AIFF を選んで upload するか、卓の上端の Recordings の一覧から録音を Player に Load して、列の Play で流し始めます。Group start を選んだ複数の停止中の Player は、卓の上端の Start selected players で一度に流し始められます。

WAV は RIFF、RF64、EXTENSIBLE、AIFF は整数の PCM、AIFF-C は `NONE`、`sowt`、`twos`、`in24`、`in32`、`fl32` / `FL32`、`fl64` / `FL64` を受けます。整数の PCM は 16 / 24 / 32 bit、float は 32 / 64 bit です。`twos` は 16 bit、`in24` は 24 bit、`in32` は 32 bit に限ります。sample rate は 125〜384000 Hz の正の整数です。圧縮した sample、非整数や特殊値の sample rate、AIFF-C の欠けたまたは未知の FVER、種類と bit 数が食い違う file は、理由を返して拒否します。

C++ の操作は `start_player(port, path, loop=false)`、`start_players(vector<PlayerStart>)`、`stop_player(port)`、`player_state(port)` です。`PlayerStart` は port、path、loop を持ちます。一度に指定した Player は、全 ch を同じ mixer の frame から流し始めます。終わりでは既定で止まり、`ended` と停止理由 `end of file` を返します。`loop=true` は頭へ戻って繰り返します。流している Player の再開始は拒否するので、file を替える時は先に止めます。

`PlayerState` は playing、loop、ended、path、reason、sample_rate、start_frame、position_frames、total_frames、gaps を持ちます。sample_rate、position_frames、total_frames は file の rate と frame、start_frame は mixer の frame です。各 gap の frame と frames は、開始後に経過した mixer の frame で、読み込みが間に合わず 0 を流した位置と長さを示します。読み込みが遅れても file の中の位置を進め、遅れて読めた音は流しません。読み込みの失敗は、その Player だけを止めます。状態は構成に入りません。

`pause_player(port)` は位置を保って一時停止し、reason を `paused` とします。同じ path を `start_player` または `start_players` に渡すと、その位置から再開します。`stop_player` は位置を頭へ戻します。EOF で止まった後の Play と、新しい path の Play は頭から流します。一斉の Play は、それぞれの保存した位置から、同じ mixer の frame で再開します。

`seek_player(port, file_frame)` は file の frame で位置を指定し、流しているか一時停止しているかを保ちます。負の位置と全体の長さを超える位置は拒否し、終わりちょうどは受けます。流し始める操作が失敗したままの Player への seek は拒否するので、先に流し始める操作で音の file を読み込みます。別の Reader を controller で準備する間も旧位置の音を流し、準備後に旧音を 5 ms で下げ、次の mixer の block の先頭から新しい位置の音を 5 ms で戻します。5 ms は構成の変更と同じ長さです。disk の読みと旧 Reader の終了待ちを audio の thread へ入れません。C ABI では `ghidorah_mixer_player_pause` と `ghidorah_mixer_player_seek` を使います。

C ABI は `ghidorah_player_input_config`、`ghidorah_player_port_config` と `GHIDORAH_PORT_PLAYER` で宣言し、`ghidorah_mixer_players_start`、`ghidorah_mixer_player_stop`、`ghidorah_mixer_player_state` で操作します。state の snapshot は `ghidorah_player_snapshot_get` で読み、`ghidorah_player_snapshot_destroy` で破棄します。

`ghidorah_player_source_info(path, out)` は、Player と同じ Reader で録音の folder または音の file の header を検査し、`ghidorah_player_source_format` の sample_rate、channels、frames を返します。全ての欄を必ず返し、音を流し始めません。C++ と Python では `player_source_info(path)` が同じ値を `PlayerSourceInfo` として返します。

Player の ch ごとの peak と RMS は、level reader から `GHIDORAH_LEVEL_PLAYER` (Python は `LevelKind.PLAYER`) で読みます。計測する位置は、Player の音を mixer へ渡した後、strip の ch の選択と input gain の前です。strip につながない ch も数え、読む側ごとの間隔で値を返します。

## 試験の音を mixer の経路に流す

`kind: generator` は input 専用の 1 ch の port です。strip が発生器の ch 0 を受け、その strip の send を使って bus に送ります。音は mixer の sample rate で作られます。宣言した直後と停止した発生器の出力は 0 です。

```yaml
mixer: {sample_rate: 48000}
clock: os
ports:
  tone:
    kind: generator
    input: {waveform: sweep, level_dbfs: -24, sweep_start_hz: 80, sweep_end_hz: 16000}
strips:
  calibration: {input: tone, channels: 1}
buses:
  test: {channels: 1}
sends:
  route: {from: {strip: calibration}, to: test}
```

| `input` の欄 | 値 | 既定 |
|---|---|---|
| `waveform` | `sine`、`sweep`、`pink_noise`、`white_noise` | `sine` |
| `level_dbfs` | −96〜0 dBFS。出力 sample の絶対値の上限 | −20 |
| `frequency_hz` | 正弦波の周波数。10 Hz 以上、mixer の sample rate の半分未満 | 1000 |
| `sweep_start_hz`、`sweep_end_hz` | sweep の始めと終わりの周波数。正弦波と同じ範囲。互いに違う値を指定 | 20 Hz、20,000 Hz と mixer の sample rate の 0.45 倍の小さい方 |
| `sweep_seconds` | sweep 一回の長さ。0.05〜60 秒 | 1 |
| `repeat` | sweep を切れ目なく繰り返す時は `true` | `false` |

sweep の周波数は時間に対して対数で変わります。繰り返す sweep は一周ごとに位相を持ち越します。pink noise は 20 Hz 以上で 1 オクターブあたり、white noise は単位周波数あたりの電力が一定です。

mixer を動かしてから発生器を開始します。開始時に正の有限な秒数を指定すると、発生器は開始から mixer が進めた音の長さに上限を設けます。発生器は、停止の操作または port の削除による 5 ms の fade の終わり、一回の sweep の終わり、時間の上限のうち、最も早い位置で止まります。鳴っている間の音量と正弦波の周波数は 5 ms かけて変わり、ほかの設定は次の開始で使います。構成と YAML は発生器の設定だけを保存します。

mixer が遅れた処理をまとめて行っても、音が止まる frame は変わりません。mixer の音の進行が止まると、上限までの時間も fade も進みません。例えば上限が 3 秒で、1 秒分の音を進めた後に中断すると、再開後に鳴るのは残りの 2 秒分までです。中断中に停止を指示した時は、再開後に音量を下げ終えるまで `playing` は `true` のままです。

発生器は `playing` が `true` の間、次の開始を拒否します。停止後に開始を受けると、発生器はまだ出していない前の音を終わりまで出し、新しい開始位置から次の音を出します。短い音を続けて開始し、二つ前の音が残っている場合も、発生器は開始を拒否します。mixer の停止や作り直しで音が止まると、停止理由は構成の変更になります。

mixer を作り直さずに鳴っている発生器の port を外すと、発生器は別の構成変更の完了を待たずに音量を下げます。外した port の名前で状態を読むと、音が止まるまで `playing` は `true` のままです。port の削除で終了位置が早まった場合は、音が止まった時に停止理由が構成の変更になります。終了位置が変わらない場合は、元の停止理由を保ちます。同じ名前で発生器を宣言し直すと、その名前で読めるのは新しい発生器の状態です。

発生器を受ける strip や send を一緒に外すと、mixer は次に処理する block から経路の音量を下げます。そのため、処理待ちの音の末尾が bus に届かないことがあります。sweep の音を終わりまで使う時は、音を受け取る側の処理が終わるまで strip と send を残してください。

C++ の操作は `generator_settings(port)`、`update_generator(port, GeneratorInput)`、`start_generator(port, limit_seconds)`、`stop_generator(port)`、`generator_state(port)` です。更新は指定した欄をまとめて反映します。C ABI は `ghidorah_mixer_generator_settings`、`ghidorah_mixer_generator_update`、`ghidorah_mixer_generator_start`、`ghidorah_mixer_generator_stop`、`ghidorah_mixer_generator_state` を公開します。C からの宣言は `GHIDORAH_PORT_GENERATOR` と `transport.generator.input` を使い、省いた欄の `has_*` を 0 にします。開始で上限を省く時は、C++ では引数を省き、C では `NULL` を渡します。

発生器の状態を示す `playing` は開始時に `true` になり、mixer の clock が音の終了位置まで進むと `false` になります。`elapsed_seconds` は開始から mixer が進めた音の長さを秒で示し、停止後は終了位置での値を保ちます。`reason` は最後に止まった理由です。C と C++ では、まだ止まっていない時の `GHIDORAH_GENERATOR_NONE` と、操作による停止、sweep の終わり、時間の上限、構成の変更を表す `GHIDORAH_GENERATOR_STOPPED`、`GHIDORAH_GENERATOR_SWEEP_FINISHED`、`GHIDORAH_GENERATOR_TIME_LIMIT`、`GHIDORAH_GENERATOR_CONFIGURATION_CHANGED` を返します。

## program の port

program の port は、呼び出し元の memory と mixer の間で音の sample を受け渡します。mixer が OS または音声 device の clock で動く時、program は `input` に音を書き、`output` から処理済みの音を読みます。どちらの方向も、全 ch の sample を一つずつ順に並べた float32 の frame を使います。

次の構成は、16 kHz の mixer に 2 ch の音を書き、strip と bus を通った音を同じ port から読みます。`program-port.yaml` に保存し、`ghidorah check program-port.yaml` で検査できます。network から届く音を program で読む時は、strip の `input` に network の port を指定し、bus の `output` に program の port を指定します。

```yaml
mixer: {sample_rate: 16000}
clock: os
ports:
  app:
    kind: program
    input: {channels: 2, sample_rate: 16000, buffer_ms: 40}
    output: {channels: 2, buffer_ms: 40}
strips:
  voice: {input: app, channels: 2, layout: stereo}
buses:
  main: {channels: 2, layout: stereo, output: app, output_channels: [0, 1]}
sends:
  route: {from: {strip: voice}, to: main}
```

各方向の `buffer_ms` は 20〜1000 ms です。各方向の値を省くと `defaults.program.input.buffer_ms` または `defaults.program.output.buffer_ms` を使い、こちらも省くと 40 ms を使います。`input.sample_rate` を省くと mixer の rate を使います。OS または音声 device の clock で動く mixer は入力の音を mixer の sample rate に変換し、入口の buffer に溜まる音の量に応じて変換の比を調整します。`output` は mixer の sample rate で音を出します。

C ABI では `ghidorah_port_config_init(GHIDORAH_PORT_PROGRAM, &port)` で `ghidorah_port_config` を初期化し、`name` と `transport.program` (`ghidorah_program_port_config`) に使う方向を設定します。`input` は `ghidorah_program_input_config`、`output` は `ghidorah_program_output_config` を指します。各方向で `channels` を指定し、`has_channels` を 1 にします。`sample_rate` と `buffer_ms` を指定する時は対応する `has_*` を 1 にします。使う方向の `has_input` または `has_output` を 1 にし、port を mixer の構成の `ports` に渡します。C++ では `ghidorah::Port` の `transport` に `ghidorah::ProgramPort` を入れ、使う方向に `ghidorah::ProgramInput` または `ghidorah::ProgramOutput` を設定します。

### 音を書き、次の block を読む

`frames` は全 ch をまとめた frame の数で、`channels` は選んだ方向の宣言の ch 数です。mixer を開始してから port の名前を指定します。

| 操作 | C ABI | C++ の `Mixer` |
|---|---|---|
| 入力に書く | `ghidorah_mixer_write_program(mixer, port, samples, frames, channels)` | `write_program(port, samples, channels)` |
| 出力の次の block を読む | `ghidorah_mixer_read_program(mixer, port, samples, frames, channels, timeout_ms, &frames_read)` | `read_program(port, samples, channels, timeout_ms)` |
| 出力から捨てた frame の累計を読む | `ghidorah_mixer_program_output_dropped_frames(mixer, port, &dropped_frames)` | `program_output_dropped_frames(port)` |

書く関数は、入力の `buffer_ms` の長さまでの任意の frame 数を受け、buffer に全部入る時は全 frame をコピーして `GHIDORAH_OK` を返します。全部は入らない時は何も受け付けず、空きを待たずに `GHIDORAH_BUFFER_FULL` を返します。満杯の時は、同じ音を後で書き直します。`buffer_ms` より長い音は、一度には受け付けません。入力と mixer がともに 48 kHz の時、満杯になるまで書き続けると、`buffer_ms` が 40 ms 以上なら、その 2 倍より約 12 ms 多いところまで音が溜まります。上限は既定の 40 ms で 92 ms、最小の 20 ms で 72 ms です。呼び出しが返ったら、渡した領域を使い直せます。mixer は、読む時刻までに届かない音を 0 にします。

program が最初に音を書き、変換が始まってから、mixer は届かない音をその入口の統計の `missing_frames` と `total_missing_frames` に数えます。C では statistics reader の `ghidorah_statistics_reader_read` に port 名と `GHIDORAH_SIDE_INPUT` を渡して読みます。連続した欠けが入口の buffer の長さを超えた時は、`ghidorah_mixer_port_input_gap` の `duration_ms`、または C++ / Python の port の状態の `input_gap.duration_ms` で欠けの長さを読めます。書き込みを止めて欠けが入口の buffer の長さを超えた後は、mixer の起動時と同じように buffer の長さを目安に音を溜め、復帰後に受け付けた音を先頭から一度だけ出します。

読む関数は、次の 1 block の音を領域に書き、`GHIDORAH_OK` と読んだ frame 数を返します。`frames` は mixer の sample rate で 4 ms に当たる frame 数を最も近い整数にした値です。16 kHz では 64 frame です。次の block がまだなければ `timeout_ms` まで待ちます。0 は待たずに確認します。時間切れでは `GHIDORAH_TIMEOUT` を返し、`frames_read` は 0 で、sample の領域は変わりません。

出力は、`buffer_ms` に当たる frame 数 (最も近い整数) を覆う最小の数の block を保持します。例えば 16 kHz、21 ms の設定では、336 frame を覆う 6 block、384 frame (24 ms) を保持します。出力の buffer が埋まっている時に mixer が次の block を出すと、最も古い未読 block を捨てます。次の読み出しは残っている最も古い block から再開します。buffer 内の音の順序は読む間隔で変わりません。C ABI の累計を読む関数は `GHIDORAH_OK` とともに `uint64_t` の `dropped_frames` に frame 数を書き、累計をリセットしません。

C++ の `write_program` は書けた時は `void` で戻り、満杯なら `std::runtime_error` を送出します。`read_program` は読んだ frame 数を返し、時間切れでは `ghidorah::TimeoutError` を送出します。`program_output_dropped_frames` は捨てた frame の累計を戻り値で返します。

### 構成の変更、停止、thread

mixer の停止、port の削除、宣言 (ch 数、入口の sample rate、buffer の長さ) の変更、mixer の作り直しが起きると、その時に待っていた読み出しは理由を返して終わります。その読み出しは変更後の port へ移らず、sample の領域も変えません。C ABI は `GHIDORAH_ERROR` を返し、理由は同じ thread で `ghidorah_last_error()` から読めます。

停止後の読み書きは停止の理由を返します。削除後にその方向を指定すると、C ABI は `GHIDORAH_INVALID_ARGUMENT` と見つからない理由を返します。宣言の変更で同じ名前の port を置き直した後や、mixer を作り直した後は、次の呼び出しから新しい port を使います。port の宣言を保ったまま strip や bus の割り当てを変える時は、buffer の音を保ちます。

同じ port の同じ方向は、一度に一つの thread から呼びます。書き手と読み手は別々の thread で動かせます。読み書きは構成の変更や CLAP の main thread の仕事と並行でき、それらが終わるのを待ちません。mixer を破棄する前に停止し、読み書きを呼ぶ thread の終了を待ってください。

### program を clock にする

構成で `clock: program` を選ぶと、mixer は呼び出し元が渡した音をその thread で処理し、呼び出しごとに渡された frame の数だけ音の位置を進めます。呼び出しがない間は音の位置が止まるので、処理が十分に速ければ、録音済みの音を実時間より速く mixer に通せます。Player、Recorder、試験の音の発生器は、呼び出しが進めた音の位置に従って読み進め、書き、鳴ります。

program の port の `input.sample_rate` は mixer の sample rate と同じ値にします。省略すると mixer の値を使います。この clock を選んだ構成は、音声 device の port と network の port を拒否します。次の構成は 16 kHz の 2 ch の入力を strip と bus に通し、同じ program の port の出力に返します。`program-clock.yaml` に保存できます。

```yaml
mixer: {sample_rate: 16000}
clock: program
ports:
  app:
    kind: program
    input: {channels: 2, sample_rate: 16000}
    output: {channels: 2}
strips:
  voice: {input: app, channels: 2, layout: stereo}
buses:
  main: {channels: 2, layout: stereo, output: app, output_channels: [0, 1]}
sends:
  route: {from: {strip: voice}, to: main}
```

C ABI では `ghidorah_mixer_start`、C++ では `Mixer::start()` で mixer を開始してから、次の関数に入力の音と出力の領域をまとめて渡します。この構成では `write_program` と `read_program` は拒否されます。

| C ABI | C++ の `Mixer` |
|---|---|
| `ghidorah_mixer_process_program(mixer, frames, inputs, input_count, outputs, output_count)` | `process_program(frames, inputs, outputs)` |

C ABI の `inputs` と `outputs` は `ghidorah_program_input_buffer` と `ghidorah_program_output_buffer` の配列です。`input_count` と `output_count` はそれぞれの要素数です。C++ では `ghidorah::ProgramInputBuffer` と `ghidorah::ProgramOutputBuffer` の span を渡します。各要素に port 名、sample の領域、ch 数を指定します。この例では `app` を入力と出力に一つずつ指定します。各領域に `frames * channels` 個の interleaved float32 sample を確保し、出力の領域は他の領域と重ねずに用意します。C++ は span の要素数が `frames * channels` と一致することを検査します。

`frames` は mixer の 1 block (4 ms に当たる frame 数を最も近い整数にした値) の整数倍です。16 kHz では 64 frame、48 kHz では 192 frame が 1 block です。宣言した全ての program の port の向きを、呼び出しごとに一度ずつ渡します。frame 数、port の指定、ch 数が条件を外れた呼び出しや、出力の領域が他と重なる呼び出しは、mixer の音の位置と出力の領域を変えずに拒否されます。呼び手は一度に一つの thread から処理を呼びます。

CLAP の insert を使う場合は、program の CLAP の main thread で mixer の生成、start、stop、構成の変更、plugin の parameter の書き込み、破棄を行い、同じ thread の loop から `ghidorah_mixer_check` または C++ の `Mixer::check()` を呼びます。mixer が受け付けた parameter は、音を処理する呼び出しがない間も `check()` で plugin に渡します。active な plugin が `CLAP_PARAM_REQUIRES_PROCESS` を示す parameter は、その insert が次の呼び出しで処理する最初の block の先頭で、そこまでに受け付けた最新の値を渡します。先に停止や restart で plugin が inactive になった時は、その時に値を渡します。mixer は parameter を渡すためだけに plugin に音を処理させません。

`ahead_blocks` が 1 以上の insert は別の thread で処理します。mixer は呼び出しの中で先行処理が終わるのを待ち、その insert を通る音には `ahead_blocks` block 分の遅延が加わります。内蔵の dynamics などは直前までに処理した音の状態を持ちます。設定の組み合わせごとに mixer を作り直すと、各組を初期状態から試せます。

## clock と録音 device の group

clock は `os`、[`program`](#program-を-clock-にする)、または `{port: 名前, side: input}` / `output` で指した device を選べます。省略時は、strip の記載順で最初の録音 device を使い、そのような strip が無ければ OS を使います。network の出す側は mixer の rate と選んだ clock で block を送ります。device を clock に選んだ mixer は、その device の callback が進んだ分を使い、OS の時刻で送信時刻を決めません。

Windows では、音声 device の録音と再生、OS または device を clock にした mixer の音の処理、network の送受信、CLAP の thread pool の各 thread が、Windows の音声処理の優先度を得るために MMCSS の `Pro Audio` に登録します。`clock: program` では呼び出し元が音を処理し、その thread の優先度を決めます。

MMCSS に登録できる thread の数は、同じ process の他の library や plugin の分を含めて既定で 32 です。上限に達すると、後から登録を試みた thread は元の優先度で処理を続けます。

CLAP の insert で `ahead_blocks` が 1 以上の時、先行処理の thread は MMCSS に登録せず、優先度を `THREAD_PRIORITY_HIGHEST` に設定します。設定に失敗した時は元の優先度で処理を続けます。

録音 device が動作中に音の一部を渡さず、録音の位置を進めることがあります。欠けた長さがその入口の `buffer_ms` 以下なら、mixer は同じ長さの 0 を入れ、後に届いた音を device が示した位置の差どおりに置きます。録音 device が mixer の clock の場合は、clock も欠けた長さだけ進みます。入口の buffer を超える欠けでは、mixer は量を統計と log に示します。その後の音の位置は保証しません。

次の構成は二つの録音 device の clock_group を宣言します。検査は device を開かないので、利用者は実際に mixer を動かす前に device の名前を Windows の一覧から選びます。

```yaml
mixer: {sample_rate: 48000}
clock: {port: capture0, side: input}
ports:
  capture0:
    kind: device
    input: {device: First microphone, sample_rate: 16000, sample_format: pcm16, clock_group: array}
  capture1:
    kind: device
    input: {device: Second microphone, sample_rate: 16000, sample_format: pcm16, clock_group: array}
strips:
  first: {input: capture0, channels: 1, layout: mono}
  second: {input: capture1, channels: 1, layout: mono}
```

mixer は、同じ clock の group の全 device に同じ clock 補正を掛けます。device が渡す音の中にある、device 間の遅れの差の動きは、そのまま残ります。mixer は、buffer の長さが同じ組の録音 device について、音が届いた時刻を使って読み始めの位置を揃えます。まだ音が届いていない device と止まっている device の音は 0 とし、他の device を待たせません。後から読み始める device は、保持している音の範囲で、読んでいる device に位置を合わせます。止まっている間に mixer が 0 の音を置いた録音 device が戻ると、mixer はその device を読んでいるほかの device に合わせて読み始めます。全台が止まって戻った場合は、最初と同じ手順で位置を揃え、音がまだ届かない device を待ちません。位置を揃えるために、読む用意のできた device の音が保持から落ちるまで待つことはありません。buffer の目標量を保って読み続けるために、sample rate の低い device でより長い音が必要になる場合があります。mixer はその device の音を、必要な長さの差だけ古い位置から読み始めます。例えば、mixer の sample rate が 48 kHz で、buffer の長さが 20 ms または 40 ms の時、16 kHz と 48 kHz の device で必要な長さは同じです。device ごとに音が届くまでの遅れの差や、動き続けている device で buffer の長さを超えて音が失われた後の位置の差は残ることがあります。利用者は同じ clock で動く録音 device にだけ同じ group 名を付けます。clock_group は device の input だけが受け、YAML では空の名前を拒否します。group を指定しない device は独立して clock のずれを吸収します。

## CLAP の model を用意する

`ghidorah run` と遠隔の制御の application は、起動時の構成を読んだ後、最初の mixer を作る前に、下表の directory とその下の `.clap` を全て読み込みます。`CLAP_PATH` には Windows では `;`、Linux では `:` で区切って directory を加えられます。さらに、構成中の insert が `path` で指す file を加えます。

| OS | 標準の場所 |
|---|---|
| Windows | `%COMMONPROGRAMFILES%\CLAP`、`%LOCALAPPDATA%\Programs\Common\CLAP` |
| Linux | `$HOME/.clap`、`/usr/lib/clap` |

構成で使わない plugin も読み込むため、insert を一つも置かない時も第三者の code が動きます。同じ正規化済みの path は一回の探索で一度だけ読み、同じ id の別 file にはそれぞれ用意を求めます。plugin が対応する全ての model を用意し、取得済みの有効な物を再利用します。全ての file を一つずつ処理し終えるまで、起動は待ちます。読み込めない file は理由を示して飛ばします。用意できない model がある時は、理由を示して残りを試し、起動を続けます。その model が必要な insert の初期化に失敗すると mixer の生成が失敗します。

自分の program に組み込む時は、CLAP の main thread で、最初の mixer を作る前に `ghidorah_prepare_models` または `ghidorah::prepare_models` を一度呼びます。これらの関数を呼ぶと、model の用意が終わるか中止するまで同じ thread で待ちます。構成の読み込み、mixer の生成、実行中の構成の変更だけでは用意を求めません。起動後に加えた file は、次の起動時に探索範囲に入れば対象になります。

C では `ghidorah_model_callbacks` の `user_data` に自分の値を渡せます。C++ では `ghidorah::ModelCallbacks` の関数にその値を capture できます。全ての callback は省略できます。指定した関数は呼び出した thread で動きます。

| callback | 受け取る内容と返す物 |
|---|---|
| `loading` | 読み込む直前の file の path |
| `skipped` | 読み込みに失敗した path と理由 |
| `progress` | path、model の名前、受信した byte 数、総 byte 数 (不明なら 0) |
| `failed` | path、model の名前、理由の全文。factory 全体の失敗では名前は空文字列 |
| `should_stop` | 中止する時に C は 1、C++ は `true` を返す |

C の callback の第 1 引数は `user_data` です。文字列は UTF-8 で、呼び出しの間だけ有効です。C++ の callback が例外を投げると、host が中止を求め、plugin から戻った後に呼び手へ同じ例外を投げます。C の関数が `GHIDORAH_OK` を返したら、出力の `ghidorah_model_result` を読みます。全てそろった時は `GHIDORAH_MODELS_READY`、失敗がある時は `GHIDORAH_MODELS_FAILED`、中止した時は `GHIDORAH_MODELS_CANCELLED` です。中止は失敗より優先します。C++ の戻り値は順に `ghidorah::ModelResult::ready`、`failed`、`cancelled` です。

## CLAP の insert

利用者は strip と bus の insert に `kind: clap`、`plugin_id`、任意の `path` と `state` を指定します。

```yaml
inserts:
  - name: effect
    kind: clap
    path: /path/to/effect.clap
    plugin_id: com.example.effect
    state: ""
```

`state` は plugin が保存する byte 列です。mixer は、その時の state を標準 base64（RFC 4648 §4）の一つの文字列で書き出します。YAML の文字列には引用符を付け、必要な `=` を末尾に付けます。空白と改行を含む文字列は拒否します。読み込みでは 0〜255 の整数の配列も受け付けます。空の文字列と空の配列は、どちらも plugin の初期設定を使います。v0.19.0 以前の ghidorah は整数の配列だけを読むので、その版へ渡す時は state を整数の配列に直してください。

native は state 拡張の無い plugin と、main の入出力の ch 数を strip / bus に合わせられない plugin を拒否します。

Windows では、mixer は plugin が必要とする DLL を `.clap` ファイルと同じディレクトリでも探します。

利用者が path を省くと、mixer は標準の CLAP directory と `CLAP_PATH` から id を探し、選んだ絶対 path を受理した構成に残します。同じ id が複数の file にあれば、mixer は候補の path とともに構成を拒否します。資源を開かない `check` と構成の parse は plugin を読み込まず、file、id、入出力の整合は mixer の生成と構成変更で検査します。

parameter の `name` と path の末尾は CLAP の parameter id の十進文字列です。一覧は `display_name`、範囲、`writable` と plugin の列挙順を示す `order` を持ちます。書けない出力の parameter も同じ一覧で読めます。一覧は mixer が受け付けた値を返します。plugin が自分で値を変えた時は、その値を受け付けた値として返します。

C ABI の `ghidorah_parameter_info` は、plugin が報告する既定の値を `has_default` / `default_value` で返します。strip、bus、send の組み込みの parameter では、`has_default` は 1 で、`default_value` は構成でその欄を省いた時の値です。EQ の周波数の既定は mixer の sample rate で変わります。bool の parameter では 0 または 1、send の ch の組の gain では、組の `gain_db` を省いた時の値を返し、同じ組を重ねて書いた時は重ねた全体の gain を返します。plugin の parameter かどうかは `entity_kind` で見分けます。

C ABI の `ghidorah_parameter_info` は、CLAP の flag の値を保つ `clap_flags`、module の階層を表す `module`、現在値の文字列 `value_text`、値ごとの文字列 `value_texts` と `value_text_count` も返します。`value_text` は同じ snapshot の `real_value` を変換した文字列で、変換できない時は NULL です。`value_texts` は `double value` と `const char* text` の組で、`STEPPED` の全整数値が 256 個以下の範囲に限り、変換できた値だけを返します。連続値と大きな範囲の配列は空ですが、現在値の文字列は返します。全ての pointer は snapshot の破棄まで有効です。C++ の `ParameterInfo` は同じ内容を所有し、既定値と現在値の文字列を `std::optional`、値ごとの文字列を `std::vector<ParameterValueText>` で返します。plugin による属性と文字列の rescan は、数値が同じでも parameter の revision に反映されます。

CLAP の insert は `ahead_blocks` に 0〜250 の整数を指定でき、既定は 0 です。0 では mixer の音の thread が同期して処理し、動作中の parameter の変更を次の block で渡します。1 以上では別の thread が処理し、指定した数の block 分だけ遅延が増えます。期限に間に合わない結果の位置は 0 になり、遅れた結果を後の時刻へずらして出しません。mixer は、この遅延と plugin が報告する遅延を合算して、bus が send の音を足す前に道の時刻を揃えます。一覧の `ahead_blocks` は指定した数、`latency_frames` は両方を含む遅延を返します。差分で省いた `ahead_blocks` は現在値を保ち、reset は 0 に戻します。OS や音声 device の clock で実 block の処理が続く間、先行処理の worker は、変更を受け付けた後に取り込む最初の実 block の先頭で、その時点の最新の parameter の値を plugin に渡します。

`ghidorah_statistics_reader_read_insert(reader, kind, node, insert, &statistics)` と C++ の `StatisticsReader::read_insert(kind, node, insert)` は、strip または bus の CLAP insert の統計を返します。`queue_full_blocks` は先行の queue に出せなかった block の数、`deadline_missed_blocks` は出した block の結果が期限に間に合わなかった回数、`process_error_blocks` は plugin が音の処理で `CLAP_PROCESS_ERROR` を返した block の数です。失敗した block の insert の出力は 0 になります。各欄は読み手ごとの前回からの増分です。`total_queue_full_blocks`、`total_deadline_missed_blocks`、`total_process_error_blocks` は現在の insert が動き始めてからの累計です。同じ insert の plugin の restart では累計を保ち、insert を作り直すと 0 から始まります。`ahead_blocks: 0` の insert は queue と期限の欄に 0 を返し、処理の失敗の欄には実際の件数を返します。

先行処理の queue と期限の失敗は、原因、strip または bus の名前、insert の名前、発生時刻 `time_ns` を log に出します。記録領域が埋まると、入り切らなかった件数と最初と最後の発生時刻を原因ごとに一行で log に出します。統計はその場合もすべての失敗を数えます。

`CLAP process error` の log は、insert ごとに strip または bus の名前、insert の `name`、件数 `count`、最初と最後の発生時刻 `first_time_ns` と `last_time_ns` を一行にまとめます。失敗が続く間は通常の確認で同じ insert の行を少なくとも 1 秒空けて書き、停止や insert の取り外しで残りの件数を書きます。時刻は OS の単調増加する時間のナノ秒です。

CLAP の insert を持つ mixer のアプリは、mixer の生成、構成変更、state の保存と復元、破棄、plugin の parameter の操作を program の main thread で行います。アプリは同じ thread の loop から `ghidorah_mixer_check` / C++ の `Mixer::check()` を呼び、plugin の main-thread callback、timer、POSIX の file descriptor の通知を処理します。例外と error の文が示す plugin の失敗の理由は、`CLAP insert bus="main" name="effect": ` のように、strip または bus の名前と insert の名前で始まります。ただし、insert か parameter を指定した操作で、指定した insert 自身が失敗した時は、理由だけを示します。状態の `failure_reason` も、理由だけを持ちます。plugin を持たない mixer の controller の操作は、どの thread からでも、一度に一つずつ行えます。

動作中の mixer では、アプリは別の一つの thread から、`set_parameter` で strip、bus、既存の send の内蔵の値を書き、試験の音の発生器の設定変更、開始、停止、Recorder の録り始め、切り替え、停止、Player の再生開始、一時停止、seek、停止を行えます。`update_strip`、`update_bus`、`update_eq`、`update_dynamics` も同じ thread で使えます。アプリはこれらの操作を一度に一つずつ行い、`check`、plugin の parameter の書き込み、state の保存（構成の読み出しと YAML の書き出しを含む）、plugin の native GUI の開閉と並行して呼べます。mixer の生成、開始、停止、構成の変更、破棄とは重ねないでください。Player の seek は plugin の処理を行いません。plugin の再起動やエラーの確認には main thread で `check` を呼んでください。insert の値の操作、`set_parameter_text`、send の入れ替えは引き続き main thread で行います。

C ABI の `ghidorah_insert_config.clap` は `ghidorah_clap_settings` を指します。利用者は `path`、`plugin_id`、`state` と `state_size`、各 `has_*` を渡します。C++ の `Insert.clap` は `ClapSettings` を持ちます。どちらも同じ構成と差分の省略、reset、削除の決まりを使います。

利用者は `ghidorah_mixer_set_parameter_text(mixer, path, text)` で、CLAP の plugin の表示と同じ単位の文字を書けます。plugin の `text_to_value` が文字を数値に変換し、native は `ghidorah_mixer_set_parameter` と同じ検査と反映を行います。変換を持たない parameter、変換できない文字、範囲を外れる変換結果は、値を変えずに `ghidorah_last_error()` で理由を返します。C++ の口は `Mixer::set_parameter_text(path, text)` です。どちらも plugin の main thread で呼びます。

`ghidorah_parameter_snapshot_accepts_text(snapshot, index, &out)` は、同じ snapshot の行の `value_text` を plugin が変換できた時に `out=1`、それ以外では `out=0` を返します。一覧は変換結果を捨て、値を書きません。callback、表示の文字、またはその文字の変換が無い時と、組み込みの parameter、削除された行では 0 です。C++ の `ParameterInfo.accepts_text` は同じ属性を返します。書けるかどうかは `writable` で別に確かめます。属性の変更は parameter の revision に反映されます。

### sidechain の入力に別の音をつなぐ

plugin は、処理する音を受ける main の入力とは別に、参考に聞くための音の入力を持てます。この入力を sidechain の入力と呼びます。たとえばエコー除去の plugin は、mic の音を main の入力で受け、speaker へ出す音を sidechain の入力で聞いて、mic に回り込んだ speaker の音を見分けます。sidechain の入力の数、名前、ch の数は plugin が決めます。sidechain の入力を持たない plugin もあります。

利用者は insert の `keys` に、sidechain の入力ごとに、送り元の strip または bus と、plugin の入力 port の id を書きます。

```yaml
buses:
  tv: {channels: 1, output: speaker, output_channels: [0]}
  mics:
    channels: 4
    inserts:
      - name: aec
        kind: clap
        plugin_id: dev.sync.ghidorah-aec
        ahead_blocks: 8
        keys:
          - {from: {bus: tv}, port_id: 1}
```

この例の `speaker` は、speaker の device へ出す port の名前です。`mics` に集めた 4 ch の mic の音が main の入力に入り、speaker へ出す `tv` の音が sidechain の入力に入ります。エコー除去では、speaker から実際に鳴る音をすべて足し合わせた bus を送り元に選んでください。一部の音だけを渡すと、plugin は残りの音の echo を見分けられません。ghidorah-aec の sidechain の入力は mono なので、`tv` も 1 ch にします。

`ahead_blocks: 8` は、ghidorah-aec を先行して動かす指定です。ghidorah の block は 4 ms で、ghidorah-aec は 16 ms ごとにまとめて計算するので、先行しないと計算が block の期限に間に合わず、音が途切れる事があります。8 block の先行は、plugin 自身の遅れとは別に、`mics` の音を 32 ms 遅らせます。8 は、ghidorah-aec を CPU で計算する時に勧める値です。計算の装置に内蔵 GPU を選ぶ時は、`ahead_blocks: 16` を勧めます。音の遅れは 64 ms になります。内蔵 GPU をほかの program と分け合うと、一回の計算に 32 ms より長く掛かる事があり、8 では音が途切れる事があるためです。

- `from` は `strip` か `bus` のどちらか一つを持ちます。送り元の音は、送り元の send と同じ位置から取り出します。送り元の音の行き先は変わりません
- `port_id` は plugin が決めた入力 port の id です。一覧の insert の `audio_inputs` は、main 以外の入力の id、名前、ch の数を返します。一つの入力につなげる送り元は一つです
- sidechain の入力の ch の数は、送り元の ch の数に合わせます。plugin が合わせられない時と、plugin に無い id を指定した時、mixer は構成を拒否して理由を返します
- `keys` に書かない入力は、つないでいない状態です。mixer は plugin を通常どおり動かし、その入力に無音を渡します
- 送り元の接続が処理の輪を作る時 (plugin を置いた bus 自身を送り元にするなど)、mixer はその接続に 1 block の遅れを入れます。一覧の insert の `keys` は、接続ごとの遅れを `delay_frames` で返します

遠隔の制御の application の画面は、この接続を Sidechain inputs として示します。画面の sidechain の入力は、構成の `keys` に当たります。

### plugin の作者が model の用意に対応する

Windows と Linux の `ghidorah` の archive にある `include/ghidorah/clap-models.h` と CLAP SDK の header を使います。plugin は `clap_entry.get_factory` で `GHIDORAH_CLAP_MODELS_FACTORY_ID` (`org.ghidorah.models/1`) に対し、`ghidorah_clap_models_factory_t` への pointer を返します。model を使わない file は NULL を返します。ghidorah の library への link は不要です。

host は `clap_entry.init` から `deinit` の間に、その file の instance が無い状態で `prepare(factory, host)` を呼びます。plugin は同じ file が提供する全ての plugin に必要な model を確認し、有効な物を再利用し、足りない物を取得します。取得先、照合、変換、保存先は plugin が決めます。別の process が同時に用意する場合も扱ってください。

plugin は、呼ばれた thread で `host->progress` に転送開始時と進行時の量を渡します。失敗した model ごとに `host->failed` に名前と、手動で置く path など利用者が対処できる理由を渡し、残りを試します。転送が進まない間も 100 ms に一度以上 `host->should_stop` を呼びます。中止を求められたら、すでに行っている変換や照合を終え、残りの model の失敗を報告せずに止めます。`prepare` が始めた仕事は全て戻る前に終え、host の pointer を残さず、全てがそろった時だけ `true` を返します。

### plugin から入力の ch ごとに録音元を読む

strip と bus の insert に置いた plugin は、ghidorah の CLAP の host の拡張を使って、main 入力の各 ch がどの録音 endpoint のどの ch から来たかを調べられます。たとえば、複数の mic を一つの bus に集めた時に、plugin は同じ録音 endpoint から来た ch を組にできます。

plugin の作者は、Windows または Linux の `ghidorah` の archive から `include/ghidorah/clap-input-sources.h` を取得してください。CLAP の SDK の header とこの C の header だけで拡張を使えます。ghidorah の library への link は不要です。`ghidorah-protocol` の archive にはこの header は入りません。

plugin は `init()` の中かそれ以降に、拡張の id `GHIDORAH_CLAP_EXT_INPUT_SOURCES` (`org.ghidorah.input-sources/1`) を `host->get_extension()` に渡します。拡張を持たない host は `NULL` を返します。

plugin は、その instance の音の thread で `process()` を実行している間だけ、拡張の `get()` を呼べます。入力 port と ch は、その block の `audio_inputs` の添字と、port 内の ch 番号で指定します。どちらも 0 から数え、main 入力の添字は 0 です。`get()` はメモリの確保も待ち合わせも行わず、main thread の callback を必要としません。

次の C の例では、plugin が `process()` の中で `same_capture_endpoint(host)` を呼びます。main 入力の ch 0 と ch 1 が同じ録音 endpoint から来たと確認できる時だけ、関数は `true` を返します。

```c
#include <stddef.h>
#include <ghidorah/clap-input-sources.h>

static bool same_capture_endpoint(const clap_host_t *host) {
    const ghidorah_clap_host_input_sources_t *sources =
        host->get_extension(host, GHIDORAH_CLAP_EXT_INPUT_SOURCES);
    ghidorah_clap_input_source_t a, b;
    return sources != NULL &&
           sources->get(host, 0, 0, &a) &&
           sources->get(host, 0, 1, &b) &&
           a.endpoint_id == b.endpoint_id;
}
```

その block の録音元が一つの録音 endpoint の一つの ch に定まる時、`get()` は `true` を返し、結果を `ghidorah_clap_input_source_t` に書きます。

| 欄 | 比べ方 |
|---|---|
| `endpoint_id` | 同じ録音 endpoint なら、別々の port から開いても同じ値です。異なる録音 endpoint では値が異なります。値の大小や並びに意味はありません。 |
| `endpoint_channel` | 録音 endpoint の中の 0 から数えた ch 番号です。録音元の ch が変わったかを調べる時は、`endpoint_id` と `endpoint_channel` の組を前の block の組と比べます。 |

複数の録音 ch が混ざるなど、録音元が一つに定まらない時、`get()` は「分からない」ことを `false` で示します。Player、network の入口、試験の音の発生器、program の port から来た ch と、key 入力でも `false` を返します。`false` の時は書き込み先の値が変わりません。残った値を使ったり、録音元が分からない二つの ch を同じ録音 endpoint の組に入れたりしないでください。

`endpoint_id` で指定した録音 device を mixer の作成時に開けない場合も、plugin はその port の各 ch の録音元を読めます。無音の間も、同じ device が復帰した後も、二つの拡張がそれぞれ返す識別は変わりません。

指定した endpoint が一覧にない場合、host は録音と再生を合わせた一覧から backend を調べます。backend が一つに決まれば、host はその backend と指定した ID から識別を求めます。一覧が空の時や、複数の backend がある時は、どちらの拡張の `get()` も `false` を返します。

名前で指定した録音 device が停止し、host が同じ名前の別の録音 endpoint を開き直した場合、buffer に残った元の録音だけを使う block は元の識別を保ちます。新しい録音を初めて使う block からは、録音が無音でも、その port の ch の録音元は分からなくなります。mixer を作り直すか、構成の変更でその port を開き直すまで、この扱いが続きます。

構成の変更や YAML の読み込みで録音元が変わると、plugin は新しい音の最初の block から新しい値を読みます。それより前の block では前の値を読みます。`ahead_blocks` で先行して処理する場合も、値は処理中の block に対応します。host は拒否した構成を値に反映しません。

識別は host を実行しているプロセス内だけで有効です。同じプロセス内では、mixer を作り直しても、同じ録音 endpoint が停止して復帰しても、その endpoint の識別は変わりません。別のプロセスで使うために識別を保存しないでください。

host は、先に通る insert の main 入力の識別を、plugin が報告した遅延の分だけずらして同じ番号の main 出力の ch に引き継ぎます。識別が表すのは host の配線です。先の plugin が ch を混ぜる、並べ替える、音を生成するなどの処理をすると、識別と実際の音の中身が合わないことがあります。利用者は、録音元を読む plugin に必要な ch の対応を保てる順に insert を並べてください。

#### 録音元を plugin の state に保存する

plugin は、host の起動をまたいで録音元を照合する時に、`GHIDORAH_CLAP_EXT_PERSISTENT_INPUT_SOURCES` (`org.ghidorah.persistent-input-sources/1`) を `host->get_extension()` に渡します。拡張の取得と `get()` の呼び方、block との対応、「分からない」となる条件は `org.ghidorah.input-sources/1` と同じです。`org.ghidorah.persistent-input-sources/1` の `get()` は、録音元が分かる時に `ghidorah_clap_persistent_input_source_t` を書きます。

plugin は `endpoint_id` の 16 byte をそのまま保存し、再度取得した値と `memcmp()` などで全 byte を照合できます。録音元の ch まで照合するには、0 から数える `endpoint_channel` も保存して照合します。plugin は、保存した値と同じ ch だと確かめてから、その ch の保存済みデータを使います。

同じ backend の同じ endpoint からは、名前で開いても endpoint の id で開いても、mixer の再構築、host の再起動、OS の再起動の後に同じ値を取得できます。OS の更新や driver の再導入などで OS が endpoint の id を変更した場合、値が変わります。plugin は、以前の値で保存したデータを現在の endpoint のデータとして扱いません。この値は同じ OS インストール内で照合するためのものです。state を別の機器に移した場合、一致は保証されません。

## C ABI の構成と初期化

C ABI は構成を型を持つ struct と配列で受け、JSON の文字列を構成の受け渡しに使いません。利用者は値と対応する `has_*` に 1 を指定します。`*_init` は native の既定を値に埋めますが、既定を埋めただけの欄の flag は 0 にします。引数で渡した sample rate、port の種類、insert の種類の flag は 1 にします。完全な構成の flag が 0 の欄は native の既定を使い、差分の merge では今の値を保ちます。flag が 1 の false、0、空の配列は明示した値です。新しい entity の必須の欄は、native が最後の構成で検査します。

次の C program は、network port を持つ mixer を作り、完全な構成を読み出してそのまま反映します。program は音声 device を使いません。

```c
#include <ghidorah/ghidorah.h>
#include <stdio.h>
#include <stdlib.h>

static void check(ghidorah_status status) {
    if (status != GHIDORAH_OK) {
        fprintf(stderr, "%s\n", ghidorah_last_error());
        exit(1);
    }
}
int main(void) {
    ghidorah_mixer_config config;
    ghidorah_network_side_config input, output;
    ghidorah_port_config port;
    ghidorah_strip_config strip;
    ghidorah_bus_config bus;
    ghidorah_send send;
    uint16_t assignment[] = {0, 1};
    check(ghidorah_mixer_config_init(48000, &config));
    check(ghidorah_network_side_config_init(&input));
    check(ghidorah_network_side_config_init(&output));
    input.address = output.address = "127.0.0.1";
    input.channels = output.channels = 2;
    input.has_address = input.has_port = input.has_channels = 1;
    output.has_address = output.has_port = output.has_channels = 1;
    input.port = 0; output.port = 7001;
    check(ghidorah_port_config_init(GHIDORAH_PORT_NETWORK, &port));
    port.name = "peer";
    port.transport.network.input = &input;
    port.transport.network.output = &output;
    port.has_input = port.has_output = 1;
    check(ghidorah_strip_config_init(&strip));
    strip.name = "voice"; strip.input = "peer"; strip.channels = 2;
    strip.layout = GHIDORAH_STEREO;
    strip.has_input = strip.has_channels = strip.has_layout = 1;
    check(ghidorah_bus_config_init(&bus));
    bus.name = "main"; bus.channels = 2; bus.layout = GHIDORAH_STEREO;
    bus.output = "peer"; bus.output_channels = assignment; bus.output_channel_count = 2;
    bus.has_channels = bus.has_layout = bus.has_output = bus.has_output_channels = 1;
    check(ghidorah_send_init(&send));
    send.name = "mix"; send.from.kind = GHIDORAH_NODE_STRIP;
    send.from.name = "voice"; send.to = "main";
    send.has_from = send.has_to = 1;
    config.ports = &port; config.port_count = 1;
    config.strips = &strip; config.strip_count = 1;
    config.buses = &bus; config.bus_count = 1;
    config.sends = &send; config.send_count = 1;
    config.has_ports = config.has_strips = config.has_buses = config.has_sends = 1;
    config.clock.kind = GHIDORAH_CLOCK_OS; config.clock.has_kind = config.has_clock = 1;

    ghidorah_mixer* mixer = NULL;
    ghidorah_configuration_snapshot* snapshot = NULL;
    ghidorah_apply_result result;
    ghidorah_model_result models;
    check(ghidorah_prepare_models(&config, NULL, &models));
    if (models == GHIDORAH_MODELS_CANCELLED) return 0;
    if (models == GHIDORAH_MODELS_FAILED) fprintf(stderr, "Some models are unavailable.\n");
    check(ghidorah_mixer_create(&config, &mixer));
    check(ghidorah_mixer_configuration(mixer, &snapshot));
    const ghidorah_mixer_config* accepted = ghidorah_configuration_snapshot_get(snapshot);
    check(ghidorah_mixer_apply_configuration(mixer, accepted, 0, &result));
    if (result != GHIDORAH_CHANGE_UNCHANGED) return 2;
    const char* yaml = NULL;
    check(ghidorah_configuration_snapshot_to_yaml(snapshot, &yaml));
    puts(yaml);
    ghidorah_configuration_snapshot_destroy(snapshot);

    /* Fixed EQ merges and resets use the same per-parameter presence flags. */
    ghidorah_eq_parameters eq = {0}, reset_eq = {0};
    eq.peak1.gain_db = 6; eq.peak1.has_gain_db = 1;
    reset_eq.peak1.has_gain_db = 1;
    ghidorah_strip_config edit_strip = {0}, reset_strip = {0};
    edit_strip.name = reset_strip.name = "voice";
    edit_strip.eq = &eq; reset_strip.eq = &reset_eq;
    ghidorah_mixer_config edit = {0}, defaults = {0};
    edit.strips = &edit_strip; edit.strip_count = edit.has_strips = 1;
    defaults.strips = &reset_strip; defaults.strip_count = defaults.has_strips = 1;
    const char* remove_path[] = {"buses", "main", "output"};
    const char* order_path[] = {"strips"};
    const char* order[] = {"voice"};
    ghidorah_configuration_operation operations[] = {
        {GHIDORAH_OPERATION_MERGE, &edit, NULL, 0, NULL, 0},
        {GHIDORAH_OPERATION_RESET, &defaults, NULL, 0, NULL, 0},
        {GHIDORAH_OPERATION_REMOVE, NULL, remove_path, 3, NULL, 0},
        {GHIDORAH_OPERATION_ORDER, NULL, order_path, 1, order, 1}
    };
    check(ghidorah_mixer_apply_patch(mixer, operations, 4, 0, &result));

    ghidorah_statistics_reader* reader = NULL;
    ghidorah_statistics statistics;
    check(ghidorah_mixer_statistics_reader(mixer, &reader));
    check(ghidorah_statistics_reader_read(reader, "peer", GHIDORAH_SIDE_INPUT, &statistics));
    printf("missing=%llu total=%llu\n", (unsigned long long)statistics.missing_frames,
           (unsigned long long)statistics.total_missing_frames);
    ghidorah_statistics_reader_destroy(reader);
    ghidorah_mixer_destroy(mixer);
    return 0;
}
```

`ghidorah_configuration_snapshot_create` は struct の完全な構成を検査して所有する snapshot を作ります。`ghidorah_configuration_snapshot_from_yaml` / `from_file` も資源を開かずに構成を検査します。snapshot の get が返す全ての pointer は snapshot の破棄まで有効で、利用者はそのまま create / apply_configuration に渡せます。呼び出しに渡す側の struct と pointer は、呼び出しの間だけ借用します。mixer は受け付けた値をコピーします。

`ghidorah_device_input_config_init` / `ghidorah_device_output_config_init` は mode、形式、buffer の既定を埋め、device の名前は利用者が指定します。`ghidorah_channel_gain_init`、`ghidorah_clock_config_init`、`ghidorah_insert_config_init`、`ghidorah_eq_parameters_init`、`ghidorah_dynamics_parameters_init` も対応する既定を返します。利用者は、全ての bool の欄に 0 または 1 を指定します。

利用者は `ghidorah_device_input_config` と `ghidorah_device_output_config` の `expected_channels` に見込む ch の数を書き、`has_expected_channels` を 1 にします。初期化直後の flag は 0 です。

## C++ の header で組み立てる

C++ の header は C ABI を包み、構成と読んだ値を所有する型で返します。constructor は渡した値の flag を立てます。利用者が値を直接代入する時は、その値の `has_*` も true にします。空ではない collection は指定した扱いとし、空の collection を明示する時はその `has_*` を true にします。parameter の struct も C と同じ flag を持ちます。次の program は、完全な構成の往復、音を止めない値の反映、作り直しを許すかの選択を示します。

```cpp
#include <ghidorah/ghidorah.hpp>
#include <iostream>
#include <variant>

int main() {
    auto stream = ghidorah::default_stream_config(48000);
    stream.channels = 2;
    ghidorah::MixerConfig config(48000);
    config.clock = {GHIDORAH_CLOCK_OS};
    config.ports = {{"peer", ghidorah::NetworkPort{
        ghidorah::NetworkSide{"127.0.0.1", 0, stream},
        ghidorah::NetworkSide{"127.0.0.1", 7001, stream}}}};
    ghidorah::Strip strip{"voice", "peer", 0, 2};
    strip.layout = GHIDORAH_STEREO;
    strip.has_layout = true;
    strip.eq = ghidorah::default_eq_parameters(48000);
    strip.dynamics = ghidorah::default_dynamics_parameters();
    config.strips.push_back(strip);
    ghidorah::Bus bus{"main", 2, "peer", {0, 1}};
    bus.layout = GHIDORAH_STEREO; bus.has_layout = true;
    config.buses.push_back(bus);
    config.sends = {{"mix", {GHIDORAH_NODE_STRIP, "voice"}, "main"}};

    const auto models = ghidorah::prepare_models(config);
    if (models == ghidorah::ModelResult::cancelled) return 0;
    if (models == ghidorah::ModelResult::failed) std::cerr << "Some models are unavailable.\n";
    ghidorah::Mixer mixer(config);
    auto accepted = mixer.configuration();
    if (mixer.apply(accepted) != GHIDORAH_CHANGE_UNCHANGED) return 1;
    accepted.strips[0].parameters.fader_db = -6;
    if (mixer.apply(accepted) != GHIDORAH_CHANGE_APPLIED) return 2;
    ghidorah::MixerConfig edit, defaults;
    ghidorah::Strip voice("voice"), reset_voice("voice");
    voice.parameters.fader_db = -9; voice.parameters.has_fader_db = 1;
    ghidorah::EqParameters eq{}; eq.peak1.gain_db = 6; eq.peak1.has_gain_db = 1;
    voice.eq = eq; edit.strips = {voice};
    reset_voice.parameters.has_fader_db = 1; defaults.strips = {reset_voice};
    mixer.apply_patch({
        {GHIDORAH_OPERATION_MERGE, edit, {}, {}},
        {GHIDORAH_OPERATION_RESET, defaults, {}, {}},
        {GHIDORAH_OPERATION_REMOVE, {}, {"buses", "main", "output"}, {}},
        {GHIDORAH_OPERATION_ORDER, {}, {"strips"}, {"voice"}}
    });
    accepted = mixer.configuration();
    accepted.sample_rate = 96000;
    std::get<ghidorah::NetworkPort>(accepted.ports[0].transport).output->stream.sample_rate = 96000;
    try {
        mixer.apply(accepted);
        return 3;
    } catch (const ghidorah::RebuildRequiredError& error) {
        std::cout << error.what() << '\n';
    }
    if (mixer.apply(accepted, true) != GHIDORAH_CHANGE_REBUILT) return 4;
    auto reader = mixer.statistics_reader();
    const auto stats = reader.read("peer", GHIDORAH_SIDE_INPUT);
    std::cout << stats.total_missing_frames << '\n' << mixer.to_yaml();
}
```

`MixerConfig` は sample_rate、clock、ports、strips、buses、sends を持ちます。port の transport は DevicePort、NetworkPort、RecorderPort、PlayerPort、GeneratorPort、ProgramPort です。device、network、ProgramPort は input と output の一方または両方、RecorderPort は output (RecorderOutput)、PlayerPort と GeneratorPort は input (PlayerInput、GeneratorInput) を持ちます。RecorderOutput は channels と directory、PlayerInput は channels を持ちます。NetworkSide は address、port、stream、has_sample_rate を持ちます。既定の NetworkSide は rate を継承し、StreamConfig を渡した constructor は明示した rate を使います。DeviceInput / DeviceOutput は device、任意の sample_rate、sample_format、buffer_ms、mode を持ちます。どちらも任意の `expected_channels` を持ち、DeviceInput は clock_group も持ちます。

`MixerConfig::from_yaml` / `from_file` と `config.to_yaml()` は資源を開かずに構成を検査します。`Mixer::from_yaml` / `from_file` と `Mixer(config)` は mixer を作り、port を開きます。`mixer.configuration()` と `mixer.to_yaml()` は受理済みの完全な構成を返します。

OS や音声 device を clock にした mixer が動いている間、構成の読み出し (C ABI の `ghidorah_mixer_configuration` と `ghidorah_mixer_to_yaml`、C++ と Python の `configuration()` と `to_yaml()`、REST の `GET /configuration` と `GET /configuration.yaml`) は、受け付けた CLAP の parameter の値を全ての insert の plugin が受け取るのを待ってから、plugin の state を保存します。待つ時間は普通は次の block までで、上限は全ての insert を合わせて 250 ms です。待つ間に済ませる plugin の restart が長い時は、その分だけ上限を超えます。次の場合は、値が届いていない insert の、その時点の state を返します。

- 250 ms の間に plugin が値を受け取れない時。`CLAP parameter delivery timed out` の log に、その insert の strip または bus の名前と insert の名前を一行で出します
- insert が処理の開始に失敗している時。この insert の値は待ちません
- 待つ間に plugin が音の処理に失敗した時。この insert の値を待つのをやめます

待つ間も音の処理は続きます。plugin が restart を求めている時、mixer は、その restart を待つ間に済ませて値を渡します。restart は plugin の native GUI の window を閉じます。plugin の callback と timer は、待つ間は動かさず、次の `check()` で動かします。`clock: program` の mixer では、値を待たずに state を返します。

## 動いている構成を変える

| 口 | 完全な構成を反映する操作 |
|---|---|
| C ABI | `ghidorah_mixer_apply_configuration(mixer, config, allow_rebuild, &result)` |
| C++ | `mixer.apply(config, allow_rebuild=false)` |
| Python | `mixer.apply_configuration(config, allow_rebuild=False)` |
| REST | `PUT /configuration?allow_rebuild=false` |

差分は C の `ghidorah_mixer_apply_patch`、C++ と Python の `mixer.apply_patch`、REST の `PATCH /configuration` で渡します。merge と reset は完全な構成と同じ struct を使います。merge は書かない値を保ち、reset は flag が 1 の値を既定へ戻します。reset に渡す値そのものは使いません。send の channels は、merge で省くと保持、空にすると接続なし、reset で指定すると native の既定の対応になります。

差分に書かない CLAP の insert の state は、その時の plugin の state を保ちます。完全な構成と、state を書いた差分では、渡された state が、先に受け付けた parameter の値に代わります。native は、渡された state が今の plugin の state と同じなら plugin の instance と処理の状態を保ち、違えば渡された state で新しい instance を作ります。

OS や音声 device を clock にした mixer が動いている間、plugin が受け取っていない parameter の値がある時、native は、構成の読み出しと同じ条件で値の受け渡しを待ってから、今の state を取得して変更を反映します。待つのは、完全な構成、state を書いた差分、構造を変える差分、許された作り直しの差分です。state を書かずに値だけを変える差分、作り直しを許した完全な構成で mixer を作り直す時、作り直しを許さずに拒否する時は待ちません。待つ間に plugin が受け取らなかった値は、渡された state が待つ前の plugin の state と同じ時、後から plugin に届きます。処理の開始に失敗している insert と、待つ間に音の処理に失敗した insert の値も同じ扱いになり、この時は `CLAP parameter delivery timed out` の log が出ません。

`clock: program` の mixer は値を待たずに比べます。値を書く前に読んだ構成へ戻す時は、先に `process_program` でその insert に 1 block 処理させてください。処理させずに渡すと、mixer はその insert の state を今と同じと判定し、書いた値が残ります。

差分が strip の layout を `multi-mono` に変え、同じ差分が pan を書かない時、native は pan を外し、ほかの設定を保ちます。`multi-mono` の strip に pan を書いた差分は拒否します。`multi-mono` から mono か stereo に変えた strip の pan は、既定の 0 です。

remove と order の path は、名前を分割しない要素の配列です。`["ports", "peer", "output"]` は port の出す側、`["buses", "main", "output"]` は bus の出口と ch の割り当てを外す対象です。insert は親の collection と名前を含めて指します。order は対象の列の全ての名前を一度ずつ持ち、strip または insert の設定値と処理の状態を保ちます。native は操作を渡された順に一つの構成へ当て、最後の構成を一度だけ検査します。完全な構成の書き込みは全体の置き換えであり、一覧から外した entity は残りません。

native は同じ構成を unchanged、live の反映を applied、必要な作り直しを rebuilt として返します。C ABI の値は UNCHANGED=0、APPLIED=1、REBUILT=2 です。同じ構成は運転と reader を保ちます。native は作り直しを要する変更を、利用者が許した時だけ作り直し、その間は音が止まります。

C ABI は、許さない作り直しを拒否する時、status に GHIDORAH_INVALID_ARGUMENT、result に GHIDORAH_CHANGE_REBUILD_REQUIRED=4、last_error に理由を返します。他の拒否の result は GHIDORAH_CHANGE_REJECTED=3 です。C++ は専用の `RebuildRequiredError` (`std::invalid_argument` の派生)、Python は同名の `ValueError` の派生で区別します。呼び手は診断文の言い回しを識別に使いません。

native は全体を検査し、受け付けた構成の一部だけを反映しません。新しい資源を開けない時も、native は理由を返して元の mixer を保ち、自動的に作り直しへ切り替えません。mixer の rate と clock の変更も、この作り直しの選択に従います。

live の構成の変更は、変更が触れない音を保ちます。変更が触れる strip と bus は短い時間で 0 に下げ、構成を切り替えた後で戻します。値だけの変更は 5 ms で目標へ移り、構造が同じ物の処理状態を保ちます。変更が触れた strip や bus が内蔵の delay の長さだけ 0 で待つ間も、値の変更はほかの経路に反映され、待っている strip や bus は新しい値で戻ります。呼び出しは準備と受け付けの完了で戻り、音への反映の完了は待ちません。利用者は一つの mixer の controller の操作を直列に行います。

### 構成の差分での EQ の周波数

EQ の周波数の既定は mixer の sample rate で決まります。差分が sample rate を変えると、変更の前の rate の既定と同じ周波数の帯域は、新しい rate の既定に移ります。既定と違う周波数と、同じ差分に書いた周波数は、その値を保ちます。構成は周波数を書いたかどうかを持たないので、既定と同じ値を選んでいた帯域も新しい既定に移ります。保った周波数を新しい rate で使えない時、native は差分の全体を拒否します。完全な構成の書き込みは、書いた周波数をそのまま使います。

## 一覧、値一つの操作、port の状態

CLAP の native GUI は、C ABI の `ghidorah_mixer_open_insert_gui(mixer, kind, node, insert)` と `ghidorah_mixer_close_insert_gui`、C++ の `open_insert_gui(kind, node, insert)` と `close_insert_gui` で開閉します。kind は `GHIDORAH_NODE_STRIP` または `GHIDORAH_NODE_BUS` です。利用者は program の main thread から操作し、同じ thread の loop で `check()` を呼んで window の message を処理します。Windows の desktop に、insert ごとの window を作って plugin の GUI を埋め込みます。GUI の拡張、埋め込み、desktop が使えない時 (Linux を含む) は理由を返して失敗します。insert の一覧の `gui_open` と revision は開閉を示し、構成と YAML は開閉状態を含みません。insert の削除、plugin の restart、mixer の作り直し、停止と破棄で GUI を閉じます。

C ABI の `ghidorah_mixer_configuration_revision(mixer, 0, &revision)` と C++ の `mixer.configuration_revision()` は、plugin を呼ばずに構成の版を返します。plugin が書き込み可能な parameter の値を繰り返し出力する場合など、保存する内容が同じでも構成の版は進むことがあります。利用者が C の第 2 引数を 1、または C++ の引数を `true` にすると、関数は最後に構造を変えたか mixer を作り直した時の版を返します。どちらも起きていない時は最初の版を返します。

C++ / Python の `parameters(after_revision=0)` と C ABI の `ghidorah_mixer_parameters` は、entity と parameter の snapshot を返します。revision が 0 なら全体、それ以外なら前の revision から変わった値と削除を示します。snapshot は名前と配列を所有し、mixer の破棄後も値を保ちます。C は `ghidorah_parameter_snapshot_destroy` で snapshot を破棄します。

strip と bus の entity は layout と構成の channels を返します。strip は input と first_channel、bus は output と output_channels を持ち、出口のない bus は空の名前と割り当てを返します。C の ghidorah_entity_info の文字列と ch の配列は snapshot の破棄まで有効です。C++ / Python はそれらを所有する値へ写します。

insert の entity は parent_kind、parent_name、insert_kind、枠内の order を持ちます。parameter は名前、path、REAL / BOOL の型、範囲、端を含むか、目標値、order を持ちます。path は先頭の `/` を持たず、名前を UTF-8 の一要素として percent encode 済みです。利用者は同じ親の insert を order で並べ、同じ entity の parameter を order で並べます。異なる entity の番号は直接比較しません。

strip の parameter の順は input_gain_db、eq の帯域、dynamics の stage、delay_ms、fader_db、mute、PAN がある時の pan です。bus は input_gain_db、eq、dynamics、delay_ms、fader_db、mute の順です。send は gain_db と ch の組ごとの gain を持ちます。insert の parameter は CLAP plugin が列挙する順です。値は受理した目標値で、移っている途中の係数ではありません。

利用者は C++ の `set_parameter(path, double / bool)`、Python の `set_parameter(path, value)`、C ABI の `ghidorah_mixer_set_parameter` で一つの値を変えます。C は ghidorah_parameter_value に REAL / BOOL と値を入れます。native は、未知の path、型の違い、無効な値を拒否し、設定と revision を保ちます。`update_strip` / `update_bus` は parameter 全体、`update_sends` は send 全体、`update_eq` / `update_dynamics` は指定した strip または bus の固定部品の全設定を変えます。引数は node の種類、名前、parameter で、insert 名を受けません。

`ports()` は port の名前、種類、has_input、has_output の一覧です。C は `ghidorah_mixer_port_count` / `port_at` で同じ情報を読みます。`port_state(name, side)` と `ghidorah_mixer_port_state` は、port が使う channels、receive_port、device / clock_device の状態を返します。初回に開けなかった音声 device の channels は、指定した `expected_channels` です。`clock()` / `ghidorah_mixer_clock` は、選んだ clock と進んだ frame 数を返します。

## EQ と dynamics

YAML と REST の JSON は、strip と bus の `eq` と `dynamics` に設定を書きます。省略時は全帯域と全 stage が off です。insert の枠は CLAP だけを受け付け、内蔵処理を枠に置く構成は固定欄を示して拒否します。C ABI の `ghidorah_strip_config` と `ghidorah_bus_config` の同名の pointer は NULL なら省略、非 NULL なら parameter の struct の `has_*` で指定した欄を渡します。C++ と Python は同名の optional の欄を持ちます。

strip の処理順は、ch の選択、input gain、strip meter、CLAP の insert、EQ、dynamics、delay、fader、mute、PAN、send です。bus の処理順は、send の足し合わせ、input gain、CLAP の insert、EQ、dynamics、delay、fader、mute、bus meter、出口と send です。strip と bus の `input_gain_db` は既定で 0 dB です。動いている間の変更は音を止めずに短い時間で移ります。

`ghidorah_bus_parameters` は `input_gain_db` と `has_input_gain_db` を持ちます。差分の merge でこの欄を省くと今の利得を保ち、reset で指定すると 0 dB に戻ります。

insert の列は kind と任意の name を持ちます。名前を省くと、native は clap の種類の名前を使い、同じ種類の二つ目から -2、-3 と番号を付けます。native は明示名を先に確保し、重なる番号を飛ばします。各 strip / bus の枠は独立して名前を決めます。

EQ は high_pass、low_shelf、peak1、peak2、high_shelf の 5 帯域です。各帯域は enabled と frequency_hz、shelf と peak は gain_db、peak は q を持ちます。high pass は 12 dB/oct です。native の既定は全帯域 off、gain は 0 dB、Q は 1、周波数は mixer の rate を 600、240、48、12、6 で割った値です。

low shelf、peak、high shelf の gain は -24 dB 以上 +24 dB 以下、peak の Q は 0.1 以上 10 以下です。native は、帯域の on/off にかかわらず、YAML の読み込み、組み立て、動いている間の変更で範囲の外の値を拒否し、理由を返します。変更を拒否した mixer は元の設定で音を処理し続けます。一覧は同じ範囲と、両端を含む事を返します。

Dynamics は expander、compressor、makeup、limiter の順に処理し、全 stage の既定は off です。

| stage | 設定と既定 |
|---|---|
| expander | threshold_dbfs=-60、ratio=2、gate=false、attack_ms=5、release_ms=50 |
| compressor | threshold_dbfs=-18、ratio=4、attack_ms=10、release_ms=100 |
| makeup | gain_db=0 |
| limiter | ceiling_dbfs=-1、release_ms=50、attack は 0 |

expander と compressor は全 ch の RMS から一つの gain を決め、全 ch に同じ値を掛けます。gate=true は無限大の ratio に相当します。ratio の数値は有限の 1 以上です。limiter は最大の peak に応じ、先読みせずに ceiling を守ります。on/off と ceiling の変更は 5 ms で移り、移行中の混合した音は新しい ceiling を超えることがあります。dynamics の後の fader や bus の足し合わせは、その dynamics の ceiling の後に作用します。

native は、周波数が有限で 0 より大きく Nyquist より小さい事、EQ の gain と Q が上の範囲内である事、time が有限で 0 以上である事を検査します。native は gain と threshold の有限性、係数の安定性、float32 による表現も検査します。拒否の理由は、`strips.voice.eq.high_shelf.frequency_hz: ` のように strip か bus の名前と欄で始まります。利用者は一覧の範囲を使って値を選び、native は組全体の有効性を判断します。

## meter、統計、device の復帰

LevelReader は登録後または前の読みの後の音を、読み手ごとに独立して数えます。各読みは strip / send / bus / output / player と ch ごとに peak と RMS (dBFS)、samples、exceeded_samples、total_exceeded_samples を返します。strip meter は input gain の後・insert、EQ、dynamics、delay の前、send meter は gain と PAN の後・足し合わせの前、bus meter は insert・EQ・dynamics・delay・fader・mute の後、player meter は strip の ch の選択と input gain の前です。native の無音は -inf で、samples=0 は前の読みから音を記録していない事を示します。

C は `ghidorah_mixer_level_reader`、`ghidorah_level_reader_count` / `read`、`ghidorah_level_reader_destroy` を使います。C++ / Python は `level_reader()` と reader の `read()` を使います。利用者は mixer を作り直した後、新しい運転の level reader を取り直します。以前の reader は以前の運転の記録を保持し、安全に破棄できます。

StatisticsReader は port と向きごとに、missing_frames / late_packets の増分、total_missing_frames / total_late_packets の累計、jitter_margin_ms、device / clock_device の停止と理由を返します。増分は登録後、またはその読み手の同じ port と向きの前の読みの後からの値です。C は `ghidorah_mixer_statistics_reader` と `ghidorah_statistics_reader_read` / `destroy`、C++ / Python は `statistics_reader()` と `read(name, side)` を使います。各累計は現在の counter の履歴の値です。port の資源や入力の read view の live の交代でも、counter は独立して 0 から数え始めます。native の reader はその履歴の交代を識別し、交代した counter だけを 0 を基準に読み、保った履歴の前回値を保ちます。古い履歴の未読の値は新しい履歴へ繰り越しません。各 reader は他の reader の増分を消費しません。

`capture_missing_frames` と `capture_missing_ms` は、録音 device が渡さなかった音の長さの増分です。`total_capture_missing_frames` と `total_capture_missing_ms` は累計です。入口の buffer 以下の欠けを 0 で埋めた場合も、この統計に加わります。読み取りの期限に間に合った 0 は mixer の音として処理され、`missing_frames` は増えません。録音 device の無音状態は、device が実際に渡した音で判定します。

録音 device が渡さなかった音は、`capture loss` で始まる log の行にも出ます。`name` は入口の名前、`time_ns` は欠けが分かった callback の時刻、`missing_ms` は前の行からの欠けの長さ、`since_previous_callback_ms` はその callback と一つ前の callback の間隔です。間隔が普段より長い時と、0 に近い時は、音を読むのが遅れて device の buffer があふれた見込みです。遅れの後は、溜まった音を続けて読むので、間隔が 0 に近くなる事があります。普段と同じ時は、音が device か driver の側で失われた見込みです。短い間に欠けが続くと一行にまとまり、`time_ns` と `since_previous_callback_ms` は最後の欠けの値になります。

network の入口は、宣言した ch の数、sample rate、sample の形式、block の長さと違う packet を音に使いません。C は `ghidorah_protocol_receiver_format_mismatch_statistics`、`ghidorah_mixer_port_format_mismatch_statistics` または `ghidorah_statistics_reader_format_mismatch_read` で `ghidorah_protocol_format_mismatch_stats` を得ます。C++ と Python は受け手の統計、port の状態、統計の読みの `format_mismatch` に同じ値を返します。`packets` は受け手の現在の履歴の累計で、`expected` と `received` は宣言した形式と最後に受けた不一致の形式です。形式は `sample_rate`、`channels`、`sample_format`、`block_frames` を持ちます。fragment と重複は datagram ごとに数え、不正な packet は数えません。C と C++ の `received` は不一致を受けるまで 0、Python は `None` です。network の入口以外では、累計と形式の数値は 0 です。

native の library は、device の停止と復帰、network の入口の port を開き直せない事と復帰、network の出口の送信の失敗と復帰、録音 device が渡さなかった音、入口の音の途切れ、CLAP の先行処理の失敗などの記録 (log) を、process の標準エラーに一行ずつ出します。Python の `contextlib.redirect_stderr` と `sys.stderr` の差し替えは、この出力に効きません。記録を file に残す時は、process の標準エラーを file に向けて起動します (`python -m ghidorah_control mixer.yaml 2> ghidorah.log` など)。Windows の `pythonw.exe` は標準エラーを持たないので、`python.exe` を window なしで起動し、標準エラーに file を渡します。

Windows では、mixer が MMCSS への登録と優先度の設定の結果を標準エラーに出します。`MMCSS clock registration=ok priority=ok` は音の処理の thread で両方が成功した例です。network の入口は `network_input`、出口は `network_output`、CLAP の thread pool は `thread_pool` と表示します。`registration=failed` は登録の失敗、`priority=failed` は登録後の優先度の設定の失敗を示します。

CLAP の先行処理では、`MMCSS ahead_insert registration=skipped priority=highest` が MMCSS への登録を省いて優先度を設定したことを示します。設定に失敗すると `registration=skipped priority=failed` と表示します。登録や優先度の設定に失敗した時は、`error` に Windows のエラー番号が付きます。

CLAP の plugin が渡した文は `CLAP plugin log bus="main" name="effect" severity=error message="Device unavailable"` の形で出ます。strip に置いた insert では `strip="voice"` のように表示します。文が長い時は UTF-8 の文字の境目で切り、改行や制御文字を空白に置き換えます。受けきれなかった文の数は `CLAP plugin log records dropped bus="main" name="effect" count=23` の形でまとめて出ます。plugin の初期化、state の復元、activate、音の処理の開始に失敗した時は、その段で同じ plugin が渡した `error` と `fatal` の文を失敗の理由に添えます。

device が停止前と違う ch の数で戻ると、その device は mixer を作り直すまで止まったままです。名前、停止前と復帰時の ch の数、作り直す必要を、状態の理由と log に示します。ch の数が元に戻っても自動で復帰させません。録音の音は 0、再生へ渡す音は捨て、他の strip と bus の音は処理し続けます。

statistics と level の reader は、どの thread からでも、controller の操作や音の処理と並行に読めます。利用者は一つの reader の読みを直列に行います。mixer の破棄後の statistics の読みは理由付きで拒否されます。利用者が取得済みの構成、snapshot、測定値は、その後も自分の値を保ちます。

mixer は、異なる公称 rate と clock の外の音との間で sample rate と clock のずれを一緒に変換します。buffer は、補間が先読みした後に残る未読量の時間平均の目標です。mixer は、届かなかった音の位置を 0 として時刻を保ち、後から届いた音で差し替えません。network の受け手は、受信中の stream から buffer より長く packet が来なかった時、次の stream を送り手の address と port を問わず受け直します。受信中の stream の packet が届き続けても、音として受け付けられない状態が `buffer_ms` より長く続いた時は、次の新しい packet から同じ stream を受け直し、その音を buffer の長さの遅延になる位置へ置きます。受け直すまでの欠けは 0 で埋め、出力時刻を保ちます。受け直した後も clock のずれが変わり続ける間や、mixer が入力の読み位置を置き直した後は、実際の出力の遅延が buffer の長さと異なることがあります。sample rate の変換は、その後の遅延や、早着で増えた音の量を buffer の長さへ近づけます。

device が止まっても mixer は他の音を続け、止まった入力は無音、出力は捨て読みとして扱います。mixer は同じ名前と mode の device の復帰を試み、clock の device が止まった間は、mixer は経過時間に沿って音を進め、network の出口へは送りません。device の全 ch 数が変わった時は復帰を待ち、異なる数を使うには構成から mixer を作り直します。

network の出口が音を送れない時も、mixer は他の音を続けます。例えば、宛先への経路が消えた時や、firewall が送信を拒んだ時です。mixer は送れなかった block を捨て、次の block からも送信を試みます。送れた block は、失敗が無かった時と同じ位置の音で、捨てた音を後から送ることはありません。失敗してから、失敗の無い送信が 1 秒続くまでの間、出口の統計と状態の `device` は `unavailable` が 1 (Python は `True`) になり、`name` が port の名前、`reason` が最後の失敗の理由を示します。log には、始まりに `network send failed name="<port>" time_ns=<時刻> reason="<理由>"`、終わりに `network send recovered name="<port>" time_ns=<時刻> duration_ms=<続いた時間> failed_blocks=<送れなかった block の数>` を一行ずつ書きます。時刻は mixer の単調 clock の ns です。OS が送信を受け付けた音が相手に届いたかどうかは、この状態では分かりません。

mixer の作成は port を開き、start は callback と worker を開始し、stop は全 callback と thread を止めて socket を閉じます。stop 後の start は新しい運転を作ります。動いている mixer への start は何もせず成功し、音の処理が失敗で止まった mixer への start は、その失敗の理由を返します。C は destroy、C++ は型の破棄、Python は close または with の終了で mixer を破棄します。

mixer の作成と、新しい port を足す変更は、network の入口の port を開けない時に、理由を返して拒否します。作り直しを伴う変更を拒否して元の mixer へ戻る時は、入口の port をほかの program が使い始めていて、開き直せない事があります。この時、mixer はその入口の音だけを 0 として扱い、ほかの音を続け、変更の呼び出しには変更を拒否した理由を返します。mixer は 0.5 秒以内の間隔で同じ番号の port を開き直し、開けた後は届いた音を再び受けます。開けない間は、その入口の port の状態と統計の `device` が、`unavailable`、port の名前、理由を示します。log は、始まりに `network input unavailable name="<port>" reason="<理由>"`、受信の再開に `network input recovered name="<port>"` を一行ずつ示します。

## 内蔵の delay

strip と bus は `delay_ms` に、全ての ch を同じだけ遅らせる時間を ms で指定します。範囲は 0〜3000 ms、既定は 0 ms です。native は有限でない値と範囲の外の値を拒否し、元の構成を保って理由を返します。mixer は時間を sample rate で最も近い整数の frame 数に直します。0 ms は音を変えず、delay の途中で絶対値が 1 を超える float32 の値も保ちます。

mixer は dynamics の後、fader と mute の前に delay を置き、send と出口には delay の後の音を渡します。strip の meter は delay の前、bus の meter は delay の後を測ります。plugin の遅延を揃える処理は、この意図した delay の時間差を消しません。

動作中の時間の変更では、mixer は該当する経路を 5 ms で 0 へ下げ、新しい buffer が満たされた後に 5 ms で戻します。時間を変えない経路は、strip の並べ替えや別の strip の追加でも、delay に溜めた音を保ちます。

入力や insert などの構成を替える時も、mixer は対象の音を 5 ms で 0 へ下げます。mixer は変更前と後の音の境目が plugin の遅延と delay を通り終えるまで 0 を保ち、その後に一つの 5 ms の fade で戻します。plugin の restart でも、その plugin を持つ strip または bus は同じように戻ります。触れない経路は、この待ち時間にも音を流し続けます。

C ABI の `ghidorah_strip_parameters` と `ghidorah_bus_parameters` は `delay_ms` と `has_delay_ms` を持ちます。C++ は同じ struct を `StripParameters` と `BusParameters` として包みます。完全な構成の読み出しと YAML は時間を保ち、差分で省くと今の時間を保ち、reset は 0 ms に戻します。
