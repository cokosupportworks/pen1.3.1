ペン・接触履歴テスト 1.4.0 — URLで使う専用テスト

もんじぼたる４本体は変更していません。入力面やボタンの大きさは1.3.1と同じです。

変更点
・Touch入力の筆記処理をcanvasへ直接登録（capture:false）。documentやマスの祖先にはTouch/Pointerの受信処理を登録しません。
・touchstartではpreventDefaultを呼びません。マスのtouchmoveで抑止します。背景は左右・ヘッダー・フッターの各領域で記録し、移動時のみ抑止します。
・背景の接触は筆記の所有権を取得しません。指・ペン設定でマス内の指筆記も可能です。
・ピンチ禁止はhtml/body/各領域のtouch-action:none、gesturestart/changeの抑止、viewport指定を維持します。開始前・終了後も有効です。実機での禁止動作は検証が必要です。
・Pointer入力と明示Captureは使用しません。方式は固定です。

使い方
1. 公開用ZIPを新しいフォルダ（例 pen-input-diagnostic-1.4.0）に展開し、HTTPSのURLでindex.htmlを開きます。単体HTML版はそのファイルだけでも公開できます。旧ファイルへの部分上書きはしないでください。
2. 画面の1.4.0表示、受信「Touchのみ・マス直接」、操作制限「移動時に抑止・ピンチ禁止」を確認します。
3. 端末の設定は途中で変えず、変更した設定がある場合は結果と一緒に伝えてください。アプリからスクリブルなどの設定は取得できません。
4. 別端末で両手・ペン先・右上の合図を撮影します。記録を開始し、３秒後の緑の合図から書きます。まず30秒程度、両手をついた姿勢で試せます。３分待つ必要はなく、停止で保存可能です。
5. 記録中に、マス内と背景のそれぞれでピンチイン・ピンチアウトを試し、ページが拡大縮小しないことも確認してください。拡大縮小した場合は不合格として報告してください。アプリ切替や通知を開くシステム操作は、必要なら記録保存後に確認してください。
6. 停止後、診断を保存。JSONと手元動画を送ってください。無反応の印は任意です。

JSON
options.writingListenerTarget=canvas / writingListenerCapture=false / documentTouchListeners=false / defaultPrevention=touchmove-only。
buildVerificationで表示版・実行版・固定条件を確認します。
各touchイベントにdefaultPreventedBefore/AfterとlistenerTargetを記録します。
zoomVerificationにはvisualViewportの倍率変化を記録します。scaleChanged=falseは「ピンチを試した」ことを証明しません。対応APIがなければavailable=falseです。
ログには筆跡・接触位置等が含まれます。外部送信・録音・撮影は行いません。

限界
実機での改善とピンチ禁止の維持は未確認です。Safari/iPadOSが通知しなかったペン接触は復元できません。ブラウザのアクセシビリティ機能やOS操作をすべて封じるものではありません。
