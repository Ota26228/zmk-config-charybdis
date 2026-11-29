# zmk-config-charybdis（有線版）

nice!nano（互換品）で動く Charybdis Nano を、TRRS ケーブルで左右をつなぐ**完全有線**構成にした ZMK 設定です。

- ZMK main（Zephyr 4.1）
- 左右間：有線スプリット（UART、TRRS）
- PC 接続：**右側（トラックボール側）の USB-C**
- Bluetooth：オフ
- トラックボール：PMW3610（Zephyr 標準ドライバ）
- ZMK Studio：右側で有効

## TRRS 配線（左右とも同じジャック配線）

| ジャック端子 | 信号 | 左 nice!nano | 右 nice!nano |
|---|---|---|---|
| ① Tip（先端） | データ（左→右） | 101（P1.01, TX） | 101（P1.01, RX） |
| ② Ring1 | データ（右→左） | 107（P1.07, RX） | 107（P1.07, TX） |
| ③ Ring2 | 電源（右→左） | B+（USB側の端のピン） | VCC（RST の隣） |
| ④ Sleeve（根元） | GND | GND | GND |

右の VCC（3.3V、ext-power で常時 ON）から左の B+ に給電するので、PC につなぐのは右の USB-C だけ。

### ルール
- TRRS をつないでいるときは **左の USB を挿さない**（左の充電回路から右へ逆流する）
- TRRS の抜き差しは **右の USB を抜いてから**
- 左のファームを書き換えるときは **TRRS を抜いてから** 左の USB を挿す

## キーマトリクス（実測）

両手とも同じピン（row2col）。
- 行：上 P1.15 / 中 P0.24 / 下 P0.22 / 親指 P1.06
- 列（外側→内側）：P0.29 / P0.09 / P1.00 / P0.11 / P1.04
- 親指：左 外=RC(3,2) 中=RC(3,3) 内=RC(3,0)、右 内=RC(3,5) 外=RC(3,7)

## ビルド

GitHub に push すると Actions が自動でビルドします。Actions タブ → 最新の実行 → Artifacts の `firmware` をダウンロード。

## 書き込み手順

1. 左右とも、まず `settings_reset` を書き込む（無線版の設定・ペアリング情報を消すため）
2. 左に `charybdis_left`、右に `charybdis_right` を書き込む
3. ブートローダーへの入り方：リセットボタンをダブルタップ、または layer_4（左親指 TAB 長押し）で T（左）/ Y（右）

## トラックボールの向き

上下左右とも反転させています。センサーのレジスタではなく ZMK の input processor（`zip_xy_transform`）で反転しているので、センサーがリセットされても向きが戻りません（`charybdis_right.overlay`）。
