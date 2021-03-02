# PartDesign Workbench
## Pad および Pocket （※Sketcher Workbench を含む）。
* Pad が「Broken Face」などのエラーを出すとき、**Sketch にて**下記を試してみる：
  * [BUG] sketcher で external geometry ではなく datum planeを計算で作って、そこにsketchを書くこと。external geometry を使ってると、spreadsheetで再計算時にexternal geometryが消える。ゆえに壊れる。pocketの底面にもうひとつpocketを作るのもダメ。回避策はplaneを指定してsketch作成ではなくて、datum planeを計算で作って、そこにsketchを書くこと（[Ref. Twitter](https://twitter.com/ytrombik/status/1318520375634882560?s=20)）
  * 該当の Sketch を選択し「**F5」などで、Recompute (再読込）**をかけ、**閉じた線が「緑色」**になっていることを確認する。2021/03/03
  * スケッチの拘束が、過不足なく「完全拘束」の状態にする。2021/03/03
  * スケッチは１周の閉じた線とする（不要な線は全て削除する）。※必要な線だけを描いて拘束していく思想か。2021/03/03

