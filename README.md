# PowerPlatform-PowerApps-PowerAutomate-BusLocationSystem

Power Apps キャンバスアプリで実装したバスロケーションシステム

路線を選択すると、停留所と到着の予定時刻が一覧に表示され、停留所とバスの現在地が地図に表示されます。

![路線、停留所、地図の画面](Images/App02.jpg)

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Shikishima_1_1_0_0.zip](Solutions/Shikishima_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Solutions/Shikishima_1_0_0_0.zip](Solutions/Shikishima_1_0_0_0.zip) | 以前のバージョン |
| [GeoJSON/example.geojson](GeoJSON/example.geojson) | 停留所の座標と経路の例 |
| [Images](Images) | 画面の画像。`App01.png` は 1.0.0.0 のもの |

ソリューション `Shikishima` には、キャンバスアプリ「Routes」と、次のテーブルが含まれます。クラウドフローは含まれません。

| テーブル | 内容 |
| --- | --- |
| BusStop (`ya_busstop`) | 停留所の名前、座標、方向 |
| Route (`ya_route`) | 路線 |
| RouteStop (`ya_routestop`) | 路線の停留所と、その順番 |
| Trip (`ya_trip`) | 便 |
| StopTime (`ya_stoptime`) | 便が停留所に着く予定の時刻 |
| VehiclePosition (`ya_vehicleposition`) | バスの現在地。1 台につき 1 行 |

## 必要なもの

- Dataverse を利用でき、マップが有効になっている Power Platform の環境
- Power Apps Premium など、Dataverse と空間サービスを使用するアプリを実行できるライセンス

## 導入

1. [Solutions/Shikishima_1_1_0_0.zip](Solutions/Shikishima_1_1_0_0.zip) をインポートします。1.0.0.0 を導入済みの環境でも、手順は同じです。
2. すべてのカスタマイズを公開します。
3. アプリ「Routes」を Power Apps Studio で開き、保存して公開します。

    > [!IMPORTANT]
    > インポートしただけでは、アプリを再生したときに地図が表示されないことがあります。

4. 利用者にアプリを共有し、上記のテーブルを読み取ることができるセキュリティロールを割り当てます。このソリューションには、セキュリティロールは含まれません。
5. テーブルにデータを登録します。

## データの登録

停留所と路線は、次のように登録します。

- BusStop の `Direction` には、停留所を使用する方向を指定します。`Outbound` は下り、`Inbound` は上りです。`Both` か空欄の場合は、両方に表示されます。
- RouteStop の `Number` には、下りの順番を指定します。上りでは、逆の順番で表示されます。上りと下りで場所が違う停留所は、BusStop と RouteStop をそれぞれ登録し、`Number` を同じ値にします。

Trip、StopTime、VehiclePosition の列の名前は、GTFS と GTFS リアルタイムの項目にそろえています。

| テーブル | 列 | 対応する項目 |
| --- | --- | --- |
| Trip | `trip_id`、`route_id`、`service_id`、`trip_headsign`、`direction_id` | `trips.txt` |
| StopTime | `trip_id`、`stop_id`、`stop_sequence`、`arrival_time`、`departure_time` | `stop_times.txt` |
| VehiclePosition | `vehicle_id` | `VehiclePosition.vehicle.id` |
| VehiclePosition | `trip_id`、`route_id` | `VehiclePosition.trip` |
| VehiclePosition | `latitude`、`longitude` | `VehiclePosition.position` |
| VehiclePosition | `timestamp` | `VehiclePosition.timestamp` |

GTFS のデータを登録する場合は、次の点に注意してください。

- `route_id`、`trip_id` (StopTime と VehiclePosition)、`stop_id` は、行を参照する列です。ID の文字列ではなく、対応する行を指定します。
- `direction_id` は、`Outbound` か `Inbound` で指定します。元のデータの 0 と 1 がどちらの方向を表すかを確認してから、置き換えます。
- 時刻は `HH:MM:SS` の文字列で指定します。24 時を過ぎる便は、`25:10:00` のように指定します。

次の列には代替キーを設定しているため、同じ値の行は重複して登録できません。

| テーブル | 代替キー |
| --- | --- |
| Trip | `trip_id` |
| StopTime | `trip_id` と `stop_sequence` |
| VehiclePosition | `vehicle_id` |

このソリューションには、バスの現在地を送信または取り込む機能は含まれません。車両の端末やクラウドフローなどから、VehiclePosition の行を `vehicle_id` で探し、位置と `timestamp` を更新してください。

## 使い方

1. 路線を選択します。
2. [下り] か [上り] を選択します。
3. [便] で便を選択します。停留所の一覧に、到着の予定時刻が表示されます。

地図には、青いピンで停留所、赤いピンでバスの現在地が表示されます。ピンを選択すると、停留所の名前か、車両の ID と位置を測った時刻が表示されます。

- 停留所を選択すると、その停留所が地図の中心に表示されます。
- [バスの位置を表示] を選択すると、選択中の便のバスが地図の中心に表示されます。
- 現在地は 30 秒ごとに更新されます。すぐに更新するには、[更新] を選択します。
- 位置が 10 分以上更新されていない場合は、そのことが画面に表示されます。

## 1.0.0.0 からの変更

- テーブル Trip、StopTime、VehiclePosition を追加しました。既存のテーブルと列は変更していません。
- 到着の予定時刻と、バスの現在地を表示するようにしました。
- 停留所を、路線の名前ではなく、選択した路線の行で絞り込むようにしました。同じ名前の路線があっても、停留所が混ざりません。
- 上りと下りを切り替えられるようにしました。以前のバージョンでは、停留所の `Direction` を使用していませんでした。
- 停留所の位置を、地図の中央に重ねたアイコンではなく、地図のピンで表示するようにしました。

---

## ToDo

* [「標準的なバス情報フォーマット」](https://www.gtfs.jp/get-started.html) （「GTFS-JP」・「GTFSリアルタイム」）のデータの取り込み

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
