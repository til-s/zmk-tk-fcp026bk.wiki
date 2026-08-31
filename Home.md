Welcome to the zmk-tk-fcp026bk wiki!

十分な情報が揃いました。全会話を横断して整理します。

---

## 当初の構成から変更した内容（機能別まとめ）

---

### 1. NumLock LED の駆動方式を変更
**当初：** `zmk,indicator-leds` + `HID_INDICATOR_NUM_LOCK` → **ホストOS のHID Indicator Reportで点灯制御**

**変更後：** `zmk,output-behavior-listener` (`badjeff/zmk-output-behavior-listener`) + `OUTPUT_SOURCE_LAYER_STATE_CHANGE` → **ZMK レイヤー2の状態で直接制御**

> **理由：** BLE 再接続時にホストが Indicator Report を再送しない仕様のため、電源ON時やBLE再接続後にレイヤー状態とLED表示がズレ続ける根本問題が解決できないため。

---

### 2. LED の GPIO 極性を変更
**当初：** `GPIO_ACTIVE_HIGH`

**変更後：** `GPIO_ACTIVE_LOW`（NumLock LED, GPA5）

> **理由：** LED が逆向き（アノード/カソード反転）に実装されているため。なお当初は「これが主因」と判断したが、後にホスト/ZMK間の状態デシンクが本質的な原因と判明。

---

### 3. `numlock_toggle` マクロから `&kp KP_NUM` を削除
**当初：** `&kp KP_NUM` + `&tog 2` の2アクションマクロ

**変更後：** `&tog 2` のみ

> **理由：** `&kp KP_NUM` がホスト側のNumLock状態をトグルしてしまうため、BLE再接続をまたぐと「ホストNumLock状態」と「ZMKレイヤー状態」が必ずズレていく。キーボード側をState管理の唯一の主体とするため。

---

### 4. `numlock_layer` のキーコードを `KP_N*` ではなく `N1`〜`N9` のまま維持（変更なし＝現状維持を確認）
**当初から：** `&kp N1`〜`&kp N9`（標準数字キー）

> **理由：** `KP_N*`（テンキーコード）はホスト側のNumLock状態によって入力結果が変わる。`KP_NUM` を廃止してホスト NumLock が管理されなくなった今、`KP_N*` に変更すると入力が不安定になる。`N1`〜`N9` のままがキーボード主体設計として正しい。

---

### 5. `config/west.yml` にモジュールを追加（予定）
**当初：** `badjeff` リモートなし

**変更後：** `badjeff` リモートと `zmk-output-behavior-listener` プロジェクトを追加

> **理由：** #1 の新しいLED駆動方式に使用する外部モジュールを取り込むため。

---

### 6. `CONFIG_ZMK_SLEEP=n` を設定（`tk_fcp026bk_v3.conf` 新規作成）
**当初：** `.conf` ファイルなし → ZMK デフォルト（スリープ有効）

**変更後：** `config/tk_fcp026bk_v3.conf` を作成し `CONFIG_ZMK_SLEEP=n`

> **理由：** ZMK はスリープ時に BLE を自ら切断する仕様のため、アイドル後の頻繁な接続断の主因と疑われる。加えて、アイドルスリープ中に MCP23017 の電源が落ちた場合に LED/レイヤー状態のデシンクが起きうる。両問題を同時に対処できる有効な設定。

---

### 7. `soft_off` 前に `&to 0` でレイヤーをリセット（keymap 変更・推奨）
**当初：** `&soft_off` 単独キー

**変更後：** `&to 0` → `&soft_off` のマクロ化（または手動リセットキーとして `&to 0` を用意）

> **理由：** `soft_off` はSoC電源をほぼ切るが、MCP23017 の電源喪失により LED が消灯した状態で再開した際にレイヤー状態と一致させるため。次回起動時は常に Layer 0 スタートとなるようにしておく。

---

### ⚠️ 未確認事項（ハードウェア検証が必要）
- `force = <1>` / `force = <0>` が LED の**持続点灯**として機能するか（パルスではなく）。`badjeff/zmk-output-behavior-listener` のREADMEだけでは確認できず、実機での動作検証が残っている。