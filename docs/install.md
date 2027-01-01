# 配布物と install

配布物は [GitHub Release](https://github.com/sync-dev-org/ghidorah/releases) から取得できます。

| OS | 配布物 |
|---|---|
| Windows x86_64 | `ghidorah-VERSION-windows-x86_64.zip`、`ghidorah-protocol-VERSION-windows-x86_64.zip`、各 package の wheel |
| Linux x86_64 | `ghidorah-VERSION-linux-x86_64.tar.gz`、`ghidorah-protocol-VERSION-linux-x86_64.tar.gz`、各 package の wheel |

`VERSION` は選んだ Release の version (tag の先頭の `v` を除いた値) に置き換えます。`SHA256SUMS` には Release の各 file の SHA-256 が入っています。

C++ の library は、C ABI の関数を公開する共有 library と、C ABI と C++ の header で配ります。
`ghidorah` の archive は、Windows では `bin/ghidorah.exe`、DLL `bin/ghidorah-<major>.dll` と import library `lib/ghidorah.lib`、Linux では `lib/libghidorah.so` を持ちます。どちらの OS の archive も、依存する `ghidorah-protocol` の共有 library と header を同じ配置の木に持ちます。DLL の名前の `<major>` は各 library の C ABI の major で、package の version と別に管理します。二つの library の C ABI の major は独立しています。C ABI の互換を保たない変更では、その library の C ABI の major が上がり、DLL の名前も変わります。

## license の文書

archive の `licenses/` と、wheel の install 先の `ghidorah-<version>.dist-info/licenses/` または `ghidorah_protocol-<version>.dist-info/licenses/` に、次の文書が入ります。

| 配布物 | OS | license の文書 |
|---|---|---|
| `ghidorah` の archive | Windows | `LICENSE`、`highway.txt`、`yaml-cpp.txt`、`clap.txt`、`ghidorah-io.txt` |
| `ghidorah` の archive | Linux | `LICENSE`、`highway.txt`、`yaml-cpp.txt`、`clap.txt` |
| `ghidorah-protocol` の archive | Windows、Linux | `LICENSE`、`highway.txt` |
| `ghidorah` の wheel | Windows、Linux | `LICENSE`、`highway.txt`、`yaml-cpp.txt`、`clap.txt`、`ghidorah-io.txt`、`nanobind.txt` |
| `ghidorah-protocol` の wheel | Windows、Linux | `LICENSE`、`highway.txt`、`nanobind.txt` |

Linux の `ghidorah` の wheel にも `ghidorah-io.txt` が入ります。音声 device を開く ghidorah-io の共有 library を同梱するのは Windows 版だけです。

## Windows の前提

Windows の zip に入る exe と DLL、および `ghidorah` と `ghidorah-protocol` の wheel の native module は、Microsoft の Visual C++ の再頒布 package (x64) を必要とします。配布物は MSVC runtime の DLL を持ちません。最低の version は 14.44 です。これは、build に使う Visual Studio 2022 17.14 の MSVC 14.44 の toolset に合う version です。

利用者は [Microsoft の入手先](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) から最新の対応 version の x64 の再頒布 package を取得し、install してください。再頒布 package が無いと、`bin\ghidorah.exe --version` の実行や `import ghidorah` が DLL の不足で止まります。再頒布 package を入れてから、exe または Python を起動し直してください。

shared mode の録音 device のうち、Windows が決めた device の既定の周期で動く物を開くには、Windows 10 の version 1803 以降が必要です。それより古い Windows では、その device を開く時に理由の付いたエラーになります。exclusive mode の録音 device と、再生 device には、この条件はありません。

## C と C++ から protocol だけを使う

利用者は OS に合う `ghidorah-protocol-VERSION-windows-x86_64.zip` または `ghidorah-protocol-VERSION-linux-x86_64.tar.gz` 一つを取得し、展開してください。

| archive の中の path | 中身 |
|---|---|
| `bin/ghidorah-protocol-<major>.dll`、`lib/ghidorah-protocol.lib` | Windows の DLL と import library |
| `lib/libghidorah-protocol.so` | Linux の共有 library |
| `include/ghidorah/protocol.h`、`include/ghidorah/protocol.hpp` | C ABI と C++ の header |
| `lib/cmake/ghidorah-protocol/` | CMake の target の定義 |
| `licenses/LICENSE` | library の license |
| `licenses/highway.txt` | Highway の license |

利用者の CMake project は、展開先を `CMAKE_PREFIX_PATH` に指定し、次の target で link できます。`my_app` は利用者の実行物の target 名です。

```cmake
find_package(ghidorah-protocol CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE ghidorah::protocol)
```

C では `<ghidorah/protocol.h>`、C++ では `<ghidorah/protocol.hpp>` を include します。Windows の application は、`bin/` の DLL を exe と同じ directory に置くか、その directory を application の DLL の探索に登録してください。

Windows では、`Sender` と `Receiver` は音の送信と受信にそれぞれ専用の thread を使います。各 thread は MMCSS の `Pro Audio` に参加し、handle 一つにつき process の参加枠 (既定で 32 thread) を一つ使います。参加できない時も通常の優先度で送信と受信を続けます。`DrivenSender` と `PositionedReceiver` は呼び手の thread で動くため、呼び手が優先度を決めます。

## Python から使う

Python の `ghidorah-protocol` は protocol の送り手と受け手を持ち、`ghidorah` は mixer も持ちます。`ghidorah` は同じ version の `ghidorah-protocol` に依り、送り手と受け手、設定と統計、[返答の結果](python.md#返答ごとに送信結果を読む)に使う公開の型を再び公開します。

二つの package の wheel は Windows と Linux の x86_64 向けで、Python 3.12 以上で使える abi3 です。それぞれの wheel に `.pyi` と `py.typed` が入り、IDE や型の検査の tool から API の型を参照できます。

protocol だけを使う利用者は、OS に合う `ghidorah_protocol-VERSION-cp312-abi3-*.whl` 一つを取得し、次の command の `PROTOCOL_WHEEL` を取得した file の path に置き換えて install してください。

```console
python -m pip install PROTOCOL_WHEEL
```

Python では `import ghidorah_protocol` で使います。mixer を使う利用者は同じ Release の `ghidorah` の wheel も取得し、二つを一緒に install してください。

```console
python -m pip install PROTOCOL_WHEEL GHIDORAH_WHEEL
```

## 遠隔の制御の application を入れる

利用者は Python 3.12 を用意し、同じ Release から次の三つの wheel を取得してください。application は同じ version の `ghidorah` と `ghidorah-protocol` を必要とします。

| OS | 取得する file |
|---|---|
| Windows x86_64 | `ghidorah_protocol-VERSION-cp312-abi3-win_amd64.whl`、`ghidorah-VERSION-cp312-abi3-win_amd64.whl` と `ghidorah_control-VERSION-py3-none-any.whl` |
| Linux x86_64 | `ghidorah_protocol-VERSION-cp312-abi3-linux_x86_64.whl`、`ghidorah-VERSION-cp312-abi3-linux_x86_64.whl` と `ghidorah_control-VERSION-py3-none-any.whl` |

Windows の利用者は、取得した file のある directory の PowerShell で実行します。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install .\ghidorah_protocol-VERSION-cp312-abi3-win_amd64.whl .\ghidorah-VERSION-cp312-abi3-win_amd64.whl .\ghidorah_control-VERSION-py3-none-any.whl
```

Linux の利用者は、取得した file のある directory で実行します。

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install ./ghidorah_protocol-VERSION-cp312-abi3-linux_x86_64.whl ./ghidorah-VERSION-cp312-abi3-linux_x86_64.whl ./ghidorah_control-VERSION-py3-none-any.whl
```

pip は FastAPI、Uvicorn などの Python の依存も取得します。C++ の build の準備は要りません。application の wheel は Python の code と HTML、JavaScript、CSS を含み、Windows と Linux で同じ file を使います。

利用者は [制御の文書の YAML の例](control.md) を `mixer.yaml` に保存し、wheel を入れた環境で起動できます。

```sh
python -m ghidorah_control mixer.yaml
```

ブラウザで <http://127.0.0.1:8000/> を開きます。起動の option と操作は [ブラウザと program から mixer を操作する](control.md) に記載しています。
