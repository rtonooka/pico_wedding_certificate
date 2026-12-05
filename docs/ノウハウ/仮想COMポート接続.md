# Raspberry Pi Debug Probeの仮想COMポート接続

`wedding` プロジェクトのUART出力をmacOSのターミナルで確認する手順。

## 配線

Debug Probeの **U** 端子はUSB-UART、**D** 端子はSWD用。UARTを見る場合はU端子を使う。ProbeのUSBをMacへ接続し、Pico本体にもUSBなどから別途電源を供給する。

`wedding.cpp` はUART1を115200 baudで使い、GP4をTX、GP5をRXに設定している。

- Probe RX → Pico GP4（UART1 TX）
- Probe GND → Pico GND
- Pico GP5（UART1 RX）→ Probe TX（Picoへデータを送る場合。表示だけなら不要）

## ターミナルで接続

1. ProbeをMacに接続してポート名を確認する。

   ```sh
   ls /dev/cu.* 2>/dev/null
   ```

2. 今回は `/dev/cu.usbmodem1202` と表示された。番号は接続環境により変わるので、実際に表示された名前を使う。

   ```sh
   screen /dev/cu.usbmodem1202 115200
   ```

3. Picoでプログラムが動作中なら、今回のコードから `Hello, UART!` が表示される。

## screenを終了する

**Control-A** を押し、続けてバックスラッシュ（`\`）、最後に `y` を押す。日本語配列のMacでは通常「¥」キーを使う。表示が `¥` に見えてもバックスラッシュとして入力されていることがある。

別の終了方法は **Control-A** → 大文字の `K` → `y`。
