# ブラウザ、REST と WebSocket から mixer を操作する

遠隔の制御の application `ghidorah-control` は、ghidorah の mixer と FastAPI の server を同じ process で動かします。利用者は REST とブラウザから値と構成を変え、WebSocket から値の変化と計測を受け取れます。

## 起動する

利用者は [install](install.md) に従って、同じ Release の ghidorah-protocol、ghidorah、ghidorah-control の wheel を Python 3.12 以上の環境に入れます。次の YAML を `mixer.yaml` に保存し、`python -m ghidorah_control mixer.yaml` で起動します。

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
    dynamics: {}
buses:
  main:
    channels: 2
    layout: stereo
    output: peer
    output_channels: [0, 1]
    eq: {}
    dynamics: {}
sends:
  mix: {from: {strip: voice}, to: main}
```

application は server の起動処理 (ASGI lifespan) で構成を読み、mixer を作る前に、[標準の場所と `CLAP_PATH`](mixer.md#clap-の-model-を用意する) の全ての CLAP plugin と、構成が path で指す plugin を読み込みます。構成で使わない plugin も、対応する全ての model を用意します。用意が終わるまで command は HTTP の port を開きません。初回の取得を待つ間は、ブラウザと監視用の HTTP client から接続できません。

端末の log には、読み込む file、model の名前、受信した byte 数、読み込みを飛ばした理由と取得に失敗した理由が出ます。起動中に Ctrl+C を押すと、application は用意を中止して終了します。用意できない model があっても残りを試し、起動を続けます。その model を使う plugin が初期化できない場合は、application が構成を拒みます。動作中の構成変更では model を取りません。

利用者はブラウザで <http://127.0.0.1:8000/> を開きます。別の host から接続する時は、待ち受ける address を指定します。

```sh
python -m ghidorah_control mixer.yaml --host 0.0.0.0 --port 8080 --interval-ms 100
```

application の既定は address 127.0.0.1、port 8000、読取りの間隔 100 ms です。interval-ms は有限の正の数を受けます。application は起動時に mixer を開始し、Ctrl-C で止めて破棄します。利用者は server を一つの process で動かし、認証を持たない application を制御を許す network の範囲で守ります。

application の記録と native の library の記録は、process の標準エラーに出ます。file に残す方法は [mixer の統計と device の復帰](mixer.md#meter統計device-の復帰) にあります。

## REST の口

| method | path | 操作 |
|---|---|---|
| GET | `/parameters` | native の entity、parameter、port の一覧と revision を読む |
| GET | 一覧の parameter の path | 値一つを読む |
| PUT | 一覧の parameter の path | `{"value": 値}` を反映して受理した値を返す |
| GET / PUT | `/sends` | send の接続の list を読む / 全て置き換える |
| GET | `/configuration` | 受理済みの完全な構成を読む |
| PUT | `/configuration?allow_rebuild=false` | 完全な構成を渡し、反映の結果を読む |
| PATCH | `/configuration?allow_rebuild=false` | 構成の差分の操作を一括で渡す |
| GET | `/players`、`/players/<port>` | Player の一覧、または一つの Player の状態を読む |
| POST | `/players/start`、`/players/<port>/start` | 複数、または一つの Player を流し始める ([Player の操作](#player-の操作)) |
| POST | `/players/<port>/stop` | 一つの Player を止める |
| POST | `/players/<port>/pause` | 一つの Player の位置を保って一時停止する |
| POST | `/players/<port>/seek` | `position_frames` で file の中の位置を変える |
| GET | `/generators`、`/generators/<port>/state` | 発生器の状態の一覧、または一つの状態を読む。鳴っている間は、その音の開始の時の設定 (`settings`) と、次の開始で使う設定 (`next_settings`) を含む |
| GET / PATCH | `/generators/<port>/settings` | 発生器の設定を読み、指定した欄を変える |
| POST | `/generators/<port>/start`、`/generators/<port>/stop` | 発生器を開始または停止し、状態を返す |
| GET | `/calibration` | 進行中または最後の測定と、位置ごとの伝わり方の有無を読む |
| POST | `/calibration` | 設定した位置の測定を始める (例 `{"position":"tv"}`、[位置の測定](#位置の測定)) |
| POST | `/calibration/<id>/stop` | 指定した測定の中止を求める |
| POST | `/players/<port>/upload?filename=...` | 音の file を upload して、流す物の情報を返す |
| GET | `/player-sources` | 宣言済みの Recorder の録音を新しい順に読む |
| GET | `/recordings/zip?port=...&name=...` | 一回の録音の全 file を ZIP として download する |
| GET | `/configuration.yaml` | 受理済みの構成を YAML として download する |
| PUT | `/configuration.yaml` | UTF-8 の YAML を反映する |
| GET | `/statistics` | port と向きごとの状態、および port と CLAP insert ごとの統計の累計を読む |

### 完全な構成を読み書きする

CLAP の insert は `kind: "clap"`、`plugin_id`、任意の `path` と `state` を持ちます。`GET /configuration` と WebSocket の構成通知は、その時の `state` を標準 base64（RFC 4648 §4）の一つの文字列で返します。state の byte 列を使うクライアントは、受け取った文字列を base64 でデコードしてください。構成をそのまま書き戻すクライアントは、文字列をそのまま送れます。

`PUT /configuration` と `PATCH /configuration` は、base64 文字列と 0〜255 の整数の配列を受け付けます。base64 文字列には必要な `=` を末尾に付け、空白や改行を含めないでください。空の文字列と空の配列は、どちらも plugin の初期設定を使います。

parameter の path は末尾に CLAP の parameter id を使い、一覧は `display_name` と `writable` を返します。ブラウザの + Inserts は CLAP の追加、path と id の設定、並べ替え、削除を受け、insert の子の window は表示名と書けるかどうかに従って parameter を示します。

利用者は `/strips/<名前>/inserts/<名前>/gui` または `/buses/<名前>/inserts/<名前>/gui` に `PUT {"open": true}` を送り、native GUI を開きます。`false` は閉じる操作です。応答は insert の entity で、`gui_open` が開閉状態を示します。GET /parameters と WebSocket の parameters も、GUI の開閉を revision の変化として返します。GUI は server が動く Windows の desktop に insert ごとの window として開きます。GUI の拡張、埋め込み、desktop が使えない時 (Linux を含む) は 422 と理由を返します。ブラウザの insert の子の window は Open native GUI と Close native GUI、開閉状態、失敗の理由を示します。開閉状態は構成と YAML に書き出しません。

REST の parameter と WebSocket の `parameters` の通知は、既定の値を `default_value` で返します。strip、bus、send の組み込みの parameter では、構成でその欄を省いた時の値です。bool の parameter では 0 または 1 です。CLAP の parameter では、plugin が報告する既定の値です。ブラウザの fader、input gain、PAN、send の level、Delay の knob は、double-click でこの値に戻ります。

REST の parameter と WebSocket の `parameters` の通知は、CLAP の flag の整数値 `clap_flags`、module の階層を表す `module`、現在値の文字列 `value_text`、`{"value": 数値, "text": 文字列}` の配列 `value_texts` を返します。`value` と `value_text` は同じ native snapshot の値です。文字列を得られない時は `value_text=null` とし、数値を保ちます。`value_texts` は、全整数値が 256 個以下の `STEPPED` の範囲で、文字列を得られた値だけを持ちます。連続値と大きな範囲は空の配列です。plugin が数値を変えずに属性や文字列を変えて rescan を求めた時も、同じ WebSocket の通知が変化した parameter を運びます。これらの欄は plugin の情報を表し、部品の種類を返しません。

ブラウザは insert の順だけを変える時、`PATCH /configuration` の order 操作を使います。この操作は、編集画面を開いた時の state を復元せず、動作中の plugin の設定と処理の状態を保ちます。

専用の thread が mixer の生成、開始と停止、構成の読み出しと変更、plugin の parameter の書き込み、native GUI の開閉、破棄を行い、同じ loop から `check()` を周期的に呼びます。CLAP の insert を使う時は、この thread が CLAP の main thread です。plugin の操作と明示の構成の読み出しは、先に始まった plugin の仕事が終わるまで待つことがあります。

application は、strip と bus の入力の gain、fader、mute、PAN、内蔵の処理の値、既にある send の gain (ch の組ごとを含む)、試験の音の発生器の設定変更、開始、停止、Recorder の録り始め、切り替え、停止、Player の再生開始、一時停止、seek、停止を、別の一つの thread で順に受けます。これらの操作は、plugin の callback、restart、native GUI の開閉中、state の保存中にも使えます。Player の操作は file の処理を待つ事があります。parameter の PUT はその操作で受け付けた値を返します。構成の変更や mixer の作り直しが始まっている時は、その終了後に操作を反映します。位置の測定中は、測定のための操作の制限が働きます。HTTP と WebSocket の受信、JSON の変換、送信は ASGI の loop が行います。

CLAP の insert の `ahead_blocks` は 0〜250 の整数で、既定は 0 です。1 以上では plugin が別の thread で処理され、指定した数の block 分だけ遅延が増えます。構成の GET、PUT、PATCH と YAML はこの値を保ち、PATCH の省略は現在値を保ち、reset は 0 に戻します。ブラウザの insert 編集は Ahead blocks で値を変え、insert の子の window は N と合計の遅延を示します。一覧の `latency_frames` は、この遅延と plugin が報告する遅延を含みます。

GET /configuration は、mixer、clock と、ports、strips、buses、sends の行の配列を返します。各行は文字列の name を持ち、YAML の名前を key にする mapping と同じ設定を表します。JSON は名前を値として配列に持つので、数字だけの名前でも strip の順を保ちます。document は全ての設定値と strip / bus の eq、dynamics と delay_ms、insert の parameter、確定した名前、順、宣言した port、選んだ clock、既定の ch の対応を含みます。利用者は GET の body 全体をそのまま PUT に渡せます。 native は同じ名前の行、欠けた名前、未知の欄を理由付きで拒否します。文字列でない name は、collection と行の index を示して型の変換で拒否し、数値を文字列へ読み替えません。[mixer の説明](mixer.md) は、その欄と既定を説明します。

構成は、観測した receive_port、device の実際の channels、統計、generation を含みません。port の input と output は独立した設定を持ち、strip と bus は layout に mono / stereo / multi-mono を持ちます。send は from で strip または bus、to で送り先の bus を指します。send の channels の省略は native の既定の対応、空 list は接続なしです。出口を持たない bus は output と output_channels を省略します。

音声 device の `input` と `output` は、見込む ch の数を JSON の整数 `expected_channels` (1〜64) で任意に受けます。例えば `{"name":"speakers","kind":"device","output":{"device":"USB speakers","expected_channels":2}}` と宣言します。初めて mixer を作る時にこの device を開けない場合、mixer は指定した幅で起動し、録音 port を無音にして再生 port へ渡す音を捨てます。GET と YAML の書き出しは指定した数を返し、停止理由は `/statistics` が返します。ブラウザの port 編集では Input expected channels または Output expected channels に指定します。

次の program は、上の YAML で動いている server から完全な構成を読み、fader の値を変えて PUT します。利用者は base_url を接続先に合わせます。

```python
import json
from urllib.request import Request, urlopen

base_url = "http://127.0.0.1:8000"

def request(method, path, value=None):
    body = None if value is None else json.dumps(value).encode("utf-8")
    headers = {} if body is None else {"Content-Type": "application/json"}
    with urlopen(Request(base_url + path, data=body, headers=headers, method=method), timeout=5) as response:
        return json.load(response)

configuration = request("GET", "/configuration")
voice = next(row for row in configuration["strips"] if row["name"] == "voice")
voice["fader_db"] = -6
result = request("PUT", "/configuration", configuration)
accepted = next(row for row in result["configuration"]["strips"] if row["name"] == "voice")
print(result["result"], accepted["fader_db"])
```

成功した JSON と YAML の PUT は、result、configuration、generation を返します。configuration は GET と同じ完全な document、generation は運転を識別する文字列です。result は次の値です。

| result | 動作 |
|---|---|
| unchanged | 同じ構成なので、mixer、port、reader、revision を変えません |
| applied | native が音を止めずに反映し、generation を保ちます |
| rebuilt | native が必要な作り直しを行い、generation を変えます |

JSON の PUT は allow_rebuild=false が既定です。native が作り直しを要すると判断した時は、server は HTTP 409 と `{"detail": "理由", "rebuild_required": true}` を返し、何も反映しません。利用者が音を止める事を許した時だけ、program は同じ body を allow_rebuild=true で送り直します。無効な設定と資源を開けない失敗は 422 と detail を返します。server はこの区別を native の専用の例外の型で判断し、診断文を照合しません。

明示の構成の読み出し (`GET /configuration` と `GET /configuration.yaml`) は、plugin が state の保存に失敗した時に HTTP 500 を返し、`detail` で insert、plugin、失敗の理由を示します。ほかの native の操作の失敗も、この文書が別の status を定めていない口では 500 と `detail` を返します。ブラウザの Download YAML は、構成を読めない時に、この理由を page の題の横に示します。

[位置の測定](#位置の測定)と競合した変更には、server が `calibration_id` を含む 409 を返します。program は応答の `detail` に従って、音が戻ってから変更を送り直します。

server は構成を native に渡し、既定、正規化、検査と作り直しの判断を native に集めます。native は変更全体を反映するか拒否し、失敗した時は元の mixer を保ちます。port、sample rate、clock の変更も同じ判断に従い、資源を開けない失敗は作り直しへの自動的な切り替えを行いません。PATCH /configuration も同じ native の判断を使います。

### 構成の差分を一括で渡す

PATCH /configuration は operations の配列を受け、操作を配列の順に一つの変更として扱います。merge と reset の configuration は、完全な構成と同じ欄を持ち、必要な欄だけを書けます。merge は key の無い欄を保ち、新しく足す物の省いた欄に既定を使います。reset は書いた欄だけを既定へ戻し、値そのものを使いません。key のある null は拒否します。false、0、空の配列は指定した値です。mixer の sample rate を変える時、EQ の周波数は[差分の決まり](mixer.md#構成の差分での-eq-の周波数)に従います。

次の JSON は、起動の例の voice の固定 EQ と fader を変え、mute を既定に戻し、main の出口を外し、strip の順を指定します。利用者はこの body を Content-Type: application/json で PATCH /configuration に渡します。

```json
{
  "operations": [
    {"op": "merge", "configuration": {"strips": [{"name": "voice", "fader_db": -9, "eq": {"peak1": {"gain_db": 3}}}]}},
    {"op": "reset", "configuration": {"strips": [{"name": "voice", "mute": false}]}},
    {"op": "remove", "path": ["buses", "main", "output"]},
    {"op": "order", "path": ["strips"], "names": ["voice"]}
  ]
}
```

path の各要素は名前全体で、名前の中の `/` を分割しません。port の片側の remove は `["ports", 名前, "input"]` または `"output"`、bus の出口の remove は `["buses", 名前, "output"]` です。order は指定する列の全ての名前を一度ずつ持ちます。send の channels は merge で省くと保持、空の配列なら接続なし、reset で空の配列を指定すると既定の対応です。send の from は `{"strip": 名前}` または `{"bus": 名前}` で付け替えられます。

native は最後の構成を一度だけ検査し、全てを反映するか拒否します。成功の result、configuration、generation、失敗の 422／409、allow_rebuild の選択は PUT と同じです。既存の WebSocket の購読も、受け付けた構成と一覧を追います。拒否した差分は構成と revision を変えません。

### YAML を保存し、読み込む

GET /configuration.yaml は、application/yaml; charset=utf-8 と、`attachment; filename="ghidorah.yaml"` の Content-Disposition で受理済みの構成を返します。network の受ける側に宣言した port 0 は、割り当てられた実際の番号へ置き換えません。計測値と buffer の中身は文書に含めません。

PUT /configuration.yaml は、UTF-8 の YAML の body を受け、必要な時の作り直しを許します。同じ文書は何も変えず、live で反映できる違いは音を止めず、必要な作り直しの間だけ音が止まります。拒否は元の mixer を保ち、理由を返します。application は起動時の file を上書きしません。

```sh
curl http://127.0.0.1:8000/configuration.yaml -o recalled.yaml
curl -X PUT http://127.0.0.1:8000/configuration.yaml \
  -H 'Content-Type: application/yaml' --data-binary @recalled.yaml
```

### 一覧と値一つの操作

GET /parameters は ports、entities、parameters、revision を返します。ports は name、kind、has_input、has_output を持ちます。entity は kind、name、path、親、接続、処理順を持ち、strip と bus は layout と構成の channels も返します。strip は input / first_channel、bus は output / output_channels を示します。出口のない bus は空の名前と空 list を返します。

parameter は entity_kind、entity_name、name、path、type、minimum / maximum、minimum_inclusive / maximum_inclusive、value、order、removed、revision を持ちます。null の bound はその側の制限が無い事を示します。bool の値は JSON の true / false、real は有限の数です。server は型や範囲が違う値に 422 を返し、一覧に該当する path がないと確認した時は 404 を返します。拒否した操作は設定と revision を変えません。[測定中と後始末中の操作](#測定中と後始末中の操作)には、一覧を読む前に拒否する書き込みがあります。

application は、native の path の先頭に `/` を付けて URL にします。path は、名前の中の `/`、`%`、日本語を含めて percent encode 済みです。program は一覧の path をそのまま使い、もう一度 encode しません。上の設定は次の path を返します。

```text
/strips/voice/fader_db
/strips/voice/pan
/buses/main/mute
/sends/mix/channels/0/0/gain_db
/strips/voice/eq/high_pass/frequency_hz
/buses/main/dynamics/compressor/ratio
```

利用者は同じ親の insert を order で並べ、同じ entity の parameter を order で並べます。EQ は high pass、low shelf、peak1、peak2、high shelf、dynamics は expander、compressor、makeup、limiter の順です。strip は input gain、EQ、dynamics、delay、fader、mute、PAN、bus は EQ、dynamics、delay、fader、mute、send は全体の gain と ch の組の gain を順に返します。

GET /sends は、name、source_kind (strip / bus)、source、bus、gain_db、channels の list を返します。この接続用の口は ch の組を source_channel / destination_channel / gain_db で返し、既定の対応も実際の組へ展開します。PUT は list 全体を置き換え、空 list は全てを外します。この口の channels=null は native の既定の対応を指定します。完全な構成の口は channels の省略で既定の対応を保ちます。

## WebSocket と計測

program は `/ws` に接続します。各接続は native の level reader、statistics reader と、parameter の revision を持ちます。各読み手は自分の前の読みからの値を受け、他の接続と REST の読みは、この読み手の前回値を変えません。

| type | 内容 |
|---|---|
| parameters | generation、reset と、REST と同じ一覧の欄です。接続時と作り直し後の reset=true は全体、それ以外は native の revision からの変化です |
| configuration | generation と、GET /configuration と同じ完全な configuration です |
| levels | generation と、player / strip / send / bus / output の ch ごとの levels です |
| generators | generation と、名前、鳴っているか、開始から mixer が進めた音の長さ、最後に止まった理由、鳴っている音の開始の時の設定 (settings)、次の開始で使う設定 (next_settings) を持つ generators の配列です |
| recorders | generation と、名前、録音状態、folder、停止理由、file、欠けを持つ recorders の配列です |
| players | generation と、名前、再生状態、path、位置、停止理由、読み込みの欠けを持つ players の配列です。upload した file の状態は、元の file 名を source_name に持ちます |
| statistics | generation、port と向きごとの状態、および port と CLAP insert ごとの増分と累計です |
| busy | busy が true の間、plugin の設定と構成の操作は、mixer の専用の thread が続けている仕事の終わりを待ちます。generation は持ちません |

受け手は parameters の removed=true の行を一覧から外します。同じ値の複数の変更は最新値にまとまる場合があります。作り直し後は generation が変わり、接続は全体の一覧と新しい運転の level を受けます。同じ構成の書き戻しは generation と reader を保ちます。

application は、専用の thread が plugin の処理や構成の変更を 1 秒を超えて続け、次の操作へ進めない時に、`{"type":"busy","busy":true}` を全ての接続へ送ります。その仕事が、成功でも失敗でも終わると `{"type":"busy","busy":false}` を送ります。途中で接続した program には、接続した時に `true` を送ります。接続した時に待ちが無ければ、`busy` は届きません。この知らせは、ほかの type の message が届かない構成の変更の間も届きます。短い仕事が切れ目なく並び、合わせて 1 秒を超えた時も `true` を送ります。知らせは仕事の種類、plugin の名前、残りの時間を示しません。ブラウザは `true` の間、卓の上端と開いている子の window の下端に `A plugin or configuration is busy. Changes to them will wait.` と示し、接続が切れた時はこの表示を消します。卓を下へ scroll している間、卓の上端の知らせ (接続の切断、待ち、失敗) は画面の上端に留まり、操作中の部品がそこにある時は下端に出ます。

application は全接続で構成の保存を共有します。CLAP の host は、再走査中に parameter の属性を取得できない間も、plugin が求めた flush を行います。process または flush が正常に終わると、host は出力された parameter がその時点で読み取り専用と分かる場合を除いて、state の保存を求めます。前と同じ値を出力した場合や、書き込みの権限がまだ分からない場合も保存を求めます。

停止中の plugin が flush で値を出力し、その flush が終わる前に同じ parameter の参照を消すよう求めた場合も、host は出力を捨てる前に同じ条件で保存を判断します。host は後で属性や値を読み直した時や参照を消した時に、同じ出力について再び保存を求めません。表示の文字だけが変わった時や、出力がないまま参照を消した時も、host は保存を求めません。`check()` は複数の保存の要求を一回にまとめます。application は同じ generation で前に送った構成と同じ内容なら再送を省きます。

application は新しい構造の最初の `parameters` と、その構造を持つ `configuration` を、同じ poll で接続ごとに送ります。port や send を切り替えている間と、新しい構造を初めて保存するまでは、その構造を受け取っていない接続の計測を読む位置を進めません。その接続は、新しい構造と一緒に、待っていた間の計測を受け取ります。

構造を一度公開すると、次の保存が長引く時も、失敗が続く時も、各接続に strip、bus、send、内蔵の処理、plugin の値の変更を `parameters` で知らせ、計測の値を送ります。新しい接続と、構造の変更を受け損ねた接続は、公開済みの構成と今の一覧を一緒に受け取ります。利用者が保存中に fader を動かしても、application は保存を終えた構成を公開し、後の変更を次の保存に反映します。構成の保存に失敗した時は、次の処理で保存を試し直します。

ブラウザ内で次の JavaScript を実行すると、program は同じ server の message を受け取れます。

```javascript
const scheme = location.protocol === "https:" ? "wss:" : "ws:";
const socket = new WebSocket(`${scheme}//${location.host}/ws`);
socket.addEventListener("message", event => {
  const message = JSON.parse(event.data);
  console.log(message.type, message.generation);
});
```

levels の行は kind、name、channel、peak_dbfs、rms_dbfs、samples、exceeded_samples、total_exceeded_samples を持ちます。native の -inf は JSON の null となり、無音を表します。samples>0 と null は記録した無音、samples=0 は前の読みから音を記録していない事を示します。exceeded_samples は前の読みの後の超過数、total_exceeded_samples は運転の累計です。

REST の GET /statistics は、次のように port と向きで状態と累計を返します。

```json
{
  "generation": "run-id",
  "ports": {
    "peer": {
      "input": {
        "channels": 2,
        "receive_port": 49152,
        "total_missing_frames": 1000,
        "total_late_packets": 5,
        "jitter_margin_ms": 20,
        "device": {"unavailable": false, "name": "", "reason": ""},
        "clock_device": {"unavailable": false, "name": "", "reason": ""}
      }
    }
  }
}
```

WebSocket の statistics は同じ階層に、その接続の native reader の missing_frames / late_packets の増分を足します。各累計は、現在の counter の履歴についての値です。port の資源や入力の read view を live で作り直すと、その counter の累計は 0 から始まり、mixer の generation は変わらない場合があります。REST は履歴の識別を返さないため、program は REST の二つの累計を引いて増分とは判断せず、WebSocket の native reader が返す増分を受け取ります。native は交代した counter だけの前回値を 0 として扱い、他の読み手や保った履歴の前回値を変えません。device と clock_device は停止と理由を示し、復帰した後は unavailable が false になります。network の output の device は、音を送れない時に port の名前と理由を示し、失敗の無い送信が 1 秒続くと unavailable が false に戻ります。その間も他の port の音は続きます。

REST と WebSocket は各 port の向きの統計に `format_mismatch` を返します。`packets` は宣言と違う形式の datagram の累計、`expected` と `received` は宣言した形式と最後に受けた不一致の形式です。形式は `sample_rate`、`channels`、`sample_format` (`pcm16`、`pcm24`、`float32`)、`block_frames` を持ちます。不一致を受けるまでは `received` は `null`、network の入口以外では両形式が `null` です。正しい形式の音が来ても履歴は残り、受け手を作り直すと累計は 0 になります。ブラウザの統計の子の window は累計と両方の形式を並べて示します。

REST と WebSocket の `inserts` は、`/buses/main/inserts/effect` のような insert の path をキーにします。`total_queue_full_blocks` は先行の queue に出せなかった block の累計、`total_deadline_missed_blocks` は出した block の結果が期限に間に合わなかった回数の累計、`total_process_error_blocks` は plugin が音の処理で `CLAP_PROCESS_ERROR` を返した block の累計です。処理の失敗は `ahead_blocks` が 0 の時も数えます。plugin の restart では累計を保ち、insert を作り直すと 0 から始まります。REST の利用側は同じ insert が動き続けている間、二回の累計の差で増分を求められます。WebSocket は接続ごとの増分を `queue_full_blocks`、`deadline_missed_blocks`、`process_error_blocks` に出します。失敗の log は mixer が書きます。[CLAP の insert と先行処理](mixer.md#clap-の-insert)

device が停止前と違う ch の数で戻ると、`device.unavailable` は `true` のままで、`device.reason` が前と後の ch の数と mixer を作り直す必要を示します。ch の数が元に戻っても、mixer を作り直すまで復帰しません。

## ブラウザで操作する

画面は Player、試験の音の発生器、strip、bus、出口の順に同じ幅の縦の列を並べます。音の入口である Player と発生器を一つのまとまりとし、各まとまりの間に、卓の外周と同じ金属の枠を示します。strip と bus は縦の fader と、その横の ch ごとの縦の meter を持ち、mute は fader の上にあります。strip の入口は上端、send と bus の出口の割り当ては下端です。出口の列は名前と ch ごとの meter を持ち、Recorder の列は録音の操作と状態も示します。出口の列は fader、mute、insert、send を持ちません。

利用者は Add strip / Add bus で空の状態から列を足し、Edit で ch、layout、strip の入口と範囲を変えます。Remove は列とそれを指す send を一度に外します。+ Inserts は列から子の window を開き、名前を省いた insert の追加、編集、並べ替え、削除を受けます。列は CLAP の insert、EQ、dynamics、Delay の key をこの順に示します。EQ と dynamics の key は、各帯域と stage の parameter を子の window に処理順に示します。

CLAP の plugin が main 以外の入力 (sidechain) を持つ時、insert の子の window は Sidechain inputs に、その入力を一つずつ示します ([sidechain の入力をつなぐ](#sidechain-の入力をつなぐ) を参照)。

各列の + Send は送り先の bus と既定または明示的な ch の組を選びます。send の子の window は値と meter を示し、Edit send から接続と ch の組を編集できます。bus の出口の行は、出口の選択、ch の割り当て、取り外しと、超過数の表示の window を開きます。この window は Apply が受け付けられた後も開いたままで、出口の一覧でいま選んでいる出口の超過数を示し続けます。別の program がこの bus の割り当てか出口を変えると、window も今の値に変わります。まだ Apply していない選択は残り、その間に割り当てが変わっていた時は、Apply は理由を示して何も書き込みません。点灯した send / output の lamp は、接続や割り当てがある事を示します。

External I/O は port の名前、種類、input / output の向きを示します。開いている一覧は、別の program や別の画面が port を足す、変える、外すと、今の port を示します。Recorder は output だけを持ち、ch 数と directory を編集します。Player は input だけを持ち、ch 数だけを編集します。generator は input だけを持ち、波形、音量と、選んだ波形の設定を編集します。空の欄は native の既定を使います。利用者は Add port または Edit port の一つの window で port の宣言を設定し、Remove port で宣言を外します。device の input は Input clock group を受けます。Edit port は実際の受信番号を示し、device の ch 数を Observed channels と表示します。停止中の録音 device の ch 数は Port channels と表示します。Mixer settings は sample rate と clock を変え、network の出す側の rate も同じ構成で揃えます。

ブラウザは完全な構成を読んで編集した値を PUT します。Mixer settings で sample rate を変えた時は、sample rate、clock と network の出す側の rate だけを PATCH で送ります。strip、bus、bus の出口、insert、send、port、mixer の設定を編集する window は、開く時に server から今の構成を読み、読めない時は window の中に理由を示します。この window では、Apply の時に今の構成を読み直し、編集する欄が window を開いた後に変わった場合や対象が無くなった場合は、書き込まずに理由を示します。欄が変わった場合は window を開き直して今の値から編集できます。作り直しを要する 409 を受けた時だけ、ブラウザは音が止まる事を示します。利用者が許した時は今の構成を読み直し、編集する欄を再び比較して、受け付けられる場合は今の構成に編集を当て直した値を true で送ります。利用者が断った時と、native が拒否した時は、画面は元の構成と理由を保ちます。Download YAML は構成を保存し、Load YAML は file または貼り付けた文書を読み、必要な作り直しで音が止まる事を反映前に示します。

各列の Stats は前の読みの後の増分と累計を分け、揺れを吸収できる幅と、device または network の出口の停止の理由を子の window に示します。停止中の列は I/O stopped を示し、復帰すると表示を消します。meter は RMS、peak と保持した peak を示します。device の出力 ch 数は状態から描きます。

利用者は fader と knob を縦に drag し、矢印と Page Up / Page Down でも操作できます。Shift は細かい操作、double-click は native の既定へ戻します。画面は狭い時に列を横へ scroll し、別の program の REST による値と構成の変更にも従います。構成の変更で列が増減しても、keyboard で操作している部品の focus は残り、閉じた window の focus は、その window を開いた button へ戻ります。その時に打っている途中の数値は、送らずに捨てます。開いている insert や send の window は scroll の位置を保ちます。window の中で数値を打っている途中だった時と、操作していた部品が無くなった時は、focus が window の見出しへ移ります。見出しでは、続けて打った数字と Enter は何もせず、Tab で部品へ進め、Escape で window が閉じます。

画面は、server との接続が切れている事と、直近の失敗一件を、開いている window の一番下の行に示します。window を開いていない時は、画面の一番上の行に示します。接続の示しは、つながり直して最初の知らせを画面に反映した時に消え、書き込みが通っても消えません。失敗の示しは、つまみ、switch、選択の一覧などの、部品のそばに理由を出さない失敗について、parameter の名前と理由を示します。示しは、同じ parameter の書き込みが通った時、次の失敗に替わる時、利用者が Dismiss を押した時に消えます。server の応答が届かなかった時は、変更が行われたかもしれない事を示します。値の文字の欄は、欄のそばに理由を示します。応答が届いた時に欄が見えなくなっていれば、この行に示します。

application は HTML、JavaScript、CSS を同じ server から配り、外部の CDN や JavaScript の build の準備を必要としません。

strip と bus の `delay_ms` は、全ての ch に共通する 0〜3000 ms の時間で、既定は 0 ms です。REST の `/strips/<名前>/delay_ms` と `/buses/<名前>/delay_ms` は、一覧で得た path を使って読み書きします。WebSocket は受理した値の変化を知らせます。完全な JSON と YAML は同じ時間を含み、patch の省略は保持、reset は 0 ms への復帰です。

ブラウザの各列は dynamics の後に Delay の button を持ち、子の window で時間を変えます。利用者は knob を操作するか、ms の表示を double click して同じ ms の値を入力します。表示は小数点以下 3 桁に丸め、読み書きする値の精度は保ちます。

### sidechain の入力をつなぐ

sidechain の入力は、plugin が処理する音とは別に、参考に聞くための音の入力です。たとえばエコー除去の plugin は、mic の音を処理し、speaker へ出す音を sidechain の入力で聞いて、mic に回り込んだ speaker の音を見分けます。画面の sidechain の入力は、構成の insert の `keys` に当たります。

CLAP の plugin の insert の子の window は、上側の Sidechain inputs に、plugin が持つ sidechain の入力を一行ずつ示します。plugin ごとの専用の画面も、その上に同じ表示を持ちます。sidechain の入力を持たない plugin の window には、この表示がありません。

- 各行は、plugin が付けた入力の名前、ch の数、送り元の strip または bus を示します。つないだ入力は lamp と青い LCD が点きます
- つないでいない入力は、lamp と LCD が消え、LCD に Not connected と示します。故障の表示ではありません
- Delay は、送り元の音が plugin に届くまでに mixer が入れる遅れです。通常は 0 frames で、送り元の接続が処理の輪を作る時だけ 1 block 分になります
- 別の program が REST で送り元を変えた時も、開いている window の表示が追います

エコー除去の plugin を mic の bus `mics` に置き、speaker へ出す音を bus `tv` に集めている時は、次の順でつなぎます。

1. `mics` の列の CLAP の button を押し、plugin の window を開きます
2. Sidechain inputs の入力 (ghidorah-aec では Reference) の行で Choose source を押します。既につないだ入力の button は Change source です
3. insert の並びを編集する window が開き、その入力の Source の欄が選ばれています。`bus tv` を選びます
4. Apply を押します

送り元には、speaker から鳴る音をすべて足し合わせた bus を選んでください。一部の音だけを渡すと、plugin は残りの音の echo を見分けられません。ghidorah-aec の sidechain の入力は mono なので、`tv` は 1 ch にします。接続を外す時は、同じ window の Sidechain inputs で Remove を押し、Apply を押します。

### ghidorah-aec の専用の画面

遠隔の制御の application は、エコー除去の CLAP の plugin ghidorah-aec (plugin id `dev.sync.ghidorah-aec`、v0.2.0 以降) の insert の子の window に、汎用の部品の代わりに専用の画面を示します。専用の画面は、ほかの insert と同じ parameter の読み書きの口と WebSocket だけを使い、専用の REST の口や設定を持ちません。子の window は汎用の画面より広く開き、利用者は角を掴んで大きさを変えられます。

専用の画面の上側の表示は、次の二つを示します。

- Speaker は、plugin の Reference level (`0x10000`) を −120〜0 dBFS の目盛りに示します。Reference level は、sidechain の入力に届いた speaker の音の RMS です。目盛りの上の線は、expander が働き始める大きさ (Threshold − Reference offset、既定では −42 dBFS) を示します。Ratio が 1 より大きい間、画面はその線より大きい範囲に斜線を引きます。
- Mics は、plugin の `0x20000 + j` と `0x30000 + j` の parameter にある mic の番号 j ごとに一つの枠を示します。画面は、枠の数を ch の数で決め打ちせず、plugin の一覧から決めます。各枠の lamp は、plugin が speaker から mic までの遅れを確かめた後に点きます。点いた lamp は、plugin が最後に初期化された後に、遅れを一度でも確かめた事を表します。今も echo が除けている事や、確かめた後に配線などの音の経路が変わっていない事は表しません。消えた lamp は、echo が残っている事を意味しません。各枠の琥珀色の bar は、expander が音を下げている量を、0 dB から下へ伸びる 0〜48 dB の目盛りで示し、bar の下に数値を示します。見出しは、遅れを確かめた mic の数を示します。

専用の画面は、入力と出力の大きさの差を示しません。その差は話者の声と部屋の雑音を含み、利用者が echo の減った量と読み違えるためです。

専用の画面は、つまみの設定を Input (Input gain) と Expander のまとまりに分け、Mix を持つ版ではその下に Output のまとまりを置きます。Expander のまとまりは Ratio を先頭に置き、Trigger (Threshold、Reference offset、Reference hold) と Response (Knee、Attack、Release、Hold) を続けます。Ratio が既定の 1 の時、expander は音を変えません。この時、画面は expander の lamp を消し、Trigger と Response の設定を暗く示し、開始の線を点線にし、Ratio を 1 より大きくすると残りの expander の設定が効く事を文で示します。利用者は、暗く示した設定も操作できます。この 9 個の設定は汎用の画面と同じ部品を使います。つまみは一覧で得た parameter の path に値を書き、利用者が plugin の表示の文字を double click すると、その場で文字を入力できます。設定の欄は、汎用の画面と同じく plugin の表示の文字を示します。画面が自分で示す数値 (Speaker の大きさ、expander が働き始める大きさ、mic ごとの下げている量) は、小数点以下 3 桁に丸めます。利用者が子の window を狭めると、mic の枠と設定のまとまりは折り返して並びます。

Output のまとまりは、Mix (`0x100B`、ghidorah-aec v0.10.0 以降) のつまみと、何を混ぜるかの短い案内を示します。Mix は、echo を除いた音と元の mic の音を混ぜる割合です。既定の 100 % では echo を除いた音だけが、0 % では元の mic の音だけが、50 % では両方が半分ずつ出ます。0 % に近づけるほど、echo が戻ります。元の mic の音は、Input gain を掛ける前の音です。plugin は、元の mic の音を自分の遅延と同じだけ遅らせるので、二つの音の時刻はそろいます。Mix は音を止めずに変えられ、plugin が報告する遅延も変わりません。plugin が動けない間は、Mix の値にかかわらず、その insert は無音です。Mix を持たない版では、画面はつまみも案内も示しません。

つまみの下には、次の二つの設定を、値を選ぶ button と短い案内で示します。画面は、plugin が各値に付けた名前を button に示します。利用者が button を押すと画面がその値を書き、plugin の今の値の button が押された形になります。その parameter を持たない版では、画面は button も案内も示しません。

- Echo refinement (`0x100A`、ghidorah-aec v0.4.0 以降) は、echo の消え残りを減らす処理の Off と On を選びます。既定は Off です。On にすると、echo の消え残りが減る場合があります。どれだけ減るかと、いつ減るかは、部屋、音、plugin の版で変わります。部屋と音によっては、Off より echo が多く残る事があります。speaker の音に重なる小さい声が、Off より下がる事もあります。使う音で On と Off を聞き比べて選んでください。効く部屋と測った値は、使う版の [ghidorah-aec の公開の説明](https://github.com/sync-dev-org/ghidorah-aec/releases)にあります。音を止めずに切り替えられ、plugin が報告する遅延も変わりません。On にすると、CPU の時間が少し増えます。
- Compute device (`0x1009`、ghidorah-aec v0.3.0 以降) は、計算の装置を CPU と Integrated GPU から選びます。

計算の装置を変えると plugin が始め直され、使えるようになるまで、その insert を通る音が止まります。ghidorah-aec v0.3.0 と v0.3.1 では、Integrated GPU を初めて選んだ時に、十秒ほど掛かる事があります。plugin が始まるまでの間に動かした fader などのほかの操作は、plugin が始まった後に反映されます。Integrated GPU を使えるのは、対応する内蔵 GPU を持つ Windows だけです。Linux で選ぶと、plugin は始まりません。選んだ装置で plugin を始められない時は、音が止まったままになり、理由が Compute device のすぐ下に出ます。plugin が伝えたエラーの詳細もこの理由に含まれ、REST の `GET /parameters` ではその insert の `failure_reason` で読めます。音が戻らない時は、CPU を選びます。CPU を選び直して音を戻せるのは v0.3.1 からで、v0.3.0 では、その後に mixer を作り直す必要があります。

plugin が、この画面に決まった置き場所の無い設定を持つ時 (後の版が設定を足した時など)、画面は一番下の Other settings のまとまりに、その設定を汎用の画面と同じ部品で、plugin が並べる順に示します。plugin が隠すと示した設定 (`HIDDEN`)、名前の無い設定、書けない値は示しません。そのような設定が無い時、画面はこのまとまりを示しません。

子の window の上側に示す Ahead blocks が足りない時は、計算が期限に間に合わず、音が途切れる事があります。insert の編集で、CPU で計算する時は Ahead blocks を 8 (32 ms) に、Integrated GPU で計算する時は 16 (64 ms) にしてください。その分だけ音が遅れます。理由と YAML の書き方は [mixer の設定例](mixer.md#sidechain-の入力に別の音をつなぐ)にあります。

### ghidorah-spatial の専用の画面

遠隔の制御の application は、beamforming の CLAP の plugin ghidorah-spatial (plugin id `dev.sync.ghidorah-spatial`) の insert の子の window に、汎用の部品の代わりに専用の画面を示します。専用の画面は、ほかの insert と同じ parameter の読み書きの口と WebSocket だけを使い、専用の REST の口や設定を持ちません。plugin の parameter id は `種類 × 65536 + 番号` です。画面は、位置、beam、mic の数を ch の数で決め打ちせず、plugin の種類 16、32、48 の parameter にある番号から決めます。子の window は汎用の画面より広く開き、利用者は角を掴んで大きさを変えられます。

専用の画面は、上から次の順に示します。

- 上側の表示は、部屋の雑音の共分散と最新の測定 (種類 4 と 5)、mic の ch ごとの状態 (種類 48) を示します。Measure room noise は種類 3 に 1 を書きます。mic の枠は plugin の表示の文字を示し、使っている ch の lamp を水色に点けます。計算に使える ch が無いと plugin が示す間 (種類 2)、画面は知らせを示します。
- 上側の表示の Mic placement は、mic ごとの高さ、左右、奥行き (種類 52、51、50) を、mic を行、寸法を列にした表で示します。plugin がこの種類を持つ時だけ出ます。設置の時に一度入れる値なので、初めは畳んであり、畳んだままでも、寸法が全部そろった mic の数が見出しに出ます。入れ方は[マイクの寸法を入れる](#マイクの寸法を入れる)のとおりです。
- 上側の表示の Range computation で、立ち位置の範囲を計算する装置を選びます。画面は、plugin が持つ parameter に応じて、[選んだ計算先、いまの計算先、選んだ計算先を使えない理由](#range-computation)を示します。三つとも無い時は、この欄を省きます。
- Positions は、一覧に置いた位置 (種類 16) を、plugin が返す優先の順 (種類 18) で上から並べます。各行は、優先の順を青い LCD に示し、扱いの Keep と Reject (種類 17)、使える伝わり方 (種類 20)、最新の測定の番号と結果 (種類 24 の plugin の表示の文字)、優先の順で計算から外している事 (種類 22) を示します。Add position は種類 16 に 1 を書き、Remove は 0 を書きます。矢印は隣の優先の順を書き、ほかの位置の順は plugin が詰め直します。Measure は種類 19 に 1 を書きます。測定が進んでいる間、Cancel measurement は、その測定の番号を種類 7 に書きます。測れなかった測定の行は、mic の入力の問題 (種類 49) のうち、番号がその測定と同じ物だけを示します。plugin が範囲の点の parameter を持つ時は、位置ごとに点の一覧も示します ([立ち位置の範囲を測る](#立ち位置の範囲を測る) を参照)。
- Beams は、beam k (出力の k 番目の ch) ごとに一つの枠を示し、位置を選ぶ一覧で種類 32 に書きます。plugin がその beam を出せない間、枠の LCD は暗くなり、理由 (位置が無い、位置が一覧に無い、落とす位置、使える伝わり方が無い、優先の順で外している、使える mic の ch が無い) を文で示します。
- Channel tracking は、Disconnect and Reconnect Time (種類 1) を汎用の部品で示します。

専用の画面は試験の音を鳴らさず、`/calibration` の口も使いません。画面は、位置を測る前にその位置で音を鳴らす事と、部屋の雑音を測る前に残す位置の音を止める事を文で示します。範囲の点を持てる plugin では、[範囲を使う時の部屋の雑音の測り方](#範囲を使う時の部屋の雑音の測り方) も示します。始める操作は mic の状態にかかわらず使えます。始められるかは plugin が決め、始められなかった時は結果を Could not start として示します。application が位置を測っている間 ([測定中と後始末中の操作](#測定中と後始末中の操作) を参照) に application が書き込みを拒否すると、画面はその行に拒否の理由を示します。利用者が子の window を狭めると、位置の行、点の行、mic の枠、beam の枠は折り返して並びます。

#### Range computation

画面は、plugin が Range Computation (種類 8) の各値に付けた名前を key に示します。押すと画面がその値を種類 8 に書き、plugin が返した計算先の key が押された形になります。application が key の書き込みを拒否すると、画面は key の下に理由を示します。名前が一つでも欠ける時は、全ての値を選べる汎用の部品に替わります。その部品への書き込みが拒否された時の理由は、ほかの汎用の部品と同じく、子の window の下端に出ます。種類 8 がある時は、どちらの部品でも、計算先を変えたり試し直したりすると、その insert を通る音が短い間途切れる事を、操作の近くに示します。

Now は、いま範囲を計算している装置 (Range Computation in Use、種類 9) を示します。計算先を変えたり試し直したりした直後は、切り替えが済むまで前の計算先を示します。plugin が計算していない時は、値 −1 の表示の文字 `Not computing` が出ます。画面は、選んだ計算先を使えていない理由 (Range Computation Status、種類 10) の値が 1 以上の時だけ、Now とは別の Reason 欄に理由を示します。どちらも plugin の表示の文字です。画面は、plugin が持たない種類の表示を省きます。lamp は Now の横に一つあり、Now が無い時は Reason の横に出ます。

| 理由の値 | lamp と操作 |
|---|---|
| 0 または理由の parameter が無い | Now の値が種類 8 の選択肢にあれば水色に点灯します。選択肢の外の値の時や、種類 8 か 9 が無い時は消えます。 |
| 1 | 用意ができるまで琥珀色で明滅します。 |
| 2 以上 | 選んだ計算先を使えないので、lamp と文字が赤くなります。 |

赤い時は、押された形の key をもう一度押すと、画面が同じ値を書き、plugin がその計算先をもう一度試します。押し直す key の案内には選んだ計算先の名前が出ます。種類 8 が無い時と汎用の部品の時は、押し直す key の案内を省きます。

#### 立ち位置の範囲を測る

話す人の口の高さと左右の位置は、人ごとに変わります。plugin が範囲の点の parameter (種類 25〜28) を持つ時、利用者は、一つの残す位置を、高さと左右を変えて測った複数の点の範囲として持てます。種類 27 を持たない plugin では、専用の画面は点、高さ、左右を示しません。

| 種類 | 中身 | 値 |
|---|---|---|
| 25 | 測った高さ。床から話す人の口まで | 0〜300 cm の整数。初めは 0 で、まだ入れていない事を表す |
| 26 | 測った左右。array の中心から | −200〜200 cm の整数。array に向かって右が正。初めは 0 |
| 27 | 測定を足す先 | なし (0) または位置の番号。初めはなし |
| 28 | その位置へ向く beam が使っている範囲の点の数。書けない出力 | 0 から plugin の上限までの整数。0 は範囲として動いていない |
| 29 | 残す位置ごとに、測った面から mic の側へ何 cm 手前の声まで残すか | 0〜200 cm の整数。初めは 0 (`None`) で、測った面だけを残す |

種類 29 (Keep Nearer By) を持つ plugin では、残す位置の Range に Keep nearer by が出ます。つまみを回すか、値の文字を double click して cm の整数を入れます。手前へ広げる時は、[マイクの寸法を入れる](#マイクの寸法を入れる) の手順で全部の mic の座標を入れてください。範囲が動いているかは、plugin が返す Beam points (種類 28) で確かめます。画面は、手前の面を作れたかどうかを幅や mic の座標から判定しません。

点は、位置自身と、一覧に置かない位置のうち足す先がその位置の物です。plugin は、点と、足す先の位置の両方に使える伝わり方がある時に、その点を使います。plugin は、高さ 0 cm を、まだ入れていないと扱います。

- 高さが 0 cm の足した点は、範囲に使いません
- 位置自身の高さが 0 cm の間は、足した点を全部使わず、位置自身の一点だけを使います。画面は、位置の高さを入れるよう求める知らせを、点の一覧の上に示します
- 足した点の無い位置は、高さが 0 cm でも使います
- 位置自身と同じ高さと左右を入れた点は使わず、位置自身の測定を使います
- 左右の 0 cm は中心を表す正しい値なので、画面は左右の入れ忘れを示しません

測る前に、測る所を決めます。

- 測った面では、点が囲む所だけを範囲にします。位置自身も点の一つです
- 範囲の四つの角と、その間を測ります。角は、左端と右端のそれぞれで、一番低い口と一番高い口です。低い所、高い所、左端、右端を一つずつ測るだけでは、端に立つ背の低い人と高い人が範囲の外に出ます。種類 26 を持たない plugin では、一番低い口と一番高い口と、その間を測ります
- 点の間隔の目安は、範囲の点を使う版の ghidorah-spatial の README を見てください
- plugin は点どうしの差だけを使います。左右の中心は正確でなくてよく、全部の点を同じ線から測ってください

範囲は次の順で測ります。

1. Add position で残す位置を一覧に置き、その位置の Height と Side に、音を鳴らす所の高さと左右を入れます。その所で音を鳴らし、Measure を押します
2. その位置の Add point を押します。画面は使っていない番号を選んで点の一覧に足し、その点の高さの欄へ移ります
3. Height と Side に、音を鳴らす所の高さと左右を入れます。つまみを回すか、値の文字を double click して cm の整数を入力します。Side の横の Left、Center、Right は、array に向かって見た向きを示します
4. その所で音を鳴らし、点の Measure を押します。測れるまで、plugin はこの点を使いません
5. 残りの点も、2 から 4 を繰り返して測ります。見出しは、全部の点のうち使っている点の数を示します。高さを入れていないために使われない点は、数に入らず、その理由を示します。高さを入れれば、測り直さなくても使います。画面は点の高さと左右を比べないので、位置自身と同じ高さと左右を入れた点も、この数に入れます

足した点を持つ位置の見出しの Beam points は、beam が使っている範囲の点の数を、plugin の表示の文字で示します。plugin は、測った点の間を細かく補って範囲を作るので、この数は、測った点の数とは違います。使っている点が二つ以上あるのに数が 0 の時、画面は、範囲が今は動いておらず、beam が位置自身の測定だけを使う事を示します。beam をその位置に割り当てていない時、plugin が範囲を作っている途中の時、範囲の点の数が plugin の上限を超えた時、足した点が全部、位置自身と同じ高さと左右の時に、こうなります。点を変えた直後に出て、すぐ消える事があります。種類 28 を持たない plugin では、画面はこの二つを示しません。

点ごとの行は、高さ、左右、使える伝わり方、最新の測定の番号と結果を示し、測れなかった時は mic の入力の問題も示します。利用者は次の操作もできます。

- 一点だけ測り直す時は、その点の Measure を押します。測れなかった時と Cancel measurement で取り消した時、plugin は前の測定を使い続けます
- 高さと左右は、測定と別に直せます
- Remove point は、その点を範囲から外します。Remove all points は、その位置に足した点を一つずつ全部外します。application が拒否した点は、理由とともに範囲に残ります
- 立ち位置を変えて測り直す時は、Remove all points を押し、位置自身を測ってから、Unused points の点を一つずつ測って Add to range で足します。その間、plugin は位置自身の測定だけを使うので、前の立ち位置の測定は混ざりません

Unused points は、一覧に置いていない番号のうち、次の物を、使われていない理由とともに示します。

- 足す先が無く、使える伝わり方が有るか、測っている途中の番号 (測れた後に Remove point で外した点など)
- 足す先の位置が一覧に無い番号と、足す先が落とす位置の番号

使える伝わり方の無い点 (測る前の点と、一度も測れていない点) を外すと、その点は Unused points に出ず、番号は空きに戻ります。入れた高さと左右は plugin に残るので、次に同じ番号を使う時は、値を確かめてください。

利用者は残す位置を選び、Add to range で足します。最新の測定が測れなかった番号に前の測定が残っている時、button は Add earlier measurement に変わり、画面は、伝わり方が前の測定の物である事を示します。押すと、前の測定が範囲に入ります。もう一度測れると、button は Add to range に戻ります。

Add point は、一覧に無く、足す先が無く、beam に割り当てられておらず、測っている途中でない番号を使い、使える伝わり方の無い番号を先に選びます。空いた番号のどれにも前の測定が残っている時、button は Reuse position n に変わり、押すと Unused points のその番号へ移ります。先に足すと前の測定が範囲に混ざるので、利用者は高さと左右を入れて測ってから Add to range で足します。前の測定が残る番号を測っている間、画面は Add to range を使えなくします。

Add position の一覧は、一覧に置いておらず、足す先も無い番号だけを出し、使える伝わり方の無い番号を先に選んでおきます。範囲の点を位置に変える時は、Remove point で外してから Add position で選びます。残りの番号が全部範囲の点の時は、Add position を押せず、点を外せば番号を使える事を画面が示します。

一覧に置いた位置は、ほかの位置の点になりません。足す先を持つ番号を一覧に置くと、画面は、その設定が効いていない事と、設定を消す Clear setting を示します。

画面は点の情報を自分で持たず、plugin の値だけから一覧を作ります。操作の途中で画面を読み直しても、別のブラウザで開いても、同じ点が出ます。種類 26 を持たない plugin では、左右の欄だけがありません。

#### 範囲を使う時の部屋の雑音の測り方

ghidorah-spatial 0.10.0 以降では、範囲へ向く beam は、部屋の雑音の測定がある時、落とす位置の大きい音と重なった小さい声を、より多く残します。測定が無い時の音は、0.9.0 と同じです。

1. 残す位置と範囲で鳴らしている音を止めます。範囲に人がいない事を確かめます
2. 扱いを Reject にした位置の全部から、同時に、広い帯域の雑音を鳴らします。mic の所で、同じくらいの大きさにそろえます
3. Measure room noise を押し、Latest に結果が出るまで、鳴らし続けます
4. Covariance が Available になった事を見て、構成を保存します

静かな部屋で測ると、この効き目の多くが出ません。測っている間に人が話すと、beam がその声を下げる事があります。範囲を使わない beam だけの時は、試験の音を止め、部屋のいつもの雑音だけを測ります。落とす位置の一覧に無い所から鳴り続ける雑音 (空調の吹き出しなど) は、その所を Reject の位置として一覧に置いて測ると抑えられます。

#### マイクの寸法を入れる

Mic placement の見出しを押すと、表が開きます。値は plugin の表示の文字 (`12.5 mm` など) で、まだ入れていない値は、琥珀色の文字と破線の枠で示します。左右と奥行きの 0 と、高さの 0 は正しい値なので、印を付けません。

試作の plugin は、次の寸法を 0.1 mm 単位の整数で持ちます。画面では mm で読み書きします。

| 種類 | 番号 | 中身 | 値 |
|---|---|---|---|
| 50 | mic | mic の奥行き。立ち位置の伝わり方を測った面が 0 で、mic の側が正 | 0.1 mm 単位の整数、−30,000〜30,000。初めは −30,001 で、まだ入れていない事を表す |
| 51 | mic | mic の左右。array の中心から | 種類 50 と同じ。array に向かって右が正 |
| 52 | mic | mic の高さ。床から | 0.1 mm 単位の整数、0〜30,000。初めは −1 で、まだ入れていない事を表す |

- 値を double click すると、その場で入力の欄に変わります。値を選んでから文字を打っても入力できます。単位は mm で、小数一桁まで入れられます。欄に `12.5` と入れても `12.5 mm` と入れても同じです
- Enter は値を書いて次の mic の同じ寸法へ、Tab は次の寸法へ移ります。最後の mic で Enter を押すと、次の寸法の最初の mic へ移ります。続けて打てば、mouse を使わずに全部の値を入れられます
- 矢印の key は、書かずに隣の値へ移ります。Escape は、入力中の値を捨てます。ほかの所を click しても、入力中の値は書かれません
- 範囲の外の値と、値に直せない文字は、plugin が受け付けません。application が書き込みを拒否した時も同じく、欄を開いたまま理由と入力した値を示します。別の欄に入力を始めていなければ、focus は拒否された欄へ戻ります
- まだ入れていない状態に戻す時は、`Not set` と入れます。大文字と小文字を区別します

表の開閉は、ブラウザの画面を読み直すまで保ちます。寸法は plugin の state に入るので、構成の YAML で保存と読み込みができます。

## Recorder の操作

[Recorder と direct out の設定](mixer.md#mixer-の音を-file-に録る) は、REST の完全な JSON、PATCH と YAML に同じ意味で表れます。Recorder の port は `{"name":"ISO","kind":"recorder","output":{"channels":4,"directory":"recordings"}}`、strip は `"direct_outs":{"input":{"output":"ISO","output_channels":[0]}}` の形です。`pre_fader` と `post_mute` も同じ strip に同時に置けます。

| Method | Path | 内容 |
|---|---|---|
| GET | `/recorders` | `recorders` の配列で全 Recorder の状態を読みます |
| GET | `/recorders/<port>` | 一つの Recorder の状態を読みます |
| POST | `/recorders/<port>/start` | `{"name":"take-01"}`、または自動名の `{}` で録り始めます |
| POST | `/recorders/<port>/switch` | `{"name":"take-02","pre_roll_ms":50}` のように、録音中の Recorder を次の take に切り替えます |
| POST | `/recorders/<port>/stop` | 終了の frame を決め、file を閉じる処理の完了を待たずに状態と操作結果を返します |
| POST | `/recorders/start` | `{"starts":[{"port":"ISO"},{"port":"mix"}]}` の全 Recorder を同じ frame から始めます |
| POST | `/recorders/switch` | `{"starts":[{"port":"ISO","name":"take-02"},{"port":"mix"}],"pre_roll_ms":50}` の全 Recorder を同じ frame で切り替えます |

利用者は path に置く port 名を percent encode します。録り始めと切り替えでは、Recorder ごとの `name` を省くと ghidorah が名前を作ります。いずれの要求も、take の始まりを前に置く長さを JSON の最上位の `pre_roll_ms` に 0〜10,000 ms の整数で渡せます。既定は 0 ms です。0 ms 未満または 10,000 ms を超える値を渡すと、application は要求を受け付けず HTTP 422 を返します。この場合、録音先の準備は始まらず、Recorder の状態は変わりません。求めた位置の音が全ての対象 Recorder に残っていなければ、全てに残る最も古い共通の位置から書き始めます。切り替えでは、前の take は次の take が始まる frame で終わります。

録り始め、停止、切り替えの応答は、disk への書き込みや file を閉じる処理の完了を待たずに返ります。一つの Recorder を指定した応答は状態の各欄に `operation` を加えます。一括操作の応答は `recorders` の状態の配列と `operation` を返します。`operation.takes` は `{port, name}` の配列です。`operation.requested_frame` は求めた位置、`operation.frame` は実際に受け付けた境界です。停止では両方に終了の境界が入り、`takes` は止めた take を示します。

単体でも一括でも、切り替えには全ての対象 Recorder が録音中で、実際に使う共通の境界が各 Recorder の現在の take の開始位置より後にあることが必要です。一つでも条件を満たさなければ、application は要求全体を拒否して HTTP 422 を返します。録音中の Recorder は現在の take を録り続けます。

受け付けた切り替えは、全ての次の take の準備ができた時に成立します。利用者は状態の `pending_switch` で準備中の take の名前を、`take_name` で現在の take の名前を確認できます。一つでも録音先の準備に失敗した時は、全ての Recorder が前の take を録り続け、状態の `switch_error` に理由を示します。

状態の `name` は Recorder の port 名です。状態は `recording`、`folder`、`reason`、`requested_start_frame` (求めた開始位置)、`start_frame` (実際の開始位置)、書き終えた `frames`、`files`、`gaps` も持ちます。各 gap は録音開始からの `frame` と長さ `frames` です。WebSocket は変化後の状態を `type: "recorders"` として送り、既定の読取り間隔で browser が追います。

停止後は `GET /recorders/<port>` で対象の take の状態を読みます。切り替えで閉じる take の状態は同じ応答の `previous` に入ります。閉じている間は対象の take が `closing: true` を示します。利用者は対象の take の `finalized` が `true` になってから、その take の `recording.json` や WAV を開きます。

ブラウザの Recorders は複数の Recorder と録音の名前を選ぶ子の window を開き、Start selected recorders で `/recorders/start` を呼んで同じ frame から録り始めます。既に録っている Recorder は選択から外します。Recorder の列は Recording name (空なら自動名)、Record と Stop、録音中か、録音の folder の名前と停止理由を示します。Recording name に入れた文字は、別の program や別の画面が構成を変えても残り、打っている途中なら続きを打てます。利用者が folder の名前に pointer を重ねると、tooltip は完全な server の path を示します。ch ごとの peak / RMS の meter と、絶対値が1を超えた sample の Interval / Total は、録音前と停止後も続きます。Edit strip で三つの位置ごとに Recorder と各 ch の割り当てを選べ、No Recorder でその位置を外せます。bus から録る時は、bus の出口の子の window で Recorder を選びます。

録音中のつなぎ先の変更は録音を続け、触れる ch を短く0へ下げて戻します。Recorder の宣言の変更と mixer の作り直しは対象の録音を止め、理由を状態に残します。書き込みの遅れは0と欠けの記録、書き込みの失敗は対象の録音の停止と理由として示します。mixer とほかの Recorder は音を流し続けます。

## Player の操作

利用者は External I/O の Add port で種類 `player` と ch 数を選び、Edit strip の Input からその Player と受ける ch の範囲を選びます。REST の宣言は `{"name":"take","kind":"player","input":{"channels":2}}` です。完全な JSON、PATCH と YAML は同じ構成を表し、再生中の path と状態を保存する構成に含めません。

| method | path | 操作 |
|---|---|---|
| GET | `/players` | `players` の配列で全 Player の状態を読む |
| GET | `/players/<port>` | 一つの Player の状態を読む |
| POST | `/players/<port>/start` | `{"path":"music.wav","loop":false}` で流し始める。`loop` の省略は false |
| POST | `/players/<port>/stop` | 一つの Player を止め、位置を頭へ戻して状態を返す |
| POST | `/players/<port>/pause` | 位置を保って一時停止し、状態を返す |
| POST | `/players/<port>/seek` | `{"position_frames":16000}` で file の frame を指定して位置を変える |
| POST | `/players/<port>/upload?filename=...` | 音の file の byte 列を受け、一時 file の情報を返す |
| POST | `/players/start` | `{"starts":[{"port":"take","path":"music.wav"},{"port":"other","path":"recordings/take-01","loop":true}]}` の全 Player を同じ mixer の frame から流し始める |
| GET | `/player-sources` | 宣言済みの Recorder の録音の情報を `sources` の配列で返す |
| GET | `/recordings/zip?port=...&name=...` | 指定した Recorder の一回の録音を ZIP として返す |

program が start に渡す `path` は、server 上の Recorder の録音の folder、または WAV、AIFF、圧縮していない AIFF-C の file を指します。application は相対 path を server の作業 directory から解決します。受ける sample の形式は [Player の説明](mixer.md#file-を-mixer-の入口として流す) に従います。application は ch 数の違い、受けない形式、file を開けない場合に、422 と理由を返します。program は URL の path に置く port 名と query の値を percent encode します。利用者は流す物を替える前に、その Player を止めるか一時停止します。

pause は `playing=false`、`reason: "paused"` を返し、file の中の位置を保ちます。同じ `path` を start に渡すと、Player は保った位置から再開します。別の `path` を渡した時と、終わりに達して止まった後は、Player は頭から流します。seek は整数の `position_frames` を file の sample rate の frame として受け、流しているか一時停止しているかを保ちます。application は負の位置と全長を超える位置を 422 と理由で拒否し、全長と同じ位置は受けます。

upload の呼び手は、元の file 名を `filename` の query に、file の生の byte 列を request body に置きます。呼び手は、例えば `Content-Type: application/octet-stream` で file の byte 列を送れます。application は body を一時 file に書き、Player が受ける形式と ch 数に合うかを検査します。応答は一時 file の `path`、元の file 名 `name`、`kind: "upload"`、`channels`、`duration_seconds` です。呼び手は返された `path` を start に渡して流し始めます。application は受けない file を 422 と理由で拒否して一時 file を消し、受け入れた file は、その Player で別の物の流し始めが成功した時と application の停止時に消します。

`GET /player-sources` は、宣言済みの Recorder の directory にある一回の録音の folder を、録り始めの新しい順に返します。各行は `path`、`name`、`kind: "recording"`、`started_at`、`duration_seconds`、`channels`、`selectable`、`reason`、`recorder_port`、`downloadable`、`download_url` を持ちます。application は読めない録音にも理由を付け、読めない時刻、長さ、ch 数を null で返します。録音中の行は `selectable=false`、`downloadable=false` と理由を持ちます。

application は、一覧と ZIP の要求ごとに、最後に保存できた構成から一度だけ Recorder の directory を選びます。新しい構成の保存に成功すると、次の要求から新しい宣言を使います。一覧、ZIP、Player の start は、最終の説明 `recording.json` を読み、録音を使えるか判断します。一覧は、`recording.inprogress.json` だけがある録音を、閉じ終えていない録音として表示します。作業中の録音、`finalized` が偽の録音、説明を読めない録音への ZIP は 409、Player の start は 422 と理由を返します。application は、`finalized` の欄が無い以前の形式の完全な説明を、確定済みの録音の説明として扱います。

`GET /recordings/zip` は、query の `port` に Recorder の port 名、`name` に一回の録音の folder 名を受けます。application は、その録音の ch ごとの WAV、`recording.json`、補足の file を圧縮しない ZIP にして、`Content-Type: application/zip`、`Content-Disposition: attachment` とともに順に渡します。application は録音の folder の直下にある作業用の file `recording.inprogress.json` と `recording.json.tmp` を ZIP の対象から除きます。同じ名前の補足 folder の中の file は ZIP に含めます。ZIP 内の file 名は録音の folder を基準とする相対 path です。

各 file は、親の directory を順にたどって最初に説明の file `recording.json` または作業中の記録の file `recording.inprogress.json` が見つかる folder の録音に属します。application は、配下にある別の録音の file と、その file を指す link を ZIP の対象から除きます。別の録音の保存先も Recorder の directory として宣言してあれば、一覧にはその録音の行も出ます。application は Recorder の directory の外を指す録音名や、録音の folder の外を指す file を 422 と理由で拒否します。

application は ZIP に入れる file を一つずつ開き、その名前が開いた file を指すことと、その file が選んだ録音に属することを確かめてから、同じ file を読みます。子の録音の準備を取り消して同名で始め直しても、親の ZIP に子の file は入りません。application は、調べられない補足の file や開けない補足の file を省きます。配下の folder の中身や、どの録音に属するかを確認できない場合も、その folder を省きます。

選んだ録音の `recording.json` と、そこに記載された全 ch の WAV は必須です。application は、選んだ録音の folder で file の一覧を取得できない場合も、必須の file を名前で探します。ch の WAV の欠落が送信前に分かれば application は 409 を返し、送信中に分かれば送信を中断します。

各 Player の状態は `name`、`playing`、`loop`、`ended`、`path`、`reason`、`sample_rate`、`start_frame`、`position_frames`、`total_frames`、`gaps` を持ちます。upload した file を指す状態は、元の file 名を `source_name` に持ちます。位置と全長は file の sample rate の frame、`start_frame` は mixer の frame です。各 gap は開始後の mixer の `frame` と長さ `frames` を持ちます。Player は終わりに達すると既定では音を 0 にして止まり、`ended=true` と `reason: "end of file"` を返します。`loop=true` は頭へ戻って繰り返します。application は接続時、変化後と作り直し後の状態を、WebSocket の `{"type":"players","generation":"…","players":[…]}` として送ります。この配列も upload した file の `source_name` を含み、全 Player を外した時は空の配列になります。

ブラウザの簡易 UI は、Player ごとに一つの列を strip の左に常に示します。列は録音または file の名前、Play / Pause、Stop、Loop、経過と全体の時間、位置を示す横の progress、停止理由、読み込みの欠け、Group start の switch、ch ごとの縦の level meter を持ちます。利用者は列の Play / Pause と Stop で操作し、progress を押すか drag して seek します。名前の tooltip は録音名または元の file 名を示します。

利用者が Player の列の上の file を開く icon を押すと、ブラウザは file 選択の window を開きます。利用者が WAV または AIFF を選ぶと、ブラウザはその Player に upload し、列に進み具合と失敗の理由を示します。upload が成功すると、列は選んだ file の名前を示します。利用者は列の Play でその file を流し始めます。

卓の上端の Recordings は、Recorders の右にあり、録音の一覧を子の window に開きます。一覧は宣言済みの Recorder の録音を新しい順に、名前、Recorder の port、録り始めの時刻、長さ、ch 数とともに示します。利用者は各録音の Player の選択欄で流す先を選び、Load でその Player の流す物にします。流し始めは Player の列の Play で行います。ch 数が合わない時、Player が流している時や操作中の時、録音を読めない時は、一覧は Load を無効にして理由を示します。

利用者は各録音の ZIP button で、その録音を download できます。録音中は一覧が Load と ZIP を無効にして理由を示します。利用者は Player の宣言が無い場合も録音を download できます。開いている一覧は、WebSocket で届く Player と Recorder の変化に従って、操作の可否と理由を描き直します。録音の停止時は、一覧は長さなどの情報も読み直します。

利用者は停止中の各 Player の Group start を選び、卓の上端の Start selected players で、選んだ Player を一度に同じ mixer の frame から流し始めます。一時停止からは、Player はそれぞれが保った位置から再開します。列は別の program の操作も追います。file の読み込みが間に合わない時は、Player は音を 0 にして位置を保ち、読み込みの失敗はその Player だけを止めます。

## 試験の音の発生器の操作

`PUT /configuration` または `PATCH /configuration` の ports に、たとえば `{"name":"tone","kind":"generator","input":{"waveform":"pink_noise","level_dbfs":-24}}` を渡します。入力は 1 ch です。strip の入口に発生器を選び、send で bus に送ります。波形、範囲、既定値は [mixer の設定例](mixer.md#試験の音を-mixer-の経路に流す) を参照してください。

`GET /generators/tone/settings` は既定を解決した設定を返します。`PATCH /generators/tone/settings` に `{"level_dbfs":-18}` のように変更する欄だけを渡すと、反映後の設定を返します。無効な値には 422、[位置の測定](#位置の測定)との競合には 409 を返し、どちらの場合も既存の設定を保ちます。

`POST /generators/tone/start` の body に `{"limit_seconds":3.5}` を渡すと、開始から mixer が進める音の長さを最大 3.5 秒に制限します。body または `limit_seconds` を省くと上限を指定せずに開始します。`POST /generators/tone/stop` は body を省けます。発生器は短い fade を掛けて停止します。

開始と停止の応答、および `GET /generators/tone/state` は `name`、`playing`、`elapsed_seconds`、`reason`、`settings`、`next_settings` を返します。`elapsed_seconds` は開始から mixer が進めた音の長さを秒で示し、停止後は終了時の値を保ちます。鳴っている間、`settings` はその音を開始した時に有効だった設定の全部を、`next_settings` は次の開始で使う設定の全部を、`/generators/tone/settings` と同じ形で持ちます。鳴っていない時は、どちらも `null` です。音量と、鳴っている正弦波の周波数は、開始の後に変わっている場合があり、今の値は `next_settings` にあります。外した port には次の開始が無いので、その音が fade で消えるまでの間も、`next_settings` は `null` です。`reason` は最後の停止理由で、`none`、`stopped`、`sweep_finished`、`time_limit`、`configuration_changed` のいずれかです。URL の port 名は percent encode してください。

mixer の音の進行が中断すると経過時間も止まり、再開すると残りの長さだけ鳴ります。中断中に停止を指示すると、再開後に fade が終わるまで `playing` は `true` のままです。発生器は発生中の開始を拒否します。停止後に開始を受けると、発生器は前の音の末尾を出してから新しい音を出します。短い音を続けて開始し、二つ前の音が残っている場合も、発生器は開始を拒否します。

ブラウザの簡易 UI は、発生器ごとに一つの列を、Player の列の右、strip の列の左に常に示します。利用者は External I/O の Add port で種類 `generator` を選んで発生器を足し、Edit strip の Input でその発生器を選びます。

| 列の部分 | 操作と表示 |
|---|---|
| 上端の LCD | 発生器の名前と音量。鳴っている間は琥珀色に灯る |
| Waveform | Sine、Sweep、Pink、White から波形を選ぶ |
| 波形の設定 | Sine は周波数、Sweep は始めと終わりの周波数 (Start、End)、一回の長さ (Length)、繰り返し (Repeat) |
| ▶ と ■ | 開始と停止 |
| Limit | 開始から mixer が進める音の長さの上限 (秒)。空なら上限を付けない |
| 時間と状態 | 開始から mixer が進めた音の長さ、鳴っている波形、最後に止まった理由 |
| 縦の fader | 音量。fader の横の目盛りは dBFS |

利用者は knob と fader を縦に drag するか矢印 key で動かし、double-click で native の既定に戻します。値の表示を double-click すると、同じ単位のまま数値を入力でき、Enter で反映、Escape で取り消します。knob と fader の目盛りの外の値も、数値の入力で指定できます。受け付ける範囲は server が判断します。server が拒否した時は、列は元の値に戻り、理由を示します。

鳴っている間、列は設定ごとに、変更がいつ効くかを示します。`Live` の付いた音量と、鳴っている正弦波の周波数は、変えるとすぐ音に移ります。`Next start` の付いた設定は、次の開始から使われます。鳴り始めた後に変えた設定では、`Next start` が琥珀色に灯ります。この時、鳴っている波形は琥珀色、次に使う波形は水色で示します。画面は、鳴っている波形を発生器の状態の `settings` から示し、`settings` と `next_settings` が違う設定の印を灯します。二つは一つの知らせで届くので、音を開始した program、画面を開いた時、設定の読み出しの遅れや失敗によらず、印は正しく灯ります。

発生器が一つでも鳴っている間は、卓の上端に `Signal on` と発生器の名前が灯ります。利用者がこれを押すと、画面はその列まで scroll します。列は、別の program が変えた設定、開始、停止にも追従します。発生器の音の大きさは、発生器を受ける strip の meter で確かめます。

WebSocket は設定の変化を `configuration`、状態の変化を `{"type":"generators","generation":"…","generators":[…]}` で送ります。`generators` の各行は状態の応答と同じ形です。最後の発生器の port を外すと、空の配列を送ります。

## program の port

遠隔の制御の application は、program の port を含む構成を REST とブラウザで読み書きします。program の port の音声 sample は、mixer を動かす program が library の読み書きの関数で受け渡します。REST と WebSocket は、program の port の構成、一覧、状態と統計を扱います。

`GET /configuration` が返す `ports` の各項目は、名前と `kind: program`、宣言した `input` と `output` を持ちます。例えば 2 ch の入出力なら `{"name":"app","kind":"program","input":{"channels":2,"sample_rate":16000,"buffer_ms":40},"output":{"channels":2,"buffer_ms":40}}` です。各方向は ch 数と buffer の長さ (ms) を持ち、sample rate は入力の欄です。完全な構成は `PUT /configuration`、差分は `PATCH /configuration` で渡します。`GET /configuration.yaml` と `PUT /configuration.yaml` は同じ宣言を YAML で読み書きします。

ブラウザでは External I/O から Add port で種類 `program` を選び、使う方向の欄を設定します。宣言済みの port は Edit port で変更できます。strip の入口と bus の出口には、対応する方向を持つ program の port を名前で選びます。構成の保存と読み込みには Download YAML と Load YAML を使います。

`GET /parameters` の port の一覧で名前、種類、向きを確認できます。`GET /statistics` と WebSocket の `statistics` は、port ごとに入力の `total_missing_frames` と出力の `total_dropped_frames` を示します。ブラウザでは入口と出口の統計の window で Missing frames total と Dropped frames total を確認できます。

## 位置の測定

`python -m ghidorah_control mixer.yaml --calibration calibration.yaml` で、mixer の YAML とは別に測定用の YAML を渡します。Python から組み込む場合は `create_app("mixer.yaml", calibration="calibration.yaml")` と指定します。

利用者は mic array に対して相対位置が固定されたスピーカーを使い、位置ごとに名前を付けます。下の `tv` は展示で使う位置の名前の一例です。

```yaml
plugin: {node_kind: bus, node: mics, insert: beamforming}
hold_bus: program
positions:
  tv: {number: 1, generator: tone, output_bus: tv_speakers}
settle_seconds: 1.0
start_timeout_seconds: 2.0
result_timeout_seconds: 20.0
cleanup_timeout_seconds: 3.0
generator_limit_seconds: 30.0
```

`node_kind` は `strip` または `bus` です。位置の `number` は plugin の 1 から始まる番号です。時間は全て必須で、有限の正の秒数を指定します。application は未知の欄を拒否します。試験の音の種類と音量は mixer の YAML で発生器に設定します。

利用者は、出口 port と ch を割り当てた最後の bus を `output_bus` に指定し、測定中に外す音を `hold_bus` に集めます。発生器を受ける strip と `hold_bus` は同じ bus へ直接 send します。合流する bus は `output_bus` 自身でも、`output_bus` へ直接 send する一つ手前の bus でも構いません。例えば、mono の `tv` で音を合流させ、`tv` の ch 0 を `tv_speakers` の左右へ送ります。合流する bus から出口までには、ほかの音を別の send で加えないでください。発生器の strip から出口までと、`hold_bus` の mute より後の経路には、delay、遅延補償、insert、有効な EQ を置きません。

試験の音は `hold_bus` に戻さないでください。application は send と insert の key（sidechain の入力）を調べます。発生器の strip から直接、または別の strip や bus を通って `hold_bus` へ音が戻る配線では、発音前に `not_started / audio_path_failed` を返します。mic 側の AEC は、スピーカーへ送る音を key に使えます。その音が AEC から `hold_bus` に戻らないようにします。

利用者は、先に行った変更が音に反映され、周囲が静かな時に測定を求めます。application は `hold_bus` を mute し、fade が終わった後の `output_bus` の全 ch が無音になるまで待ちます。発生器を始め、出口の対象 ch に音が出たことを確認してから整定を待ち、plugin の測定を始めます。発生器を開始した後に期限まで出口の音を確認できない時は、plugin の測定を始めず `failed / audio_path_failed` を返します。

利用者は、測定用の YAML の時間を次のように決めます。

- `settle_seconds` は、`output_bus` からスピーカーを通って mic に届くまでの遅れ (実測、または導入の時に確かめた最大の値) を覆う長さにします。例えば TV の再生の経路では約 0.2 秒かかることがあります。application は出口の全 ch に音が出た後、この長さの音が出口を進んでから、plugin に測定を求めます
- `generator_limit_seconds` は `3 * start_timeout_seconds + settle_seconds + result_timeout_seconds` より長くします。短いと結果の前に試験の音が止まり、測定は `failed / audio_path_failed` で終わって、application は `hold_bus` の mute を戻します

### 測定中と後始末中の操作

利用者はいつでも strip と bus の mute を個別に操作でき、発生器の停止と測定の中止もできます。合流する bus または `output_bus` が mute の時は測定を始めず、途中で mute になった時は測定をやめます。理由は `output_muted` です。application はその bus の mute を利用者が最後に指定した値に保ちます。発生器の strip、`hold_bus`、mic の入力経路の mute を変えた時も測定をやめます。同じ mute の値を再送した時は測定を続けます。

| 時点 | 構成全体（`PUT /configuration`、`PUT /configuration.yaml`） | 差分、send の一括変更、mute 以外の個別の parameter |
|---|---|---|
| 測定中（`running`） | 409 | 409 |
| 結果が決まり、試験の音の停止をまだ確認できない間 | `cleanup_timeout_seconds` が経つまで 409。その後は復旧のために受け付ける | 409 |
| 試験の音が止まり、`hold_bus` の mute の復元だけが残っている間 | 受け付ける | 409 |
| 音を戻した後（試行の終了や入力の診断を待つ間も含む） | 受け付ける | 下記の plugin の開始と中止を除き受け付ける |

右の列には `PATCH /configuration`（mute だけの差分も含む）、`PUT /sends`、個別の parameter への値と表示の文字による書き込みが含まれます。測定経路の外の操作にも、同じ値の再送にも、同じ決まりが適用されます。

測定中と、試行の終了か入力の診断を待つ間、application は測定に使う insert の位置の測定の開始（種類 19）と中止（種類 7）の path への書き込みを、parameter の一覧を読む前に拒否します。plugin に指定の位置がない時も、別の insert のために一覧を読めない時も、これらの書き込みには 409 を返します。ほかの path については、application が一覧に該当する parameter がないと確認した時に 404 を返します。

測定と競合した変更には、application が 409 を返します。応答の `calibration_id` は測定の ID です。`detail` はその ID と再送の手順を示します。拒否した変更は測定、mute、設定に影響しません。測定を中止するには `POST /calibration/<id>/stop` を送ります。通常の変更は `GET /calibration` で `measurement.cleanup` が true になったことを確かめ、最新の設定を読んでから送り直します。表のとおり、音が戻れば試行や診断の終了を待たずに操作できる項目もあります。

clock が止まった時や plugin が応答しない時は、最新の構成を読み、clock を替えたり plugin を外したりした構成全体を送って復旧できます。試験の音が止まらない時は、結果が決まってから `cleanup_timeout_seconds` 秒が経つまで待ちます。JSON で作り直しが必要な時の 409 には `rebuild_required: true` が入り、`calibration_id` は入りません。作り直しを許す時だけ `allow_rebuild=true` で再送します。

422 を受けた program は送った内容を直します。本文の変換で分かる誤りはいつでも 422 です。構成全体の JSON と YAML は変換時に send の輪も調べます。差分と send の一括変更は反映時に輪を調べるため、`calibration_id` を含む 409 の後に送り直すと、輪のために 422 になることがあります。

測定用の `hold_bus` は必須です。一時的に mute している間も、構成の JSON と YAML は利用者が最後に指定した mute の値を返します。parameter の読み取りは実際の mute を返します。application は構成全体を受け付けると、その構成の値を復元に使います。利用者が構成全体から `hold_bus` を外した時は、その bus への復元をやめます。

測定中と、測定に使った発生器の停止を待つ間、application はその発生器の開始と設定の変更を拒否します。発生器を止めると進行中の測定を中止します。

### 試験の音の停止を確認する位置と範囲

- 試験の音が止まったことは、最後の bus で出口に割り当てた ch の音で確かめます。処理中の音の末尾、出口の buffer、再生 device の遅延の分だけ、聞こえる音は遅れることがあります。
- 期限までに停止を確認できず、復旧のために構成全体を送った時は、残った試験の音が新しい配線から出ることがあります。application は停止を確認するまで `cleanup` を false に保ちます。
- 構成や parameter の変更が音に反映される前に測定を始めると、設定が既に 0 ms でも、変更前の delay に入った音が後から出ることがあります。
- 測定が終わった後に初めて EQ を有効にした時の過渡音と、plugin が自身の GUI や自身の判断で値を変えた時の音は、停止の確認の対象外です。

### 測定の結果

開始、状態の読み取り、中止の応答は同じ形です。

| 欄 | 内容 |
|---|---|
| `measurement.state` | `idle`、`running`、`succeeded`、`failed`、`not_started` |
| `measurement.id`、`position`、`started_at` | 測定ごとに異なる ID、位置の名前、測定を始めた UTC 時刻 |
| `measurement.reason`、`detail` | 失敗の理由と説明。理由は `output_muted`、`not_measured`、`timeout`、`stopped`、`audio_path_failed`、`plugin_failed` |
| `measurement.attempt` | plugin の試行番号。plugin の debug の記録にも同じ番号が入ります |
| `measurement.unmeasured_channels` | 今回の試行で問題のあった mic の `{channel, problem}` の一覧。ch は 1 から始まり、問題は `insufficient_audio`（音が足りない）、`excluded`（測定から外れていた）、`non_finite`（有限でない値）のいずれかです |
| `measurement.cleanup` | 音の復元と、plugin の試行と入力の診断の追跡が終わった時に true |
| `positions.<名前>.usable_transfer` | 使える伝わり方があれば true、無ければ false、読み取れなければ null。今回失敗しても前の伝わり方が残っていれば true です |

`usable_transfer` が null の時は、program が現在値を読み直します。読み取りの失敗は前の測定の `detail` を変えません。測定の期限を過ぎてから同じ番号の試行の失敗が分かった時も、application は `state` と `reason` を保ち、入力に問題があった ch を返します。診断が揃わない時は結果の期限まで、後始末中に初めて失敗が分かった時はその時点から最長 `cleanup_timeout_seconds` 秒だけ読み直します。application は確認済みの ch を保ち、診断を待たずに音を戻します。

測定設定が無い場合、`GET /calibration` は `idle` と空の `positions` を返します。測定設定が無い時と、指定した位置が登録されていない時は、開始の求めに 422 を返します。測定中と後始末中は次の開始を 409 で拒否します。中止で未知の ID を指定すると 404 を返します。clock の音声 device が止まっている間も、REST は応答し、application は後始末を続けます。

application は試験の音の停止を確認したら、試行の追跡を待たずに `hold_bus` を戻します。開始の期限を過ぎてから届く試行番号も追い、今回の試行が終わると追跡を終えます。開始の parameter が 0 に戻った後の新しい読み取りでも新しい番号が無い場合、plugin が外された場合、mixer が作り直された場合も追跡を終えます。開始の parameter が 0 に戻っていて host が plugin の故障を示す場合は、中止を確認できなかったことを `detail` に書いて追跡を終えます。

同名の insert を差し替えると、同じ位置でも plugin が別の試行番号を返すことがあります。後始末中に、取得済みの番号と異なる番号を読んだ時、application は理由を `detail` に書いて追跡を終えます。読み取った一覧にその位置の番号の parameter が無い時も、番号を取得する前か後かにかかわらず同様に扱います。読み取り自体に失敗した時は読み直します。

このように追跡を終えても、元の試行の終了を確認できたとは限りません。application は元の `attempt`（番号の取得前は `null`）と確認済みの `unmeasured_channels` を保ち、差し替え先には中止を書きません。
