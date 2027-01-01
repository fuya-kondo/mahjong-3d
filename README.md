# 3D 全自動麻雀卓シミュレーター

[麻雀卓で一局を観戦する](https://fuya-kondo.github.io/mahjong-3d/)

配牌から和了・流局、点棒の精算、卓内で136枚の牌が再び山になるまでを観戦できます。
音は初期状態で消音です。画面下のスピーカーで音を出せます。視点や再生速度も画面下で変えられます。

牌音だけが聞こえるときは、[発声の確認用リンク](https://fuya-kondo.github.io/mahjong-3d/?scenario=chankan&stage=sort&camera=cinema&speed=1&voiceLog=1)を開き、スピーカーを押してください。ポン・リーチ・カン・ロンの順に発声します。このリンクでは **表示 → 検証 → 性能** で現在の音量と直近の発声方法を確認できます。リーチの後で一時停止し、別アプリから戻って再生を続けると、復帰前と復帰後の発声を分けて表示します。再生中に音声だけが止まった場合は一度だけ再開を試み、「音声中断」の回数を表示します。音が戻らない場合は一時停止してから再生してください。声が出ない場合は、歯車の **サウンド** で発声をオンにし、「内蔵音声」を選んで適用します。

画面下で変えた視点・速度・卓内の透視は、その場の観戦に使います。次回も同じ設定で見たいときは、歯車の「カメラ」「表示・操作」「グラフィック → 卓と牌」で初期設定を選び、「適用」を押してください。共有リンクを開くと、リンクに指定された項目が優先されます。

歯車の **グラフィック → 卓と牌** で、卓と牌の配色（標準／深緑・青）と背景（標準／グレー）を別々に選べます。**変更前と比較** で同じ局面を見比べ、**適用** でこのブラウザに保存します。画質を替えても選択は保たれ、共有リンクには含まれません。

PCではフォルダ一式を展開し、WebGL 2 対応ブラウザで `index.html` を開くとオフラインでも再生できます。

## 卓内で牌が積み上がる様子を見る

[回転盤からの収集をシネマで見る](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=49&stage=autoCollect&camera=cinema&skeleton=1&speed=1)と、磁石で反転した牌がベルトを進み、二段に重なって押し出される様子を見られます。単局の自動配牌で **シネマ** と **卓内の透視** を選ぶと、最初は王牌を作る側を、終盤は最後の列を作る側を固定カメラで映します。左上の「東側」などが映している方位です。四辺を通して見るには **俯瞰** を選んでください。

## 打牌の理由を比べる

新しいMリーグ対局で雀風を指定していない席は、二向聴で受け入れが同じとき、一向聴に進んだ後の広さも比べます。北家の第6打では、[先読みで五萬切り](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=427&stage=auto&camera=follow&compare=30&aiVersion=2)を選びます。[以前の八萬切り](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=427&stage=auto&camera=follow&compare=30)と比べると、有効牌を引いた後の受け入れは平均8.33枚から13.47枚に増えます。以前の共有リンクでは元の打牌を再現します。

鳴いて聴牌しているときは、待ちの未見枚数を保ったまま役なしを避けられる場合があります。西家の第8打を[一筒切り](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=9467&stage=auto&camera=follow&compare=37&aiVersion=3)と[以前の四筒切り](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=9467&stage=auto&camera=follow&compare=37&aiVersion=2)で比べてみてください。一筒切りなら断幺九がつき、三索3枚と六索4枚で栄和できます。「判断時の手牌と条件」を開くと、待ちごとの役と枚数が分かります。

**表示 → 検証 → 比較** で、金色の「実際の選択」と4タイプの試算を見比べられます。[赤五萬と西のどちらを切るか](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=324&stage=auto&camera=follow&compare=32)では、同評価の2種から抽選で赤五萬を切りました。4タイプは赤五萬を残すために西を選びます。

[ドラの一筒を切る例](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=170&stage=auto&camera=follow&compare=28)では、速度重視だけが先に一筒を選び、他の3タイプは現物を優先して一索から一筒に変えます。**元の対局に戻る** で観戦を続けられます。

## 直前の一手を見る

単局の観戦中に **… → 直前の一手を見る** を押すと、打牌や鳴き、和了の流れを見返せます。[赤五萬で放銃した局の精算](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=324&camera=follow&stage=payment&speed=0.5)を開き、牌の回収が始まる前に試してみてください。

見返し中は一時停止や速度変更ができ、最後で止まったら **もう一度** を押せます。途中でも **元の位置に戻る** または Esc で元の対局に戻れます。元の位置で停止していた場合はそのまま停止します。

項目は通常表示で一手が確定したときに出ます。開局直後、判断比較中、複数和了や特殊流局の比較局、牌の回収以降、半荘・東風戦では表示されません。

## 半荘と東風戦を観戦する

最初は1局で終了します。Mリーグ設定の自動配牌で、画面下の **… → 対局の長さ** から [半荘](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&match=hanchan) または [東風戦](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&match=tonpu) を選べます。東風戦は東場だけを打つ本作の短縮形式です。

- **条件を変えて東一局から開始** を押すと、左上に局・本場・供託が出ます。理牌や精算から開いたMリーグの単局では、先に **… → 最初から対局の長さを選ぶ** を押してください。
- [東二局一本場の例](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&seed=16&match=hanchan&matchVersion=2&speed=4&camera=hand&seat=east&serial=2&compare=1)では、手前の北家は東開始、第一打を選ぶ東家は南開始です。**打ち方** では開始席と現在の風を併記します。設定を適用すると東一局から始まるので、今の局に戻るには先にリンクをコピーしてください。
- **… → 次の局へ進む** で今の局の精算と回収を済ませます。停止中に押すと次局の冒頭で止まります。最終局も親の和了・聴牌で連荘します。
- 終局時は開始時の席ごとに持ち点、残った供託の配分、順位点、合計ポイントを表示します。
- **… → この局からのリンクをコピー** で、見ている局の最初から共有できます。連荘中も同じ本場から始まります。終盤のリンクは前の局を順に計算するため、開くまで少し時間がかかります。
- 判断の比較を開いて **この判断のリンクをコピー** を押すと、その判断で一時停止した状態を共有できます。[東二局三本場で東家の第一打を比べる](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague&match=hanchan&matchVersion=2&seed=16&serial=4&compare=1&camera=follow)
- 指定の局や判断が見つからないときは、左上に理由と再生位置を表示します。
- 以前のシード付きリンクでは、従来の洗牌で東一局から再生します。新しい配牌で始めると途中の局も共有できます。

## 競技ルールを変える

通常対局は[Mリーグ設定の自動配牌](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&rule=mleague)で始まります。25,000点持ち、赤五各1枚。東家は開門とドラ表示を確認してから第一自摸を行います。最高位戦とRMU・Aでは手配りと自動配牌を選択できます。

画面下の **… → 競技ルール** から6団体と従来設定を選べます。「条件を変えて」で始まるボタンに再生位置が出ます。単局では同じ山でルールを比較できます。

[同じ山で和了点の違いを比べる](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&stage=payment&seed=42&rule=mleague)には、リンク先で日本プロ麻雀連盟・公式に切り替えてください。各団体の1局分の設定です。麻将連合・μリーグの開始点は仮の値です。

## 聴牌を保つ判断と即立直を試す

Mリーグ設定で、右上の **打ち方 → 雀風** から席とタイプを選び、**聴牌維持と即立直を重視（＋）** をオンにします。初期状態はオフです。他のルールでは＋を休止し、Mリーグに戻すと指定した席で再び有効になります。設定した席は一向聴や聴牌を保てる打牌を探し、良形への手替わりを待つ場面では即立直を選びます。

西家が九索を自摸した同じ局面で、[五萬を切って黙聴する例](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&stage=sort&rule=mleague&deal=auto&camera=follow&seed=16&strategy=v1.balance.speed.value.defense&compare=67)と[五萬で立直する例](https://fuya-kondo.github.io/mahjong-3d/?scenario=random&stage=sort&rule=mleague&deal=auto&camera=follow&seed=16&strategy=v2.0010.balance.speed.value.defense&compare=67)を見比べられます。

## 打ち手を保存して別の席で使う

右上の **打ち方 → 席 → 打ち手** から、架空の設定例を試せます。アオイは速度重視で左手、レンは守備重視で右手です。南家にアオイの **両方** を読み込み、その上にレンの **所作だけ** を読み込むと、速度重視のまま右手で打ちます。**同じ配牌で再生** を押して見比べてください。

- 「南家の設定」などの欄には、その席で編集中の雀風と所作が表示されます。「読み込み元」を選んだだけでは変わりません。名前を入力して別の席に移ると、元の席に戻るまで入力内容を保持します。「打ち方」を閉じると未保存の名前は消えます。
- ランダム対局では雀風と所作をまとめて、または片方ずつ読み込めます。固定局では所作と音だけを変更できます。
- ランダム対局で席の設定を調整し、名前を入力して **新規保存** を押すと、同じブラウザで別の席にも読み込めます。保存と削除はその場で確定します。「キャンセル」で席への反映を取り消しても、保存した設定は残ります。
- 共有リンクには再生に使った設定が入ります。保存した名前や一覧は含まれません。

## 効果音の出典

[みんなの創作支援サイトＴスタ](https://tnosite.com/board-game_casino_mahjong_sound-effects-2/)の次の素材から、動作ごとに短い音を切り出して音量と帯域を調整しました。素材には[Ｔスタの利用規約](https://tnosite.com/agreement/)が適用されます。

| 場面 | 使用素材 |
| --- | --- |
| 自摸・打牌・理牌 | 牌を置く（その1・3・4）、麻雀牌を揃える・麻雀牌の塊を取る音 |
| 配牌・倒牌・洗牌・回収・積み上げ | 麻雀牌の塊を置く音（その1・2）、麻雀牌を倒す音、麻雀牌をまぜる、上記の接触音 |
| 供託・精算 | 点棒を置く（その1〜3）、点棒を取り出す（その1・2） |
| サイコロ | サイコロ二個を振る（その1・2）から個別の着地音 |

音声は `dist/table.js` に含まれます。再生時の外部通信や依存パッケージの追加はありません。

描画には [Three.js・OrbitControls](./THREE-LICENSE.txt)、役判定と点数計算には [@kobalab/majiang-core](./MAJIANG-LICENSE.txt) を使用しています。
