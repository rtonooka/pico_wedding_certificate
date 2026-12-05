# Raspberry Pi Pico 開発環境の構築と書き込み

作成日: 2026-12-05  
対象プロジェクト: `wedding`  
保存場所: `/Users/tonookaryou/workspace/pico_modern/wedding`

## 構成

- ボード: Raspberry Pi Pico（RP2040 / `PICO_BOARD=pico`）
- IDE: Visual Studio Code
- 拡張機能: Raspberry Pi Pico（公式）
- SDK: Pico SDK 2.3.1（拡張機能が管理）
- クロスコンパイラ: ARM GNU Toolchain 15_2_Rel1
- ビルド: CMake 4.3.4 + Ninja
- 書き込み・デバッグ: Raspberry Pi Debug Probe（CMSIS-DAP）+ OpenOCD

以前からある手動SDK `/Users/tonookaryou/workspace/pico/pico-sdk`（2.1.0）は残っている。今回の `wedding` プロジェクトは、拡張機能が管理する `~/.pico-sdk/sdk/2.3.1` を使っている。

## プロジェクト作成

1. VS Codeの拡張機能から公式の **Raspberry Pi Pico** をインストールする。
2. Picoアイコンから **New Project** を開き、プロジェクト名を `wedding`、保存先を `/Users/tonookaryou/workspace/pico_modern` にする。
3. ボードは **Pico** を選ぶ。
4. Debuggerは **DebugProbe (CMSIS-DAP)** を選ぶ。
5. **Create** を押す。初回はSDKやコンパイラなどを拡張機能が取得・設定する。
6. CMake Toolsからキットを求められたら、`Pico コンパイラの使用`（`~/.pico-sdk/toolchain/.../arm-none-eabi-gcc`）を選ぶ。

生成プロジェクトはSPI、I2C、UART、PIO、クロック等のサンプルを含むC++プロジェクト。`wedding.cpp` はPIOで内蔵LEDを約3Hzで点滅させ、シリアルにも文字列を出力する。

## ビルド

1. `wedding` フォルダーをVS Codeで開く。
2. 画面下部の **Compile** を押す。
3. 出力が `Build finished` / 終了コード `0` ならビルド成功。

今回のビルドは成功し、成果物ができている。

- UF2: `build/wedding.uf2`
- ELF: `build/wedding.elf`
- その他: `build/wedding.bin`, `.hex`, `.dis`, `.elf.map`

## Raspberry Pi Debug ProbeでSWD書き込み

1. Debug ProbeのUSB端子をMacへ接続する。
2. Probeの **D** 端子をPicoのSWD端子へ接続する。通常のPicoでは、Probeのオレンジ（SC）をSWCLK、黒をGND、黄色（SD）をSWDIOへつなぐ。まずGNDを共通にする。
3. Pico本体にもUSBなどから電源を供給する。Debug ProbeのSWDコネクターからPicoへ電源は供給されない。
4. VS Codeで `⌘⇧P` を押し、**Raspberry Pi Pico: Flash Project (SWD)** を実行する。
5. 出力に `Programming Finished`、`Verified OK`、`Resetting Target` が出れば書き込み成功。Picoがリセットされ、プログラムが動き始める。
6. 今回はOpenOCDがCMSIS-DAPプローブ（VID:PID `0x2e8a:0x000c`）とRP2040を認識し、書き込み・検証・リセットまで成功した。

## USB書き込みとの違い

画面下部の **Run** は **Run Pico Project (USB)** であり、`picotool load ... -fx` を使うUSB書き込み。Debug ProbeのSWD経由ではない。USB経由で書く場合は、Pico本体をMacへUSB接続し、BOOTSELモードにする。

Debug Probeを使うときは **Flash Project (SWD)** を使う。Run (USB) で終了コード249が出た場合も、ビルド失敗ではなく、USB経由でPicoを検出できなかった可能性が高い。

## 今回出たエラーと対処

- `unable to find a matching CMSIS-DAP device`: OpenOCDからProbeが見えなかった状態。ProbeのUSBケーブルをMacへ接続し直し、データ通信できるケーブル・ポートを使う。接続後の再試行ではProbeを認識した。
- `Too long SWD WAIT` / `Failed to connect multidrop rp2040.dap0`: Probeは見えたが、対象RP2040とのSWD通信がまだ確立していなかった。配線（SWCLK/GND/SWDIO）とPico本体の電源を確認する。後の実行ではRP2040の検査と書き込みに成功した。
- `clang++` の `<cstdarg>` 単体確認はCommand Line Toolsを16.4に更新後も失敗した。ただしPico拡張のARMクロスコンパイラによるプロジェクトのビルドとSWD書き込みは成功しているため、この確認は今回のPico開発を妨げていない。

## 正常動作の目安

書き込み後にPicoがリセットされ、通常のPicoボードでは緑色の内蔵LEDが点滅する。シリアル出力を確認する場合は、UART/USBのコンソール設定と接続先に合わせてVS Codeのシリアルモニター等を使う。
