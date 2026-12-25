# GPX Compass 操作マニュアル

Android・iOS 共通 ／ 1.0.2 日本語版

更新日：2026年12月25日

**初めて使う方は[第1章](#quick-start)へ。** GPXファイルを開いて、道を確認し、走行を記録して保存するまでを順に説明します。操作中に迷ったら、メニュー名や画面の表示から該当する章を選んでください。

画面例は主にAndroidです。iPhoneで操作が異なるところには「iPhone」と記しています。走行中の例は、GPXに沿って現在地を再現したものです。読込と記録の例にはコースの一部（5.7km）、曲がり角や登りの例には元のコース（28.1km）を使っています。画像を選ぶと拡大できます。

<a id="contents"></a>

## 目次

- [1. クイックスタート](#quick-start)
- [2. 地図を動かす・現在地に戻る](#map-controls)
- [3. 速度・時刻・距離・標高の読み方](#hud)
- [4. GPXルート案内とターンの見方](#map-symbols)
- [5. メインメニューと走行中の操作](#main-menu)
- [6. 地図を選ぶ・保存地図を管理する](#map-menu)
- [7. ルートを読み込む・準備する・共有する](#route-menu)
- [8. グループライドで仲間と走る](#group-ride)
- [9. 走行ログを保存する・見返す](#ride-log)
- [10. 表示・省電力・タッチロック](#display-menu)
- [11. 音声案内を調整する](#voice-menu)
- [12. 外部デバイスを接続する](#devices)
- [13. このアプリについて](#about)
- [14. AndroidとiPhoneの違い](#platform-differences)
- [15. 困ったときの対処法](#troubleshooting)

<a id="quick-start"></a>

## 1. クイックスタート

<a id="basics"></a>

GPX Compassは、あらかじめ用意した道筋を地図で確かめながら走るアプリです。**道を辿る「ルート案内」と、走った跡を残す「走行記録」は別々に開始します。** 道筋がなくても記録だけで使えます。

> **安全のために**　画面の操作は安全な場所に停まってから行ってください。GPXに通行止めや一方通行が反映されていない場合があります。現地の標識と交通規制を優先してください。

### 1.1 出発前に用意するもの

1. 走りたいコースのGPXファイルを端末に保存します。Androidなら「ダウンロード」、iPhoneなら「ファイル」で開ける場所に置きます。
2. 通信できるところでGPX Compassを開き、位置情報の利用を許可します。正確な位置情報を有効にしてください。画面を消して記録を続ける場合は、アプリの案内に従ってバックグラウンドでの利用も許可します。
3. 空の開けた場所で、地図上の現在地が合っているか確認します。画面下の青い帯の「☰」がメニューです。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/home.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/home.png" width="1080" height="2424" alt="Android　起動直後。画面左下の三本線でメニューを開きます。"></a>
    <figcaption>Android　起動直後。画面左下の三本線でメニューを開きます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/menu.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/menu.png" width="1080" height="2424" alt="Android　「ルート」からコースを選びます。下部のフォルダはファイル選択への近道です。"></a>
    <figcaption>Android　「ルート」からコースを選びます。下部のフォルダはファイル選択への近道です。</figcaption>
  </figure>
</div>

### 1.2 GPXを開く

「☰」→「ルート」→「ルート読込」の順にタップし、用意したGPXを選びます。すでに読み込んだコースなら一覧の名前をタップします。地図でスタートとゴールの位置、距離を確認しましょう。逆方向に走るときは、開始前に「ルート反転」を選びます。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/library.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/library.png" width="1080" height="2424" alt="Android　一度読み込んだ「練習ルート」を一覧から選ぶ例です。"></a>
    <figcaption>Android　一度読み込んだ「練習ルート」を一覧から選ぶ例です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/preview.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/preview.png" width="1080" height="2424" alt="Android　緑の旗から市松模様の旗までが今回のコースです。下の青いボタンで案内を始めます。"></a>
    <figcaption>Android　緑の旗から市松模様の旗までが今回のコースです。下の青いボタンで案内を始めます。</figcaption>
  </figure>
</div>

### 1.3 案内を準備して出発する

山間部などで電波が途切れそうなときは、詳細から「オフライン準備開始」を押します。**地図の保存とターン案内の準備は別々に進みます。** 圏外に入る前に両方を確認してください。[準備画面の読み方](#offline)

準備画面を開いたら「戻る」で詳細に戻ります。「ルート走行開始」をタップします。出発できる区間の案内が整うまで待ち、地図に青い線と進捗が出たことを確認します。スタートから離れているときは、安全に通れる道を選んでコースに合流してください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/prepared.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/prepared.png" width="1080" height="2424" alt="Android　両方に「保存済み」と表示され、地図の保存が完了しました。"></a>
    <figcaption>Android　両方に「保存済み」と表示され、地図の保存が完了しました。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/running.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/running.png" width="1080" height="2424" alt="Android　案内中の地図。全長5.7kmのうち1.5kmの地点にいます。"></a>
    <figcaption>Android　案内中の地図。全長5.7kmのうち1.5kmの地点にいます。</figcaption>
  </figure>
</div>

### 1.4 記録を残す・次の曲がり角を見る

- **走った跡を残したいとき**は「☰」→「走行記録も開始」をタップします。記録を開始する前の走行は残りません。
- **コースを辿るとき**は青い線と白い矢印を見ます。画面上の次のターンまでの距離と矢印で、曲がる位置と方向を確認します。青線から外れたら[復帰方向の見方](#detour)を確認します。
- **先の道を少し見たいとき**は地図をドラッグします。追従をONにしたままなら、指を離してしばらくすると現在地へ戻ります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/active.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/active.png" width="1080" height="2424" alt="Android　案内中のメニュー。下の「走行記録も開始」を押すと、ここから記録が残ります。"></a>
    <figcaption>Android　案内中のメニュー。下の「走行記録も開始」を押すと、ここから記録が残ります。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/turn.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/turn.png" width="1080" height="2424" alt="Android　右折まで198m。黄色い矢印の位置と、右に曲がる青線を確認します。"></a>
    <figcaption>Android　右折まで198m。黄色い矢印の位置と、右に曲がる青線を確認します。</figcaption>
  </figure>
</div>

### 1.5 休憩する・走行を終える

休憩中の移動を記録に含めたくないときは「☰」→「Ⅱ」（一時停止）、出発時に「再開」を押します。

走り終えたら「☰」→「■」（終了）を選びます。案内と記録を一緒に使っていたら「両方終了」を選び、走行名と距離を確認して「保存」を押します。「走行ログ」を開いて記録を見返せます。案内だけで走った場合、保存する走行記録はありません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/end.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/end.png" width="1080" height="2424" alt="Android　案内と記録を終えるときは「両方終了」です。"></a>
    <figcaption>Android　案内と記録を終えるときは「両方終了」です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/save.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/save.png" width="1080" height="2424" alt="Android　走行名、距離、獲得標高を確かめて「保存」を押します。"></a>
    <figcaption>Android　走行名、距離、獲得標高を確かめて「保存」を押します。</figcaption>
  </figure>
</div>

**記録だけを取りたいとき**は、GPXを開かずに「☰」→「記録開始」で出発できます。[走行ログの使い方](#ride-log)もご覧ください。

<a id="map-controls"></a>

## 2. 地図を動かす・現在地に戻る

縦画面では上に走行情報、下に青い操作バーがあります。横画面では両側に分かれ、中央を地図に使えます。メニューの下の項目が見えないときは、項目の上で指を上へ滑らせてください。

<div class="screens">
  <figure class="wide">
    <a href="https://xtz690.github.io/gpx-compass/manual/images/turn-land.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/turn-land.png" width="2424" height="1080" alt="Android　横画面で右折まで98mの例。右端に地図の操作ボタンが並びます。"></a>
    <figcaption>Android　横画面で右折まで98mの例。右端に地図の操作ボタンが並びます。</figcaption>
  </figure>
</div>

### 2.1 青い操作バーの5つのボタン

| ボタン | 意味と操作 |
| --- | --- |
| メニュー（横3本線） | メインメニューを開く。メニュー表示中は地図へ戻るために使う |
| 地図の向き | ノースアップ（北が上）とヘディングアップ（進行方向が上）を切り替える |
| 現在地追従 | 現在地を追い続けるか、任意の場所に地図を固定するかを切り替える。案内中の一時停止にも連動する |
| − | 地図を縮小し、広い範囲を表示する |
| ＋ | 地図を拡大し、細かい位置関係を確認する |

縦画面ではメニュー側から上記の順に並びます。横画面の縦長操作バーでは、上から「＋、−、現在地追従、地図の向き、メニュー」の順です。

ノースアップでは自車の矢印が地図上で回転します。ヘディングアップでは地図が回転し、進行方向の先を広く表示します。画面の縦／横固定は別の設定で、「表示 → 画面の向き」から変更します。

### 2.2 指で地図を操作する

- ドラッグ：地図を移動します。
- ピンチ：地図を拡大／縮小します。地図エンジンの標準ジェスチャーも利用できます。
- 現在地追従ONのまま地図を動かす：指を離してから約5秒後に現在地へ戻ります。先の道を一時的に確認するのに使えます。
- 長く同じ場所を見たいときは、追従をOFFにします。現在地の取得は続きます。

**ドラッグと追従OFFの違い**　地図を少し動かすだけなら案内と記録は続きます。案内中に追従ボタンでOFFにすると案内が一時停止し、同時に記録しているときは記録も止まります。追従をONに戻すと、この操作で止めた案内と記録が再開します。手動で一時停止した場合は「再開」を押してください。記録だけのときは、追従を切っても記録は続きます。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/north.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/north.png" width="1080" height="2424" alt="Android　北を上に固定した地図。方位磁針に「N」が出ています。"></a>
    <figcaption>Android　北を上に固定した地図。方位磁針に「N」が出ています。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/follow.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/follow.png" width="1080" height="2424" alt="Android　追従を切ると地図を自由に動かせます。中央の追従ボタンで戻ります。"></a>
    <figcaption>Android　追従を切ると地図を自由に動かせます。中央の追従ボタンで戻ります。</figcaption>
  </figure>
</div>

### 2.3 条件によって出る表示

| 表示 | 意味・操作 |
| --- | --- |
| GPXルート走行開始 | GPXを地図に表示しているが案内を始めていない待機状態。押すと開始操作へ進む |
| 地図の準備中・圏外など | 「地図」で選択中の種類を確認する。圏外では保存済みの範囲を確認する |
| オフライン地図の取得進捗 | 地図を保存中。HUDの進捗表示をタップすると準備状況を確認できる |
| ルート案内終了のサマリー | 案内区間の距離・時間などを示す。記録が続いている場合は継続中と表示される |
| 保存済みログの名前と閉じるボタン | 過去の走行ログを全画面で閲覧中。閉じるとログ詳細へ戻る |
| 著作権・出典表示 | 表示している地図データの提供元を確認する |

操作バーが隠れている場合の復帰は[表示メニュー](#display-menu)を参照してください。

<a id="hud"></a>

## 3. 速度・時刻・距離・標高の読み方

地図の上に重なる情報欄をHUDと呼びます。時計と方位磁針は先頭行、速度計は地図上に独立しています。案内を始めると、距離や次のターンの情報が加わります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/hud.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/hud.png" width="1080" height="2424" alt="Android　全長28.1kmのうち12.2kmを通過。次の右折は874m先です。"></a>
    <figcaption>Android　全長28.1kmのうち12.2kmを通過。次の右折は874m先です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-map.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-map.png" width="1206" height="2622" alt="iPhone　案内開始前の地図。速度を取得できないときは「--」と表示します。"></a>
    <figcaption>iPhone　案内開始前の地図。速度を取得できないときは「--」と表示します。</figcaption>
  </figure>
</div>

### 3.1 速度

`42 kph`などの数字は、アプリが現在採用している速度です。`kph`はkm/hと同じ意味です。外部センサーを使用している場合も、この欄には採用された速度を表示します。

- `0`：有効な速度情報があり、停止しています。
- `--`：表示できる速度情報がありません。
- 数字は整数に丸めて表示します。車両の速度計とは測定方法が異なり、差が出ることがあります。

Androidは「表示 → 速度表示」で速度計を隠せます。iPhoneでは速度表示の切り替えはありません。

### 3.2 方位磁針・電池残量・位置情報

赤白の磁針は、地図上の北の向きを示します。赤側が北です。ノースアップでは北が上、ヘディングアップでは地図の回転に合わせて針が回ります。自車の進行方向を示す矢印とは役割が違います。

磁針を短くタップすると、北を上にする表示と進行方向を上にする表示が切り替わります。磁針の背景は電池残量の目安です。

時計の横の小さな印は位置情報の状態です。Androidでは精度の目安が良い順に、緑、白、黄、赤の丸になります。**赤い×は精度が分からないか、位置情報が古い状態**です。走行の再現例でも×が出ています。実際の走行では空の開けた安全な場所に停まり、位置情報の許可と現在地を確認してください。

### 3.3 現在時刻と経過時間

| 項目 | 読み方 |
| --- | --- |
| 現在時刻 | 端末の現在時刻。案内や記録の開始前でも表示する |
| 経過時間 | 案内開始からの時間を優先。案内をしておらず記録中なら、記録開始からの時間 |
| `(0.1h)` | 時間を小数で表した例。0.1時間は約6分。案内や記録を始める前は現在時刻だけを表示する |
| 色が変わり、ゆっくり点滅する経過時間 | 一時停止中。経過時間の積算を止めている |

現在時刻の横に経過時間が表示されます。走行前と一時停止中では、時間の表示や点滅のしかたが変わります。

### 3.4 距離進捗バー（青）

GPX案内中の`→ 12.2/28.1`は、**ルート上の現在の進捗12.2km／ルート全長28.1km**を表します。バーの青い部分が進捗、暗い部分がその先の区間です。

分子はGPX上の位置から求めた距離です。寄り道で実際に走った距離をすべて足した値ではありません。実走距離は走行ログで確認します。待機中やフリー走行記録だけの場合は、GPXの進捗バーを表示しません。

案内中に距離進捗バーをタップすると、ルートの操作画面を開けます。

### 3.5 標高進捗バー（アンバー／黄橙色）

「表示 → 標高進捗表示」をONにすると、標高を計算できるGPXの案内中に表示します。iOSの項目名は「標高進捗」です。

`↑ 343/759`は、**ルート上でここまでに予定されている累積上昇量343m／ルート全体の予定獲得標高759m**です。現在地の海抜高度ではありません。下りで分子が減る表示でもありません。

数値はGPXの標高を平滑化して計算したものです。寄り道やGPS実測から得られた実走獲得標高は、終了画面や走行ログの別の値になります。GPXの標高が欠損して計算できない場合や、上昇量がない場合などは表示しません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/elevation.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/elevation.png" width="1080" height="2424" alt="Android　予定の上昇量759mのうち343mまで進んだ例。下のグラフは目の前の登りです。"></a>
    <figcaption>Android　予定の上昇量759mのうち343mまで進んだ例。下のグラフは目の前の登りです。</figcaption>
  </figure>
</div>

### 3.6 次のターンを示すコマ図パネル

白い半透明背景・青い枠のパネルです。次の案内を1件だけ表示します。

| 部分 | 意味 |
| --- | --- |
| 左の累積距離 | そのターン／ゴールがGPXの始点から何kmの位置にあるか |
| 中央の残距離 | 現在の進捗から、そのターン／ゴールまで何km・何mか |
| 右の矢印 | 曲がる方向。左・右などの進路を簡潔に示す |
| チェッカーフラッグ | 次の表示対象がルートのゴール |

たとえば左から「13.05」「198m」「右矢印」とあれば、曲がるのはスタートから約13.05kmの地点で、今いるところからあと198mです。中央の残距離は1km未満になるとmに変わります。横画面の例は[第2章](#map-controls)にあります。

表示範囲は「表示 → ターンガイド表示」でOFF／2km以内／常時を選びます。音声のON／OFFは「音声案内」の別設定です。パネルを表示していても、音声をOFFにできます。

地図の矢印と音声がどの地点を示すかは[次のターン](#next-turn)を参照してください。

ターンへ接近すると地図が自動拡大し、通過後に元の縮尺へ戻ります。途中で自分でズームした場合は、その操作を優先します。

パネルをOFFにすると、Androidでは地図のターン矢印も消えます。iPhoneではパネルを消しても地図の矢印が残る場合があります。

### 3.7 ゴールまでの距離

右端が市松模様の旗なら、次の目標はゴールです。左がゴールの位置、中央がそこまでの残り距離です。下の例では、全長5.69kmに対して残りは4.06kmです。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/recording.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/recording.png" width="1080" height="2424" alt="Android　記録を追加した地図。時刻の左に記録中の印が出ます。"></a>
    <figcaption>Android　記録を追加した地図。時刻の左に記録中の印が出ます。</figcaption>
  </figure>
</div>

### 3.8 地図取得の進捗

オフライン地図の取得中は、枚数や進捗をHUDに表示します。走行距離の進捗とは別の表示です。タップして取得状況を確認し、必要なら準備画面で中止します。取得の完了を待たずに案内できますが、未取得地域の圏外表示はできない場合があります。

### 3.9 登坂フォーカス（Androidのみ）

「表示 → 登坂フォーカス表示」をONにすると、GPXから検出したまとまった登りの約1km手前から、坂の断面と登頂までの情報を表示します。iOS版には、この画面と設定はまだありません。

| 要素 | 意味 |
| --- | --- |
| 坂の断面図 | GPXの標高に基づく、この登り周辺の形。横方向はルート距離、縦方向は標高 |
| 黄橙色の線 | 上り区間 |
| 青い線 | 下り区間。登坂区間内の一時的な下りも表示する |
| 白い縦線と位置の印 | 現在のルート進捗に対応する位置 |
| `登りまで`と`→ 850m` | 登坂区間の始点までの距離 |
| 登坂中の`→ 4.1km` | 登頂までの残りルート距離 |
| 登坂中の`↑ 218m` | 登頂までに予定される残り上昇量 |
| `登頂！`と`↑ 280m` | 登坂区間を通過したことと、その登り全体の予定獲得標高 |

GPS高度から現在の斜度を測る画面ではありません。登坂カテゴリやランクの表示もありません。標高を計算できないルートでは表示せず、逸脱中は最後のオンルート進捗で停止します。

縦画面では地図の下部、横画面ではHUDの下部を確認します。横画面では次のターンと登坂の情報は別々の行に表示されます。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/climb.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/climb.png" width="1080" height="2424" alt="Android　登りの残りは約1.2km。頂上までの上昇量は約96mです。"></a>
    <figcaption>Android　登りの残りは約1.2km。頂上までの上昇量は約96mです。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/wide.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/wide.png" width="1080" height="2424" alt="Android　さらに進むと、この登りの残りは563m、上昇量は33mです。"></a>
    <figcaption>Android　さらに進むと、この登りの残りは563m、上昇量は33mです。</figcaption>
  </figure>
</div>

<div class="screens">
  <figure class="wide">
    <a href="https://xtz690.github.io/gpx-compass/manual/images/climb-land.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/climb-land.png" width="2424" height="1080" alt="Android　横画面では右下で登りの形と残りを確認できます。"></a>
    <figcaption>Android　横画面では右下で登りの形と残りを確認できます。</figcaption>
  </figure>
</div>

<a id="map-symbols"></a>

## 4. GPXルート案内とターンの見方

<a id="next-turn"></a>

### 4.1 曲がる位置を見つける

先にパネルで残り距離と左右を確かめ、交差点が近づいたら地図上の曲がる矢印と青線を照らし合わせます。白い小さな矢印が続くところは、コースを辿る向きを表しています。

GPX Compassは端末内でGPXの点列と道路網を照合し、進路の判断が必要な地点を案内します。すべての交差点で案内が出るわけではありません。道が新しい場合や、並行する道路・複雑な分岐では案内が抜けたり、実際の形状と異なったりすることがあります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ahead.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ahead.png" width="1080" height="2424" alt="Android　右折まで406m。まずは表示の距離で曲がり角を見積もります。"></a>
    <figcaption>Android　右折まで406m。まずは表示の距離で曲がり角を見積もります。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/close.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/close.png" width="1080" height="2424" alt="Android　右折まで134m。黄色い矢印がカーブに沿って見えています。"></a>
    <figcaption>Android　右折まで134m。黄色い矢印がカーブに沿って見えています。</figcaption>
  </figure>
</div>

次に曲がる1地点を地図上で示し、距離に応じて矢印の見え方を変えます。近づくと地図が自動で拡大し、通過後に元の縮尺へ戻ります。「2km以内」は[ターンパネル](#hud)の表示範囲です。

### 4.2 線の凡例

| 色・形 | これは何か | どう使うか／注意 |
| --- | --- | --- |
| 太い青線 | 読み込んだGPXルート | 予定されている道筋を確認する。読み込んだだけの待機状態でも表示する |
| 青線を覆う太い灰色線 | 走行済みと判定されたルート区間 | ルートのどこを通ったかを確認する。実際のGPS軌跡とは別に保持する |
| 自車から続く灰色の軌跡 | 実際に走ったオンルート／フリー走行の軌跡 | 実走経路を確認する。Androidでは点線、iPhoneでは青線より細い実線 |
| 赤い軌跡（破線） | GPXルートの外を走った軌跡 | どこでルートを離れ、どのように走ったかを確認する。これ自体が復帰経路を案内する線ではない |
| 現在地からルートへ向かう緑の点線 | ルート復帰の方向ガイド | 「ルートはあちら」という直線の目安。道路を検索した経路ではなく、通行できる道とは限らない |
| 紫の同心円・破線 | 距離リング | 自車を中心とする100m・500m・1kmの直線距離の目安。「表示」でON／太さを設定する |
| ティール（青緑）の実線 | 保存済み走行ログのルート案内区間 | 過去の実走を閲覧している表示。現在の案内ルートを変更しない |
| 青灰色の破線 | 保存済み走行ログのフリー走行区間 | GPX案内なしで記録した区間を示す |
| ティールの破線 | 区間情報を持たない旧形式の保存ログ | 全体を旧ログとして表示する |

灰色の「走行済みルート」と「実走軌跡」は重なって見えることがあります。ルート上を2周する場合など、すでに一度通った部分は灰色のままです。また、地図上の直近軌跡の表示と、終了時に保存する走行ログは同じ表示範囲とは限りません。保存するには、走行記録を明示的に開始してください。

### 4.3 矢印と端点

| 表示 | 意味・操作 |
| --- | --- |
| 自車マーカー | 現在地と進行方向。追従OFFでも更新される |
| 白い1山の矢印（シェブロン） | GPXをたどる方向。ルートの反転で向きも変わる |
| 黄色いターン矢印 | 次に曲がる位置と方向。白い矢印とは役割が違う |
| スタートの旗／端点 | 現在選んでいる方向でのルート始点 |
| チェッカーフラッグのゴール | 現在選んでいる方向でのルート終点 |

進行方向が分かるときは矢印、分からないときは丸い印が現在地です。赤い自車矢印だけでコースを外れたとは限りません。

GPSが弱い場所では、外部速度センサーと直前の正常なルート位置を使って進捗を推定する場合があります。これはルート上を進んだと仮定した位置です。推定した座標をGPSの実測点として走行ログに追加することはありません。

<a id="detour"></a>

### 4.4 コースを離れたら

**緑の点線は、戻る方向を示す直線です。** 川や線路を横切っていても、そのまま進める意味ではありません。安全な場所に停まり、地図を縮小して、実際に通れる道路から青い線へ戻ってください。復帰が確定すると通常の案内に戻ります。

給油などで意図して離れる場合は、走行中の「ルート」から[寄り道モード](#side-trip)を使えます。

### 4.5 グループの仲間のマーカー

グループ参加中は、仲間を暖色の丸いバッジと小さい方位三角で表示します。丸の中の1〜2文字（数字の名前は最大3桁）は自動で割り当てられる短縮名です。短縮名が取得できない場合は番号を表示します。自分は通常の自車マーカーを使います。

仲間のバッジをタップすると、正式な表示名や位置の詳細を確認できます。最終測位時刻・何秒前か・精度・推測位置／模擬走行の表示も確認してください。古い位置は薄くなり、30秒以内・2分以内・10分以内で表示を変え、10分を超えた位置などは地図から隠します。一時停止中の仲間は地図表示から外れるため、参加状態は「メンバー一覧」で確認します。

全員の位置をまとめて見たい場合は「グループライド → メンバー一覧 → 全員を地図に表示」を使います。この操作では現在地追従が解除されるので、自車へ戻るには追従をONにしてください。

<a id="main-menu"></a>

## 5. メインメニューと走行中の操作

「☰」をタップして開きます。画面上の戻るボタンで一つ前のページへ、青いバーのメニューボタンで地図へ戻れます。操作項目が収まりきらないときは一覧を上下にスクロールします。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/menu.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/menu.png" width="1080" height="2424" alt="Android　「ルート」からコースを選びます。下部のフォルダはファイル選択への近道です。"></a>
    <figcaption>Android　「ルート」からコースを選びます。下部のフォルダはファイル選択への近道です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-menu.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-menu.png" width="1206" height="2622" alt="iPhone　「走行記録開始」はメニューの下部にあります。"></a>
    <figcaption>iPhone　「走行記録開始」はメニューの下部にあります。</figcaption>
  </figure>
</div>

### 5.1 メニューから探す

| やりたいこと | 開く項目 |
| --- | --- |
| 地図の種類を変える、保存地図を削除する | [地図](#map-menu) |
| GPXの読込、反転、準備、案内開始、共有 | [ルート](#route-menu) |
| 仲間を招待する、位置やコースを共有する | [グループライド](#group-ride) |
| 実際に走った道を見返す、軌跡を書き出す | [走行ログ](#ride-log) |
| 進捗・距離リング・画面の向き・電力消費を調整する | [表示](#display-menu) |
| 曲がり角や逸脱の読み上げを選ぶ | [音声案内](#voice-menu) |
| 速度センサーやリモコンを使う | [外部デバイス](#devices) |
| バージョン、使い方、地図の出典を調べる | [このアプリについて](#about) |

### 5.2 下部の案内と記録の操作

メニュー下部の操作は走行状態で変わります。案内や記録を始めたら、中央の文字で状態を確認し、左の「Ⅱ／▶」で一時停止・再開、右の「■」で終了します。

| 操作／状態 | 使い方 |
| --- | --- |
| ルート読込 | 案内・記録をしていないときの読込入口。GPXを選ぶ |
| 記録開始 | 実走軌跡の記録を開始する。GPXがなくても使える |
| 走行記録も開始 | 案内中に記録を追加する。案内進捗や案内時間はリセットしない |
| 一時停止 | 有効な案内と記録をまとめて止める。距離・時間・軌跡の積算と案内音声を停止する |
| 再開 | 同じルート・記録の続きを再開する |
| 終了 | 有効な機能を終了する。案内と記録を併用中は終了する対象を選ぶ |
| ルート案内中／走行記録中／案内・記録中 | 動作中の機能を示す。途中で記録を加えたら両方が有効か確認する |
| 一時停止中 | 案内／記録が停止している状態。「再開」で続ける |

一時停止中も現在地の表示や地図操作は可能です。休憩中の移動を走行記録に含めたくないときに使います。案内と記録の片方だけを一時停止する設定はありません。グループの位置共有はこの操作とは独立しているため、必要なら別途停止してください。

案内と記録を併用中の終了では「ルート案内のみ終了」「走行記録のみ終了」「両方終了」から選びます。記録を終了すると走行名と結果の確認画面が開きます。「保存」でログとして残します。破棄する場合は画面の長押し操作など、明示的な破棄操作を使います。

走行記録は開始した時点からのデータを保存します。案内を先に開始していても、記録開始前の軌跡をさかのぼってログへ入れることはありません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/both.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/both.png" width="1080" height="2424" alt="Android　「案内・記録中」の左が一時停止、右が終了です。"></a>
    <figcaption>Android　「案内・記録中」の左が一時停止、右が終了です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/paused.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/paused.png" width="1080" height="2424" alt="Android　「一時停止中」は左の三角ボタンで再開します。"></a>
    <figcaption>Android　「一時停止中」は左の三角ボタンで再開します。</figcaption>
  </figure>
</div>

**休憩のあとに**　メニューで一時停止したときは、走り出す前に「再開」を押します。案内を終えても、記録だけ続けることができます。自宅などを軌跡に含めたくないときは、手前で記録を終了して保存してください。

<a id="map-menu"></a>

## 6. 地図を選ぶ・保存地図を管理する

### 6.1 地図の選び方

「☰」→「地図」を開き、使いたい地図をタップします。切り替えても、読み込んだGPXや走行記録はそのままです。ルート詳細のプレビューにも選んだ地図を使います。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/maps.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/maps.png" width="1080" height="2424" alt="Android　「地図」でOSMと地理院を切り替えます。"></a>
    <figcaption>Android　「地図」でOSMと地理院を切り替えます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-maps.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-maps.png" width="1206" height="2622" alt="iPhone　「地図ソース」で切り替えます。下のボタンは保存した地図の一括削除です。"></a>
    <figcaption>iPhone　「地図ソース」で切り替えます。下のボタンは保存した地図の一括削除です。</figcaption>
  </figure>
</div>

| 地図 | 見比べるポイント |
| --- | --- |
| OpenStreetMap（OSM） | 道路のつながりや交差点、地名を確認します。拡大すると細い道や周囲の施設が見やすくなります。 |
| 地理院標準 | 国土地理院の地図です。山間部では等高線や川、周辺の地形も手がかりになります。 |

同じ場所を表示しても、道路や地名の収録時期と表現が異なります。青いコース線と地図の道がずれて見えるときは、縮尺を変えたり、もう一方の地図と見比べたりしてください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/compare-osm.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/compare-osm.png" width="1080" height="2424" alt="Android　OpenStreetMapで道路と分岐を確認します。"></a>
    <figcaption>Android　OpenStreetMapで道路と分岐を確認します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/gsi.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/gsi.png" width="1080" height="2424" alt="Android　山間部を拡大した地理院標準。細い等高線が密なところは急な斜面です。"></a>
    <figcaption>Android　山間部を拡大した地理院標準。細い等高線が密なところは急な斜面です。</figcaption>
  </figure>
</div>

### 6.2 圏外で使う前に

地図が読み込み中のときにも、一部が灰色に見えることがあります。通信できる場所で少し待ち、拡大・縮小して表示を確認してください。「地図」で種類を選ぶだけでは、これから走る全区間の地図は保存されません。[ルート詳細から事前に保存](#offline)します。圏外で地図の一部が空白になったら、保存したコースの範囲内に戻し、縮尺を変えてみてください。通信や保存状況によって、選択した地図から、利用できる保存済み地図に表示が切り替わることがあります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/compare-gsi.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/compare-gsi.png" width="1080" height="2424" alt="Android　地理院標準の一部が灰色の例です。読み込みが終わらない場合は保存範囲や通信を確認します。"></a>
    <figcaption>Android　地理院標準の一部が灰色の例です。読み込みが終わらない場合は保存範囲や通信を確認します。</figcaption>
  </figure>
</div>

### 6.3 保存した地図を削除する

端末の容量を空けたい場合は、地図メニューの一番下にあるオフライン地図の削除ボタンを押します。確認画面で対象を読んでから実行します。**複数のルートで使う保存地図もまとめて削除されます。** GPXの原本や走行ログは残ります。次の走行前に、必要なルートの地図をもう一度準備しましょう。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/delete-maps.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/delete-maps.png" width="1080" height="2424" alt="Android　全ルートの地図が対象です。残すときは「キャンセル」を選びます。"></a>
    <figcaption>Android　全ルートの地図が対象です。残すときは「キャンセル」を選びます。</figcaption>
  </figure>
</div>

<a id="route-menu"></a>

## 7. ルートを読み込む・準備する・共有する

「ルート」には、今後走る予定のコースを保存します。実際に走って保存した記録は「走行ログ」にあります。

### 7.1 ルートライブラリ一覧

「ルート」を開くと、端末に保存したGPX原本の一覧を表示します。ルート名と距離を見て選ぶと、地図プレビュー付きの詳細を開きます。案内中のルートには案内中／一時停止中などの表示が付きます。

| 項目 | 意味・操作 |
| --- | --- |
| ルート読込 | OSのファイル選択画面からGPXを選ぶ |
| ルート受信 | GPX Compassの共有QR／リンクを受け取る。利用できる版の条件は後述 |
| 保存済みルートの行 | 詳細を開く。閲覧だけでは現在の案内を切り替えない |
| 原本を利用できません／原本欠損 | 保存ファイルを読めない状態。同じ原本を読み込み直すか、不要なら削除する |
| 保存索引のエラーと再試行 | 一覧の読込に失敗した状態。「再試行」で再読込する |

ファイル・QR・グループから同じGPX原本を取り込んだ場合は、同じ原本を1つの項目にまとめます。保存したルートは次回起動時も使えます。端末間でライブラリを自動同期する機能ではありません。

GPXはファイル選択のほか、対応するURLの共有からも取り込めます。Ride with GPSのルート／トリップリンクにも対応します。共有元にログインが必要なファイルや、非公開リンクは読み込めない場合があります。

**iPhoneでほかのアプリから共有するとき**　 共有シートでGPX Compassを選んだ後、本体アプリを開くと共有内容を取り込みます。共有画面を閉じただけで案内が開始されるわけではありません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/empty.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/empty.png" width="1080" height="2424" alt="Android　初めての一覧。左下がファイルの読込、右下が共有ルートの受信です。"></a>
    <figcaption>Android　初めての一覧。左下がファイルの読込、右下が共有ルートの受信です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/picker.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/picker.png" width="1080" height="2424" alt="Android　ファイルの選択例。一覧から目的のGPXをタップします。"></a>
    <figcaption>Android　ファイルの選択例。一覧から目的のGPXをタップします。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-routes.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-routes.png" width="1206" height="2622" alt="iPhone　ファイルを開くには左下の「ルート読込」を使います。"></a>
    <figcaption>iPhone　ファイルを開くには左下の「ルート読込」を使います。</figcaption>
  </figure>
</div>

複数の原本を整理するには、一覧のルート名を長押しして削除の選択を始めます。ほかの項目もタップで選び、名前と件数を確かめて「○件を削除」を押します。やめるときは「キャンセル」を選びます。案内に使用中の原本は先に案内を終えてください。地図の保存データは別に管理されます。

### 7.2 ルート詳細の全項目

| 項目 | 意味・操作 |
| --- | --- |
| 地図プレビュー | 選択した地図の上で全体の形、スタートとゴールを確認する |
| ルート名と鉛筆 | 鉛筆を押して表示名を変更する。空欄は不可、80文字以内。GPX原本の内容は書き換えない |
| 距離 | GPX上のルート全長 |
| 獲得標高 | GPXから計算した予定上昇量。「計算中」は解析中、`--`は計算不能 |
| 準備状態 | 表示地図の取得と道路網を使う案内の準備を別々に確認する。「R1道路網案内」の地点数は曲がり角の案内数。照合率は道路網と照合できた割合で、地図の保存率とは異なる |
| 地理院の標高で更新 | 標高が不足した場合などに地理院の標高を取得して、結果を確認する |
| GPXファイルを保存 | 予定コースのGPXを端末やファイルサービスへ書き出す。走行ログとは別 |
| オフライン準備開始／準備状況 | 選択中のコースに必要な地図と案内を準備し、進み具合を確認する |
| ルート反転 | GPXを逆方向にたどる設定へ変更する。スタート／ゴールと案内方向が入れ替わる。原本はそのまま保持する |
| このルートを共有 | QR／リンクによる単独ルート共有を開く。利用できる版の条件は後述 |
| ルート走行開始 | 選択したルートの案内を開始する。別ルートを案内中なら切替を確定する。走行記録と一時停止状態は保持する |
| 地図に戻る（iPhoneは「地図へ戻る」） | 案内中のルート詳細を閉じて地図を表示する |
| ルート案内を停止 | 案内だけを終える。記録を併用していた場合は記録が続く |
| ライブラリから削除 | この端末のGPX原本を削除する。iOSは「ルート原本を削除」。確認して実行する。使用中の原本は先に案内を終了する |

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/detail.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/detail.png" width="1080" height="2424" alt="Android　詳細を上にスクロールすると共有、保存、削除が見えます。"></a>
    <figcaption>Android　詳細を上にスクロールすると共有、保存、削除が見えます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/rename.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/rename.png" width="1080" height="2424" alt="Android　鉛筆を押した画面。後で探しやすい名前を付けます。"></a>
    <figcaption>Android　鉛筆を押した画面。後で探しやすい名前を付けます。</figcaption>
  </figure>
</div>

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/reverse.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/reverse.png" width="1080" height="2424" alt="Android　反転後はスタートとゴールの旗が入れ替わります。"></a>
    <figcaption>Android　反転後はスタートとゴールの旗が入れ替わります。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/export.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/export.png" width="1080" height="2424" alt="Android　保存先とファイル名を確認してGPXを書き出します。"></a>
    <figcaption>Android　保存先とファイル名を確認してGPXを書き出します。</figcaption>
  </figure>
</div>

**標高を補いたいとき**　「地理院の標高で更新」を選び、通信できる状態で取得します。獲得標高の変化や取得できなかった点を確認してから反映します。地形に基づく高さのため、橋の上やトンネル内では実際に通る高さと異なる場合があります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/height.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/height.png" width="1080" height="2424" alt="Android　標高の取得前に、既存の標高も置き換わることを確認します。"></a>
    <figcaption>Android　標高の取得前に、既存の標高も置き換わることを確認します。</figcaption>
  </figure>
</div>

### 7.3 開始・切り替え・削除

選んだルートを走るときは、走行方向を決めて「ルート走行開始」を押します。すでに別のルートを走行中なら、切り替え先の名前を確認して確定します。新しいルートの進捗に切り替わりますが、継続中の走行記録は残ります。詳細を開いただけでは切り替わりません。

案内中のルート詳細から地図へ戻る場合は「地図に戻る」を使います。案内のみ終えたいときはルート案内の停止を選びます。端末から原本を消したいときは、終了後にライブラリの削除操作を使います。公開した共有リンクがあれば、必要に応じて別途共有も停止します。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/in-use.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/in-use.png" width="1080" height="2424" alt="Android　案内中は一覧に「走行中のルート」と表示されます。"></a>
    <figcaption>Android　案内中は一覧に「走行中のルート」と表示されます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/delete-route.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/delete-route.png" width="1080" height="2424" alt="Android　削除する原本の名前を確認します。残したいときはキャンセルします。"></a>
    <figcaption>Android　削除する原本の名前を確認します。残したいときはキャンセルします。</figcaption>
  </figure>
</div>

<a id="side-trip"></a>

### 7.4 給油や休憩で寄り道する

案内中の「ルート」を開いて寄り道モードをONにします。ルートから意図的に離れている間、逸脱を知らせる音声を抑えます。

| 項目／状態 | 意味・操作 |
| --- | --- |
| 寄り道モード | ONにすると、逸脱開始と繰り返しの逸脱音声を抑える。iOSの詳細では「迂回モード ON／OFF」と表示する |
| 逸脱待ち | まだルート上。離れるまで、最後の正常なルート上位置を更新している |
| 寄り道中 | 逸脱を確定し、その前のルート上位置を戻る目標として保持している |

記録を併用していれば寄り道中も記録は続きます。戻るときは[緑の点線](#detour)を方向の目安にしてください。復帰が確定すると通常の案内に戻ります。寄り道を取りやめるときは同じ設定をOFFにします。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/side-trip.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/side-trip.png" width="1080" height="2424" alt="Android　案内中のルート詳細。寄り道モードがONになっています。"></a>
    <figcaption>Android　案内中のルート詳細。寄り道モードがONになっています。</figcaption>
  </figure>
</div>

<a id="offline"></a>

### 7.5 オフライン準備

出発前に通信が安定した場所でルート詳細を開き、「オフライン準備開始」を押します。距離が長いほど時間と保存容量が必要です。Wi-Fiを使う場合は、接続中に次の2点を確認してください。

1. **ターン案内**　道路網データの取得とGPXの照合が進みます。通常の案内を始めるには、先頭2.5km（短いルートでは全区間）の案内が確定している必要があります。照合できない区間では、曲がり角の案内が出ないことがあります。
2. **地図の保存**　OpenStreetMap、地理院標準の順にコース周辺を保存します。案内が始められても、地図がすべてそろったとは限りません。圏外に入る前に両方の完了を確認しましょう。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/prepare.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/prepare.png" width="1080" height="2424" alt="Android　地図の保存が始まったところです。画面を開いたまま進み具合を確認します。"></a>
    <figcaption>Android　地図の保存が始まったところです。画面を開いたまま進み具合を確認します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/preparing.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/preparing.png" width="1080" height="2424" alt="Android　OSMの保存が終わり、地理院標準を保存しています。"></a>
    <figcaption>Android　OSMの保存が終わり、地理院標準を保存しています。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/prepared.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/prepared.png" width="1080" height="2424" alt="Android　両方に「保存済み」と表示され、地図の保存が完了しました。"></a>
    <figcaption>Android　両方に「保存済み」と表示され、地図の保存が完了しました。</figcaption>
  </figure>
</div>

| 表示・操作 | 確認すること |
| --- | --- |
| 枚数・容量・対象範囲 | これから取得する量と端末の空き容量を確認します。 |
| 取得中・進捗バー | 取得した量を示します。案内中の距離を示すバーとは別です。 |
| キャンセル／中止 | 準備を途中で止めます。すでに保存されたデータは残ります。 |
| 再試行 | 通信と空き容量を確認し、不足分を再度取得します。 |
| 地図の出典・地理院タイル利用案内 | データの提供元と利用条件を確認します。 |

メニューを閉じても開始済みの準備は続きますが、バックグラウンド動作には端末側の制限があります。完了を確認するまではアプリを前面にしておくと安心です。保存されるのはルート周辺です。大きく離れたり、広域まで縮小したりすると、保存範囲の外は表示できないことがあります。

### 7.6 ルートを相手に渡す

ファイルで渡すなら「GPXファイルを保存」で書き出し、保存したファイルを共有してください。近くの相手にQRで渡す場合は「このルートを共有」、グループの全員へ配る場合は[グループのコース](#courses)を使い分けます。

**対応状況**　単独ルートのQR・リンクは共有サービスを利用できるAndroid版で使えます。iPhoneの1.0.2では単独共有を使えません。グループでのコース配布は別の機能です。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/share.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/share.png" width="1080" height="2424" alt="Android　ファイルと注意事項を確認する画面。相手に渡してよい場合だけQRを作ります。"></a>
    <figcaption>Android　ファイルと注意事項を確認する画面。相手に渡してよい場合だけQRを作ります。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/receive.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/receive.png" width="1080" height="2424" alt="Android　QRを読み取るか、受け取ったリンクを貼り付けます。"></a>
    <figcaption>Android　QRを読み取るか、受け取ったリンクを貼り付けます。</figcaption>
  </figure>
</div>

| 送る側の項目 | 意味・操作 |
| --- | --- |
| GPX名・距離・容量・注意文 | 共有する対象を確認する。GPX原本の時刻・コメントなども渡る |
| QRを作成／アップロード再試行 | 原本をアップロードし、共有QRを発行する。通信失敗時は同じ要求で再試行する |
| QRと有効期限 | 発行完了したリンク。公開完了から24時間有効 |
| リンクを共有／コピー | QRを撮影できない相手へ、OSの共有機能などでリンクを渡す |
| 共有を停止 | 新しい受信を停止する。すでに相手が保存したコピーは削除できない |

| 受け取る側の項目 | 意味・操作 |
| --- | --- |
| QRで受け取る | カメラでGPX Compassの共有QRを読む |
| 共有リンクを貼り付け | 受け取ったリンクを貼り、受信を確定する |
| 受け取る／再試行 | GPXを検証して保存する。期限切れは送信者に新しいQRの発行を依頼する |
| ルートを開く | 保存した原本の詳細を開く。走行開始は別に確定する |
| 削除 | 端末に保存した原本を削除する。送信者の共有停止とは別 |

カメラが使えない場合は標準カメラでリンクを開くか、リンクを貼り付けます。他アプリ独自のQRがすべて読めるわけではありません。転送対象は10MiB・100,000点までです。リンク期限後も受信済みの端末コピーは利用できます。

受信によって案内・記録・位置共有が自動開始されることはありません。案内中でも現在の案内は保持します。原本削除と共有停止も別操作です。

<a id="group-ride"></a>

## 8. グループライドで仲間と走る

信号で離れた仲間と合流したいときは、グループを作り、同じグループに参加します。**GPXの受け渡しだけなら、位置の共有が必要か先に確認してください。** [予定ルートのファイル保存](#route-menu)でもコースを渡せます。

仲間と最新位置・表示名を共有する機能です。通信と位置情報の許可が必要です。参加前に画面の共有説明を読み、同意する場合に「位置を共有して作成／参加」を押してください。

### 8.1 トップページ

| 項目 | 意味・操作 |
| --- | --- |
| あなたの表示名 | 仲間に見せる名前。参加前に入力する。次回用にも端末へ保存する |
| 適用／変更 | 参加中の表示名変更を送信する。iOSは「変更」。入力しただけでは参加中の名前変更を確定しない |
| グループを作成 | 自分が主催者として新しいグループを作るページへ進む |
| グループに参加 | 招待コードから参加するページへ進む |
| 参加中のグループ・人数・終了期限 | 現在の所属と、終了する日時。通常の人数上限は主催者を含め100人 |
| 位置共有：共有中／一時停止 | 自分の位置送信を再開／停止する。所属は維持する |
| メンバー一覧 | 仲間の名前・位置状態を確認する |
| グループのルート／共有ルート | 主催者が配布するGPXを確認する |
| メンバーを招待 | 主催者用の招待・Webリンク操作を開く |
| 更新間隔 | この端末の送受信間隔を5〜60秒で指定する。初期値15秒。背景での受信は60秒 |
| グループから退出 | 一般メンバーが所属を外れ、位置共有を止める |
| グループ全体を終了 | 主催者が全員の共有を終了する。確認が必要 |
| 終了したセッションを閉じる | 終了・期限切れ・削除済みの所属表示を端末から閉じる |

共有を一時停止すると、送信を止めます。圏外では他の端末への停止状態の通知が遅れる場合があります。アプリ再起動後は共有を一時停止して復元するため、続ける場合は状態を確認して「共有中／再開」を選んでください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/group.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/group.png" width="1080" height="2424" alt="Android　自分の表示名を入れる前の画面。まだ位置の共有は始まっていません。"></a>
    <figcaption>Android　自分の表示名を入れる前の画面。まだ位置の共有は始まっていません。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-group.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-group.png" width="1206" height="2622" alt="iPhone　表示名を入力すると作成・参加へ進めます。現在の更新間隔は15秒です。"></a>
    <figcaption>iPhone　表示名を入力すると作成・参加へ進めます。現在の更新間隔は15秒です。</figcaption>
  </figure>
</div>

更新間隔を短くすると仲間の位置をこまめに確認できます。電池の消費や通信量も考えて選んでください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/named.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/named.png" width="1080" height="2424" alt="Android　表示名を入れると、グループの作成か参加を選べます。"></a>
    <figcaption>Android　表示名を入れると、グループの作成か参加を選べます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/interval.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/interval.png" width="1080" height="2424" alt="Android　更新する間隔を選びます。初期値は15秒です。"></a>
    <figcaption>Android　更新する間隔を選びます。初期値は15秒です。</figcaption>
  </figure>
</div>

### 8.2 作成ページ

| 項目 | 意味・操作 |
| --- | --- |
| グループ名 | 集まりを識別する名前を入力する |
| 有効期間と−／＋ | 1〜7日から選ぶ。「終了日時で指定」がある場合は、予定に合わせて終了する日と時刻も指定できる |
| グループのルート | 「GPXファイルから追加」「ライブラリから追加」「URLから読み込む」で最大10件を準備する。コースなしでグループを作成し、後から追加することもできる |
| 選択したファイルを取り消す／候補を破棄 | 登録予定のGPX選択だけを取り消す |
| 位置を共有して作成 | 説明に同意し、グループ作成と位置共有を開始する |

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/create.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/create.png" width="1080" height="2424" alt="Android　主催者がグループ名と有効期間を指定する画面です。"></a>
    <figcaption>Android　主催者がグループ名と有効期間を指定する画面です。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/create2.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/create2.png" width="1080" height="2424" alt="Android　最後に期限と位置の共有条件を確かめます。作成ボタンを押すと位置の共有が始まります。"></a>
    <figcaption>Android　最後に期限と位置の共有条件を確かめます。作成ボタンを押すと位置の共有が始まります。</figcaption>
  </figure>
</div>

**ルートを追加するには**　端末のファイルなら「GPXファイルから追加」、保存済みのコースなら「ライブラリから追加」を選びます。チェックを付けて「選択したルートを追加」を押します。ライブラリで変えた表示名や反転方向は共有されず、GPX原本が渡ります。「URLから読み込む」ではHTTPSのURLを入力して「GPXを読み込む」を押します。予定の件数とコース名を確認してください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/pick-course.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/pick-course.png" width="1080" height="2424" alt="Android　一緒に走る予定のルートをライブラリから選びます。"></a>
    <figcaption>Android　一緒に走る予定のルートをライブラリから選びます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/url.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/url.png" width="1080" height="2424" alt="Android　公開URLからコースを追加する画面。リンクを貼り付けて内容を確認します。"></a>
    <figcaption>Android　公開URLからコースを追加する画面。リンクを貼り付けて内容を確認します。</figcaption>
  </figure>
</div>

作成後に一部のコースが登録されなかったときは、未登録のコースを確認して登録を再試行します。同じグループを作り直す必要はありません。

### 8.3 参加ページ

アプリ内で招待QRを読み取るか、8桁の招待コードを入力して「招待を確認」を押します。招待リンクから開くこともできます。グループ名・期限・配布ルートを確認し、自分の位置を共有してよい場合だけ「位置を共有して参加」を選びます。

別グループへ参加する場合は、現在のグループを先に退出／終了します。ルートだけの共有QRは参加用QRとは違います。

通信結果が不明で「作成・参加の結果を確認」「参加処理を完了」などが出たら、同じ内容で再試行してください。iOSに「保留中の処理を破棄」が表示される場合は、説明を読んでから使います。通信結果が不明なまま破棄すると、サーバー側に参加者が残る場合があります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/join.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/join.png" width="1080" height="2424" alt="Android　招待コードの入力と、QRの読み取りができます。"></a>
    <figcaption>Android　招待コードの入力と、QRの読み取りができます。</figcaption>
  </figure>
</div>

### 8.4 メンバー一覧

| 項目 | 意味・操作 |
| --- | --- |
| 丸い短縮名・正式名 | 地図のマーカーとの対応を確認する |
| 測位時刻・何秒前・精度 | 位置がどのくらい新しく正確かを確認する |
| 一時停止／位置情報なし | 所属しているが、現在の位置を表示できない状態 |
| 推測位置／模擬走行 | GPS実測以外の位置情報。最後のGPS時刻も確認する |
| 全員を地図に表示 | 表示可能な仲間を画面に収める。自車追従を解除する |
| 削除（主催者のみ） | 他の参加者をグループから削除し、招待を再発行する。確認して確定する |
| 最終同期など | 一覧を更新した時刻。各人の測位時刻とは別 |

参加者削除では、発行済みアクセス権の失効に最大15分かかる場合があります。仲間が地図から消えても、すぐに退出したとは限らないため、一覧の状態を確認してください。

### 8.5 招待・主催者のWeb操作

| 項目 | 意味・操作 |
| --- | --- |
| 招待QR・8桁コード | 新しい参加者に読んでもらう／入力してもらう |
| コードをコピー | 招待コードをコピーする |
| 招待を共有 | 招待リンク・コード・期限をOSの共有シートへ渡す |
| 招待を再発行 | 古いQRとコードを無効にして作り直す。参加済みの人は維持する |
| Web管理画面を開く／管理ページを開く | ブラウザでグループ管理を開く |
| 管理リンクをPCへ送る／管理リンクを共有 | 管理用リンクを共有する。管理を任せる相手へ渡す |
| 見学リンクを共有 | 仲間の位置とルートをブラウザで見るためのリンクを渡す。見学者の位置は送信しない |
| 以前の管理リンクを無効化／管理リンクを失効 | 以前発行した管理リンクを使えなくする。見学リンクや動作中のダミーは維持する |

管理と見学では権限が違います。見学したい相手には見学リンクを渡してください。操作できるWeb機能はサービスの提供状態によって変わります。

見学リンクを知っている人は、メンバーの表示名、共有中で十分新しい位置、選択したコースや登録したルートの形を確認できます。渡す相手を限り、自宅の位置などが推測できるGPXを安易に配らないようにしましょう。

<a id="courses"></a>

### 8.6 コースの配布と入れ替え

主催者は1グループに最大10コースを登録できます。別の候補を増やす場合は新規追加、同じコースを修正した場合は対象を選んで差し替えます。参加者は自分が走るコースを確認して選択してください。

| 項目 | 意味・操作 |
| --- | --- |
| ライブラリ・ファイルから選ぶ | 配布するコースを保存済みのルートやGPXファイルから選ぶ |
| URLから読み込む／URLから読込 | 公開HTTPSのGPX直接URLやRide with GPSリンクから候補を取り込む |
| 距離・容量・登録候補名 | 配布対象を確認する |
| ルートを登録／差し替え | 主催者が候補をグループへ配布する。iOSは「登録・差替え」 |
| 登録候補の取り消し | 未登録の選択だけを取り消す |
| 第何版・容量・受信状態 | 登録ルートの版と、端末への受信状況を確認する |
| ルートを開く | 受信済みGPXを詳細で見る。走行開始は別に確定する |
| 再取得／再試行 | 受信失敗時などに再取得する |
| ルートの登録を解除／共有ルートを解除 | 主催者がグループから配布登録を外す。受信済みコピーと案内中のルートは残る |
| この端末から削除 | 保存した原本を端末から削除する。グループの登録解除とは別 |

原本の時刻やコメントも配布されます。参加時・版更新時にGPXを自動受信する場合があり、モバイル回線も使います。原本は退出後も端末で利用できます。

差し替えを受信しても、現在走っているルートの案内は自動変更しません。「ルートを開く」で確認し、切り替える場合は走行開始を確定してください。GPXの受信にはオフライン地図を含まないため、地図準備は別に行います。

<a id="ride-log"></a>

## 9. 走行ログを保存する・見返す

記録を残すには、出発前に「記録開始」、案内中は「走行記録も開始」を選びます。目的の区間が終わったら「終了」を押し、保存画面で走行名を確認します。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/free.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/free.png" width="1080" height="2424" alt="Android　記録だけの走行。予定ルートの青線や距離バーは出ません。"></a>
    <figcaption>Android　記録だけの走行。予定ルートの青線や距離バーは出ません。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/free-menu.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/free-menu.png" width="1080" height="2424" alt="Android　「走行記録中」であることを確認します。右の四角で記録を終えます。"></a>
    <figcaption>Android　「走行記録中」であることを確認します。右の四角で記録を終えます。</figcaption>
  </figure>
</div>

### 9.1 一覧

保存した走行を新しい順に表示します。各行の走行名・日時・距離・実走獲得標高を見て選びます。

- `↑0 m`：標高を計算できた平坦な走行です。
- `↑計算中`：保存した軌跡の標高を解析しています。
- `↑--`：標高不足などで計算できません。GPX予定ルートの上昇量で埋めることはありません。

日時は端末のタイムゾーンで表示します。標高を持たない古いログでは、獲得標高を表示できないことがあります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/logs.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/logs.png" width="1080" height="2424" alt="Android　保存した走行を選んで地図や走行結果を確認できます。"></a>
    <figcaption>Android　保存した走行を選んで地図や走行結果を確認できます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-logs.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-logs.png" width="1206" height="2622" alt="iPhone　保存した走行の一覧と、ターンガイド履歴の入口です。"></a>
    <figcaption>iPhone　保存した走行の一覧と、ターンガイド履歴の入口です。</figcaption>
  </figure>
</div>

**iPhoneの「ターンガイド履歴」**　走行ログとは別に案内の履歴を開きます。履歴がある場合は走行と候補を選び、地図上の地点や案内内容を確認します。「地点を地図で確認」は外部の地図を開きます。「この地点を評価」で感じたことに近い項目を選べます。不要な履歴は一覧で左にスワイプして削除できます。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/log-top.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/log-top.png" width="1080" height="2424" alt="Android　短いフリー走行の例。詳細の上に地図のプレビューが出ます。"></a>
    <figcaption>Android　短いフリー走行の例。詳細の上に地図のプレビューが出ます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/log-details2.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/log-details2.png" width="1080" height="2424" alt="Android　案内と記録を併用した例。最下部でコースごとの内訳を見られます。"></a>
    <figcaption>Android　案内と記録を併用した例。最下部でコースごとの内訳を見られます。</figcaption>
  </figure>
</div>

### 9.2 詳細の全項目

| 項目 | 意味・操作 |
| --- | --- |
| 走行名と編集 | 走行名を変更する。空欄不可、80文字以内。案内に使った元ルート名の内訳は変更しない |
| 小さい地図プレビュー | 保存した軌跡全体。タップすると全画面で見る |
| 共有／GPX共有 | 保存した実走GPXをOSの共有シートへ渡す。外部アプリや保存先を選ぶ |
| 削除 | **押すとすぐに削除されます。** 必要な記録は先に「共有」からファイルに保存してください |
| 距離 | 記録中に積算した実走距離 |
| 獲得標高 | 記録したGPS高度から計算した実走累積上昇量 |
| 平均速度 | 記録距離と実走時間から求めた平均速度 |
| 総時間 | 開始から終了までの経過時間。休憩を含む |
| 実走時間 | 一時停止時間を除いた記録時間 |
| 記録点数 | 保存したGPSトラック点の数 |
| 種類／ルート名一覧 | フリー走行か、どのルートを案内しながら記録したか |
| GPS／CSC／OBD2の距離内訳 | 各情報源で積算した距離の内訳。GPS点の軌跡と外部センサーによる距離は測定方法が異なる |
| ソース切替回数 | 距離積算に使う情報源が切り替わった回数 |
| 区間内訳 | 記録中に案内した各ルート区間の距離・時間など |
| 区間のGPX共有 | その案内区間に実際に記録した軌跡だけを切り出して共有する |

「共有」で渡すファイルは実際に記録した軌跡です。一時停止した間やGPSが届かなかった区間を予定ルートで埋めることはありません。走る予定のGPXを渡す場合は「ルート」から「GPXファイルを保存」を使います。

走行記録中は、保存済みログの地図・共有・編集・削除を制限します。ログ操作が押せない場合は、現在の記録を終了してから使ってください。GPX案内のみで記録していない場合の閲覧とは条件が異なります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/edit-log.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/edit-log.png" width="1080" height="2424" alt="Android　日付や地名の代わりに、任意の走行名を入力できます。"></a>
    <figcaption>Android　日付や地名の代わりに、任意の走行名を入力できます。</figcaption>
  </figure>
</div>

### 9.3 全画面地図の閉じ方

過去ログは通常地図への一時的な重ね表示として開きます。現在のルート・距離・セッションを置き換えません。拡大／縮小・向き・追従のボタンを使えます。

右上の閉じるボタンではログ詳細へ戻ります。メニューボタンでログ地図を閉じると通常地図へ戻り、通常地図のズーム・追従状態を復元します。Androidの戻る操作でも詳細へ戻れます。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/track.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/track.png" width="1080" height="2424" alt="Android　全画面での閲覧中は上部に走行名が出ます。右の×で詳細に戻ります。"></a>
    <figcaption>Android　全画面での閲覧中は上部に走行名が出ます。右の×で詳細に戻ります。</figcaption>
  </figure>
</div>

### 9.4 記録終了時の保存画面

終了時は走行名を確認・編集し、距離・獲得標高・時間・距離ソース内訳などの結果を確認して「保存」を押します。標高計算中は保存を待つ場合があります。保存せず捨てる場合は、画面の「長押しで破棄」などの操作を使います。

案内だけを終了したサマリーと、走行記録全体の保存画面は別です。「走行記録は継続中」と出ている場合、まだ記録全体は終了していません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/save.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/save.png" width="1080" height="2424" alt="Android　走行名、距離、獲得標高を確かめて「保存」を押します。"></a>
    <figcaption>Android　走行名、距離、獲得標高を確かめて「保存」を押します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/free-save.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/free-save.png" width="1080" height="2424" alt="Android　ルート案内を使わずに記録を終了した例。走行名は保存前に変更できます。"></a>
    <figcaption>Android　ルート案内を使わずに記録を終了した例。走行名は保存前に変更できます。</figcaption>
  </figure>
</div>

<a id="display-menu"></a>

## 10. 表示・省電力・タッチロック

「☰」→「表示」で、地図に重ねる情報や画面の動きを選びます。設定後は地図へ戻り、いつもの端末の向きと明るさで文字が読めるか確認してください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/display.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/display.png" width="1080" height="2424" alt="Android　上半分で速度、距離リング、ターンガイド、標高、登坂の表示を選びます。"></a>
    <figcaption>Android　上半分で速度、距離リング、ターンガイド、標高、登坂の表示を選びます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/display2.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/display2.png" width="1080" height="2424" alt="Android　下へ進むと省電力、操作バー、通知、画面の向き、不透明度があります。"></a>
    <figcaption>Android　下へ進むと省電力、操作バー、通知、画面の向き、不透明度があります。</figcaption>
  </figure>
</div>

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-display.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-display.png" width="1206" height="2622" alt="iPhone　距離リング、ターンガイド、標高進捗を設定します。"></a>
    <figcaption>iPhone　距離リング、ターンガイド、標高進捗を設定します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-display2.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-display2.png" width="1206" height="2622" alt="iPhone　画面の向きと情報欄の不透明度は下部にあります。"></a>
    <figcaption>iPhone　画面の向きと情報欄の不透明度は下部にあります。</figcaption>
  </figure>
</div>

### 10.1 全設定項目

| 項目 | 選択肢・操作 | 意味 |
| --- | --- | --- |
| 速度表示（Androidのみ） | OFF／ON | 地図に重ねる速度計の表示を切り替える |
| 距離リング表示 | OFF／太さ | 自車中心の100m・500m・1kmの紫色破線を表示する。太さのボタンで選び、適用するとONになる |
| ターンガイド表示 | OFF／2km以内／常時 | OFFはパネルを表示しない。2km以内は次ターン／ゴールが2km以内にあるときだけ表示。常時は距離に関係なく次の1件を表示。iOSの見出しは「ターンガイド」 |
| 標高進捗表示 | OFF／ON | GPXの予定獲得標高進捗を表示する。iOSの見出しは「標高進捗」 |
| 登坂フォーカス表示（Androidのみ） | OFF／ON | 検出した登りの断面と登頂までの距離・上昇量を表示する |
| 省電力モード | 端末に連動／常にオン／常にオフ | アプリ独自の減光と電力消費の抑制を切り替える |
| 操作バー自動非表示 | OFF／ON | 案内中に10km/h以上が5秒続くと、操作バーを隠して地図を広くする |
| 走行中は通知を抑える（Androidのみ） | OFF／ON | GPX案内中の通知音・ポップアップを抑える |
| Androidの通知設定（条件付き） | OS設定を開く | 通知抑制の許可や例外を調整する。許可／専用ルールの再設定が必要な場合も表示する |
| 画面の向き | 端末設定／縦／横 | OSの設定に従うか、アプリの画面方向を固定する |
| HUD不透明度 | スライダー（0〜100%） | 初期値は70%。5%刻みで背景の透け方を変える。数値を大きくすると地図が透けにくくなる |

数字の背景に道路が重なって見にくい場合はHUD不透明度を上げます。地図を優先したい場合は下げます。

### 10.2 距離リングの太さ

太さのボタンを押し、1〜10ptの整数をスクロールして選びます。「適用」で保存してリングをONにし、「キャンセル」では表示状態と保存値を変えません。OFFにしても前回の太さは保持します。未設定の太さは6ptです。

Androidは数値ピッカー、iOSはホイールを使います。同じ太さでも、端末によって見え方が異なります。自車位置を取得できない場合はリングを表示しません。リングの距離は円の中心からの直線距離で、道路を走る距離とは異なります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ring.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ring.png" width="1080" height="2424" alt="Android　中央の数値がリングの太さです。使いたい太さで「適用」を押します。"></a>
    <figcaption>Android　中央の数値がリングの太さです。使いたい太さで「適用」を押します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/rings-map.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/rings-map.png" width="1080" height="2424" alt="Android　自車を中心に、紫の破線で距離を表示した例です。"></a>
    <figcaption>Android　自車を中心に、紫の破線で距離を表示した例です。</figcaption>
  </figure>
</div>

### 10.3 省電力モード

- **端末に連動**（初期設定）　AndroidのバッテリーセーバーやiPhoneの低電力モードに合わせます。
- **常にオン**　端末側のモードに関係なく、アプリの省電力機能を使います。
- **常にオフ**　端末側が省電力でもアプリ独自の減光を行いません。端末自体の画面消灯や明るさの設定は引き続き有効です。

操作から約15秒経つと、画面を黒く覆って減光します。案内・記録自体は続きます。**最初のタッチは画面を戻すために使い、背後のボタンを押す操作にはしません。** 必要なボタンは復帰後に押してください。

ターンの100m相当の事前案内・直前案内で画面が復帰する場合があります。300m相当の早期案内や、すべての音声で復帰する設定ではありません。

Androidでは本体音量キーや対応する外部コントローラー操作でも復帰できます。本体音量キーでは、音声ONなら現在状況も読み上げます。iOSは画面タッチを使い、本体音量キーへの復帰操作の割当はありません。OSの実際の消灯・端末ロックとは違う動作です。

### 10.4 操作バー自動非表示

ONでは、GPX案内中に10km/h以上が5秒続くと操作バーを隠します。速度低下・停止だけでは再表示しません。画面を一度触ると、その接触を復帰専用として使い、操作バーを表示します。

表示した後は操作のたびに15秒の猶予を更新し、条件を満たすと再び隠します。メニューや確認画面の表示中は隠しません。明示的なタッチロックとは別の機能です。

### 10.5 走行中の通知抑制（Androidのみ）

初回ONでは、Androidの通知ポリシーへのアクセスを許可し、GPX Compass専用のおやすみモードを使えるようにします。画面の案内に沿ってOS設定を開いてください。

GPX案内が動作中の間に有効となり、一時停止・案内終了で戻します。記録のみの走行は対象外です。着信などの例外は「Androidの通知設定」で調整します。ナビ音声とアラームは初期設定で許可します。

権限取消や専用ルールの削除で使えなくなった場合は、再設定の表示が出ます。iOSにはこの項目がないため、必要に応じてOS側の集中モードなどを設定してください。

### 10.6 画面の向き

端末設定はOSの自動回転／回転ロックに従います。縦／横はアプリからその向きを要求し、選択を保存します。iPadの分割表示やAndroidの大画面・マルチウィンドウでは、OSの制約で固定要求が適用されない場合があります。その場合は実際のウィンドウ寸法に合わせて表示します。

### 10.7 タッチロック

雨や手袋で画面に触れてしまうときに使います。ロックするとアプリ上のタップやドラッグが効かなくなります。案内や記録は続きます。

1. メニューを閉じて地図へ戻ります。
2. **時計と方位磁針のある先頭行**を約2秒長押しします。地図上の丸い速度計は対象外です。
3. 鍵の印を確認します。解除するには**同じ先頭行を5秒以内に10回**タップします。間に合わなかった場合は、少し待ってやり直します。

操作バーだけが自動で隠れたときは、画面を1回触れば戻ります。ロック中は1回では解除されません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/lock.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/lock.png" width="1080" height="2424" alt="Android　ロック中は時計の行に小さな鍵が出ます。解除もこの行で行います。"></a>
    <figcaption>Android　ロック中は時計の行に小さな鍵が出ます。解除もこの行で行います。</figcaption>
  </figure>
</div>

iOSのVoiceOverでは、HUDの「タッチ操作をロック」、ロック中の「タッチ操作を解除」というアクセシビリティアクションも使えます。

<a id="voice-menu"></a>

## 11. 音声案内を調整する

「☰」→「音声案内」を開きます。まず全体の音声をONにし、その下で読み上げたい内容を選びます。出発前に、端末やインカムの音量も確認してください。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/voice.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/voice.png" width="1080" height="2424" alt="Android　全体の音声スイッチの下で、案内の種類と音量を調整します。"></a>
    <figcaption>Android　全体の音声スイッチの下で、案内の種類と音量を調整します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-voice.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-voice.png" width="1206" height="2622" alt="iPhone　定時アナウンスを30分ごと、チャイムを1回にした例です。"></a>
    <figcaption>iPhone　定時アナウンスを30分ごと、チャイムを1回にした例です。</figcaption>
  </figure>
</div>

| 項目 | 選択肢 | 意味・操作 |
| --- | --- | --- |
| 音声案内 | OFF／ON | 音声全体のスイッチ。OFFでは下の個別項目の操作も無効になる |
| ルート逸脱・復帰音声 | OFF／ON | GPXを外れたこと、外れた状態の継続、戻ったことを知らせる |
| ターンガイド音声 | OFF／ON | 次のターンへの接近・曲がる方向を読み上げる |
| 定時アナウンス | OFF／10分／30分／60分 | 現在時刻や進捗を定期的に読み上げる。次のターンは含まない |
| チャイム | なし／1回／2回 | 読み上げ前のチャイム回数。直前案内や割り込みでは省く場合がある |
| 案内音量ブースト（Androidのみ） | OFF／＋2／＋4／最大付近 | 案内中だけメディア音量を一時的に上げる。案内終了後は元に戻す |

表示の「ターンガイドOFF」と、音声の「ターンガイド音声OFF」は別の設定です。画面だけ・音声だけを使うこともできます。

GPXのターン音声は、おおむね300m・100m・直前の3段階で知らせます。開始タイミングは速度・発話時間などで調整するため、表示距離がちょうど300m／100mの瞬間に鳴るとは限りません。途中開始や近接したターンでは早期案内を省く場合があります。

ゴール到達、Androidの登坂開始・登頂、手動の現在状況アナウンスには独立したON／OFF項目がありません。全体の音声案内設定に従います。寄り道モードでは逸脱の繰り返し音声を抑えます。

**iPhoneでは**案内音量ブーストはありません。iPhoneのシステム音量を音量ボタンなどで調整してください。Androidでも、ブースト中に自分で音量を変更した場合は、その操作を優先します。

Androidでは本体の音量上下キーで現在状況を読み上げられます。読み上げ直後などにもう一度押すと通常の音量調整に使えます。音声OFFでは通常の音量調整を優先します。iOSの本体音量キーは音量調整に使い、状況読み上げ操作へ割り当てません。

手動の「現在状況アナウンス」は、ルート上を案内中で対象があるときに次のターンも伝えます。定時の読み上げとは内容が異なります。

<a id="devices"></a>

## 12. 外部デバイスを接続する

外部デバイスなしでもGPSで利用できます。CSCやOBD2は、速度・距離の計測やGPSが弱い場所でのルート進捗推定を補助します。OSのBluetooth／付近のデバイスなどの許可を求められた場合は、使う機器に応じて許可してください。

### 12.1 速度センサーを登録して使う

BluetoothをONにし、周辺機器の利用許可を求められたら許可します。**停車中に接続と速度の取得を確認してください。** 「登録」は機器を覚える操作、「採用」は今回の走行で使う速度センサーを選ぶ操作です。

| 項目 | 意味・操作 |
| --- | --- |
| 登録済み | 保存している機器一覧 |
| 自動選択中／自動選択に戻す | 有効な速度データを送っている登録機器を自動で選ぶ |
| 採用／採用中 | この機器を明示的に選ぶ／選択されていることを示す。iOSではチェックのボタンを使う |
| 表示名 | 自分が識別しやすい名前へ変更する |
| ID | 機器の識別値。AndroidとiOSではBluetoothの識別方式が異なるため、別OSのIDをそのまま流用しない |
| 接続・受信・待機などの状態 | 接続しただけでなく速度データが届いているかを確認する |
| ごみ箱／削除 | 機器の登録を解除する |

採用後はその1台を使います。切断時には再接続を試み、同じ走行で別の登録機器へ勝手に乗り換えることはありません。別の車両／機器へ切り替える場合は採用操作か自動選択へ戻す操作を使います。センサーの接続状態とHUDに採用される速度の状態は同じ意味ではありません。有効な外部速度がないときはGPSなどを使います。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/devices.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/devices.png" width="1080" height="2424" alt="Android　速度センサー、車両用スキャナ、コントローラーから選びます。"></a>
    <figcaption>Android　速度センサー、車両用スキャナ、コントローラーから選びます。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-devices.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-devices.png" width="1206" height="2622" alt="iPhone　CSCとELM327の登録状態を確認できます。"></a>
    <figcaption>iPhone　CSCとELM327の登録状態を確認できます。</figcaption>
  </figure>
</div>

### 12.2 CSC スピードセンサー

自転車用のBLE車輪回転センサーです。ケイデンスだけを送る機器では、車輪速度を得られません。

| 項目 | 意味・操作 |
| --- | --- |
| 新規登録／スキャン開始 | センサーを起こし、周囲の対応機器を探す。iOSは「新規登録スキャン」 |
| 候補・名前・ID・RSSI | 見つかった機器。RSSIは電波強度の参考値 |
| タップで登録 | 自分の機器を選んで登録する |
| スキャン停止／停止 | 探索を終了する |
| タイヤ周長 mm | 車輪1回転で進む距離をmmで指定する。外径・半径ではない |
| GPSによる周長自動補正／GPS自動校正 | 初期ON。高精度GPSと安定した走行から徐々に周長を補正する。OFFでは手動値を固定する |
| 校正状態・サンプル数・距離・推定周長 | 校正が進んでいるかを確認する。待機中は条件のよいGPS／走行を待つ |
| iOSの−／＋ | 周長の微調整 |
| iOSの一時停止／再生ボタン | そのセンサーの有効／無効を切り替える |

車輪を回してセンサーを起こし、候補の名前とIDを確かめてから登録します。候補が多いときは、自分のセンサーを端末に近づけて再度スキャンしてください。

周長が大きすぎると速度・距離を大きく算出します。実際のタイヤ周長を設定してください。校正は低速・停止中や精度の悪いGPSから無理に更新する機能ではありません。校正が始まらないだけで接続失敗とは限りません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/csc.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/csc.png" width="1080" height="2424" alt="Android　「スキャン開始」でセンサーを探します。登録後は下の一覧で管理します。"></a>
    <figcaption>Android　「スキャン開始」でセンサーを探します。登録後は下の一覧で管理します。</figcaption>
  </figure>
</div>

### 12.3 ELM327 OBD2 スキャナ

車両の車速データを取得するアダプターです。アダプターだけでなく、車両側が車速PID（010D）に対応している必要があります。

| 項目 | 意味・操作 |
| --- | --- |
| 候補をスキャン | 周辺の機器を探す |
| 確認／候補を確認 | 候補へ接続し、ELM327や車速取得への対応を調べる |
| 確認中／判定結果 | 調査中、対応候補、対応しない機器などの結果 |
| 登録 | 確認した機器を保存する |
| 停止 | スキャン／確認処理を止める |
| 通信：BLE／Classic（Androidのみ） | 機器の通信方式。AndroidはClassic Bluetoothにも対応する |
| 速度補正 | 取得した速度へ掛ける係数。`1.000`は補正なし、`1.020`は約2%増加 |
| iOSの−／＋ | 速度補正係数の微調整 |
| iOSの一時停止／再生ボタン | そのスキャナの有効／無効を切り替える |
| 採用／自動選択 | 使用するスキャナを指定するか、共通の自動選択へ戻す |
| 診断状態 | ELM327情報、電圧、車両プロトコル、PID対応、車速、コマンド／応答などを確認する |

**iOSはBLEのみ対応**です。Classic Bluetooth SPPのELM327は使えません。BLEと記載された機器でも、車速を取得できるかは候補の確認結果を見てください。接続を確認する際は車両の電源状態も確認します。

診断の電圧は車両側の情報で、スマートフォンのバッテリー残量ではありません。診断データを扱う画面は、一般的な車両整備診断の全機能を提供するものではありません。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/obd.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/obd.png" width="1080" height="2424" alt="Android　「候補をスキャン」でスキャナを探します。接続方式も確認します。"></a>
    <figcaption>Android　「候補をスキャン」でスキャナを探します。接続方式も確認します。</figcaption>
  </figure>
</div>

### 12.4 コントローラー（Androidのみ）

Bluetoothリモコンなどのキー入力をアプリの操作へ割り当てます。iOSにはHID・ゲーム・メディアコントローラーの操作画面と割当機能はありません。

1. Androidの設定で対応する入力機器を接続します。
2. 「外部デバイス → コントローラー」を開き、その機器のボタンを押します。
3. 「最後のキー入力」のデバイス名などを確認し、「この入力デバイスを登録」を押します。
4. 登録した機器のボタンを押し、対応させたい操作を選んで「最後のキー」を割り当てます。
5. 必要なボタンごとに繰り返します。

| 項目 | 意味・操作 |
| --- | --- |
| 最後のキー入力 | 最後に受け取ったキーコード、押下／解放、repeat、スキャンコード、デバイス名など。割当対象を確認する |
| この入力デバイスを登録 | 最後に押したキーの機器を登録する |
| 表示名 | 登録機器の呼び名を変更する |
| 採用／採用中 | 今回使用する登録コントローラーを選ぶ |
| 有効／無効 | 機器からの操作を有効化／無効化する |
| 最後のキーを割り当て／操作ボタン | 直前に押した、そのコントローラーのキーを選んだ操作へ対応させる |
| 割り当て一覧と削除 | キーと操作の対応を確認し、不要な割当を消す |
| 機器のごみ箱 | コントローラー登録を削除する |

割り当てられる操作は次のとおりです。

| 操作 | 動作 |
| --- | --- |
| 地図拡大／地図縮小 | ＋／−と同じズーム操作 |
| 地図向き切替 | ノースアップ／ヘディングアップ切替 |
| 現在状況アナウンス | 音声ONのとき、現在時刻・進捗・次ターンなどを読み上げる |
| 診断を記録（画面＋JSON） | 画面と診断情報を保存する。人に渡す前に地図や位置情報、仲間の表示名などを確認する |
| 音声案内 ON/OFF | 全体の音声設定を切り替える |
| この案内は不要 | 直近に読み上げたターンに対して評価を保存する。次の交差点の案内がすぐに変わるわけではない |

「この案内は不要」の対象は、直近にターン音声が発声された候補です。次候補の最初の音声が発声されると対象を更新します。対応する音声がない場合、意図した候補へ評価できないことがあります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/controller.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/controller.png" width="1080" height="2424" alt="Android　ボタンを押すと「最後のキー入力」で受信したキーを確認できます。"></a>
    <figcaption>Android　ボタンを押すと「最後のキー入力」で受信したキーを確認できます。</figcaption>
  </figure>
</div>

<a id="about"></a>

## 13. このアプリについて

困ったときはまず「☰」→「このアプリについて」でバージョンを確認してください。このマニュアルはAndroid・iPhoneの1.0.2を対象にしています。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/about.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/about.png" width="1080" height="2424" alt="Android　問い合わせの際はバージョンとビルドを確認します。"></a>
    <figcaption>Android　問い合わせの際はバージョンとビルドを確認します。</figcaption>
  </figure>
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/ios-about.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/ios-about.png" width="1206" height="2622" alt="iPhone　「使い方」から第1章へ、「操作マニュアル」から全体へ進めます。"></a>
    <figcaption>iPhone　「使い方」から第1章へ、「操作マニュアル」から全体へ進めます。</figcaption>
  </figure>
</div>

| 項目 | 意味・操作 |
| --- | --- |
| アプリ | アプリ名 |
| バージョン | 使用中のバージョン。問い合わせ時に確認する |
| ビルド | ビルド識別情報。AndroidはGit由来の情報、iOS通常版は内部ビルド番号を表示する |
| 使い方 | ブラウザでこのマニュアルの[第1章](#quick-start)を開く |
| マニュアル／操作マニュアル | ブラウザで[目次](#contents)から全章を参照する |
| 出典・プライバシー | 出典とプライバシーの子ページを開く |

「出典・プライバシー」の項目は次のとおりです。

| 項目 | 意味・操作 |
| --- | --- |
| 地図配信元 | OpenFreeMapのサイトを開く |
| 地図データ | OpenStreetMap、国土地理院などの出典。Androidでは行から地理院タイル案内を開く |
| グループライド（iOS） | 任意で共有する最新位置・表示名のクラウド処理についての説明 |
| 地理院タイル利用案内（iOSの独立ボタン） | 地図の出典・利用案内をブラウザで開く |
| プライバシーポリシー | 公開ポリシーをブラウザで開く |

地図の出典は各画面にもあります。地図の画像には、[OpenFreeMap](https://openfreemap.org/)、[OpenMapTiles](https://openmaptiles.org/)、[© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) の地図と、国土地理院の[地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)を使用しています。外部ページを開いた後は、OSのアプリ切替などでGPX Compassへ戻れます。戻る見出しでは「出典・プライバシー → このアプリについて → メインメニュー」の順に戻ります。

<div class="screens">
  <figure>
    <a href="https://xtz690.github.io/gpx-compass/manual/images/credits.png"><img src="https://xtz690.github.io/gpx-compass/manual/images/credits.png" width="1080" height="2424" alt="Android　地図の提供元とプライバシーポリシーへのリンクです。"></a>
    <figcaption>Android　地図の提供元とプライバシーポリシーへのリンクです。</figcaption>
  </figure>
</div>

<a id="development-build"></a>

<a id="platform-differences"></a>

## 14. AndroidとiPhoneの違い

同じ機能でもファイルや権限の選択画面はOSで異なります。AndroidのボタンがiPhoneに見当たらないときは、この表を確認してください。

| 操作 | Android | iPhone |
| --- | --- | --- |
| 走行地図 | OpenStreetMap・地理院標準 | 同左 |
| GPXの読込 | ファイル選択・対応アプリからの共有 | 「ファイル」・共有シートで受け取った後にアプリを開く |
| 速度計の表示切替 | 表示メニューから変更 | 切替項目なし |
| HUD不透明度 | 5%刻み | 同左 |
| 灰色実走軌跡 | 点線 | 細い実線 |
| ターンパネルOFF時の地図ターン矢印 | 非表示 | 矢印が残る場合がある |
| 登坂フォーカス画面・設定 | 対応 | 未対応 |
| 音量ブースト | 対応 | なし。システム音量を自分で調整 |
| 本体音量キーによる状況音声／減光復帰 | 対応 | 割当なし |
| 外部コントローラー | キー割当対応 | HID・ゲーム・メディア操作なし |
| OBD2通信 | BLE・Classic Bluetooth | BLEのみ |
| CSC・周長自動校正 | 対応 | 対応 |
| 走行中の通知抑制 | 専用おやすみモード連携 | アプリ内設定なし |
| 単独QRルート共有 | 接続が設定された版で利用 | 1.0.2では利用不可 |
| グループ位置共有・GPX配布 | 対応するサービスへ接続して利用 | 同左。単独QR共有とは別 |
| タッチロック | HUD長押し／連続タップ | 同左。VoiceOverアクションもあり |
| バックグラウンド動作・許可画面 | Androidの位置・通知・Bluetoothなどの許可と走行通知 | iOSの位置・Bluetoothなどの許可と位置情報のバックグラウンド利用 |

ファイル選択、カメラ許可、共有シート、背景実行は各OSの仕組みを使います。Androidと同じ見た目の許可画面がiOSにも出るわけではありません。省電力や通信の制御もOSの制約が異なります。

<a id="troubleshooting"></a>

## 15. 困ったときの対処法

<a id="navigation-menu"></a>

### 15.1 出発前に

**「ナビ」が見つかりません。**　1.0.2には、任意の住所を入力して道路経路を検索するメニューはありません。走りたい道をGPXとして用意し、[ルート](#route-menu)から開きます。GPX案内に利用者のAPIキーは不要です。

**GPXを選んでも開始できません。**　ファイルを端末にダウンロードして開き直します。プレビューで青い線が見えたら、通信と道路網データの準備状態を確認します。地図を表示できても、案内の準備が済んでいるとは限りません。[オフライン準備](#offline)

**読み込んだGPXが一覧に増えません。**　同じ原本は1件にまとめられます。iPhoneで他のアプリから送ったときは、GPX Compass本体を開いてください。

**グループに参加できません。**　招待コードの桁数とグループの期限、現在別のグループに参加していないかを確認します。ルート単独の共有QRと参加用QRは別です。

### 15.2 走行中に

| 症状 | 対処 |
| --- | --- |
| 現在地や速度が更新されない | 位置情報の許可と精度、空が見える場所かを確認します。外部センサー使用時は「接続」だけでなくデータの受信も確認します。 |
| 地図が現在地へ戻ってしまう | 追従中の一時移動です。追従OFFでは案内と併用中の記録が一時停止することに注意してください。 |
| 地図の一部が表示されない | 保存範囲へ戻し、縮尺を変えます。通信できる場所で地図の保存状態を確認します。 |
| 交差点に矢印がない | 表示設定とルート上の位置を確認します。すべての交差点に案内は出ません。青い線と現地の標識も確認してください。 |
| 緑の点線が道路から外れる | 戻る方向を示す直線です。[復帰の手順](#detour)に従ってください。 |
| 声が聞こえない | 一時停止、逸脱、音声全体と個別のON、端末のメディア音量、出力先を順に確認します。 |
| 画面が暗い・操作できない | 省電力なら一度タップします。鍵の印が出ていれば[タッチロック](#display-menu)を解除します。 |
| 標高や坂が出ない | GPXの標高と表示設定を確認します。登坂フォーカスはAndroidの対象となる坂で表示されます。 |

### 15.3 走り終えたら

**ログが見つかりません。**　「ルート走行開始」だけでは保存されません。次回は「記録開始」または「走行記録も開始」を押し、終了時に「保存」を選んでください。

**記録を終えたのに仲間から位置が見えます。**　走行記録と位置共有は別々に動きます。「グループライド」で共有を一時停止するか、退出してください。

**端末の容量を空けたい。**　不要な保存地図、ルートの原本、走行ログはそれぞれ個別の操作で削除します。大切なGPXとログは先にファイルに保存してください。

[クイックスタートへ戻る](#quick-start)　／　[プライバシーポリシー](https://xtz690.github.io/privacy-policy/)
