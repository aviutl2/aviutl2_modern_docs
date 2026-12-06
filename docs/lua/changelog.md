---
title: Luaスクリプト：更新履歴
description: AviUtl ExEdit2のLuaスクリプトの更新履歴について説明しています。
lang: ja
---

# 更新履歴

## 2.1.21 <Badge text='2026/12/6' />

- `obj.setanchor()`のオプションに`"snap"`、`"target"`の指定を追加
- `--color`にオプションの引数を追加

> [!NOTE]
> 公式の更新履歴では`--colorlist`と記載されていますが、オプションの引数が追加されたのは`--color`です。

## 2.1.20 <Badge text='2026/11/28' />

- `--colorlist`のオプションの`fixed`を指定した場合に最大数で固定するように変更

## 2.1.19a <Badge text='2026/11/22' />

- `obj.effect()`で色リスト項目を数値型で指定した場合の対応を追加

## 2.1.19 <Badge text='2026/11/21' />

- `--colorlist`の定義を追加

## 2.1.18b <Badge text='2026/11/15' />

- `--text`、`--string`のデフォルト文字でタブ文字を`\t`から通常のタブ文字に変更
- `--text`、`--string`のデフォルト文字でダブルクォートで囲む定義方法を追加

## 2.1.18 <Badge text='2026/11/14' />

- `--text`、`--string`のデフォルト文字で両端の空白、タブ文字（`\t`）を許容するようにした

## 2.1.17 <Badge text='2026/11/7' />

- `--hide`の非表示条件の条件項目を追加

## 2.1.16 <Badge text='2026/10/31' />

- シーンチェンジスクリプトで`obj.getvalue()`が例外になることがあるのを修正
- `--hide`の非表示条件の対象項目を追加

## 2.1.14 <Badge text='2026/10/17' />

- トラックバー移動スクリプトの`--param`のリスト選択の項目名に`"="`が含まれている場合に正しく反映されないのを修正
- 幾つかの`--xxxx@yyyy`のような定義の場合に`xxxx`と`@`の間の空白を読み飛ばすようにした
- `obj.getinfo("reference_frame")`、`obj.getinfo("rendering_id")`を追加

## 2.1.13 <Badge text='2026/10/10' />

- `--select`の項目名に`"="`が含まれている場合に正しく反映されないのを修正
- `obj.getinfo("origin_scene_id")`を追加

## 2.1.12 <Badge text='2026/10/4' />

- `obj.getpoint()`に`"multi_object"`の指定を追加

## 2.1.11 <Badge text='2026/9/27' />

- トラックバー移動スクリプトで`--hidemenu`の定義が反映されないのを修正
- `obj.scene_id`を追加

## 2.1.10 <Badge text='2026/9/19' />

- `obj.getoption()`に`"enable_group"`、`"enable_camera"`、`"clipping_object"`、`"clipping_upper_object"`を追加
- `obj.getoption("group_info")`に`index`の引数を追加
- `--hidemenu`の定義を追加

## 2.1.9 <Badge text='2026/9/12' />

- `obj.rand()`、`obj.rand1()`の`seed`値の引数の精度を修正
- `obj.getoption("camera_mode")`に編集用視点の場合の返却を追加
- `obj.setoption("blend")`に`"force"`のオプションを追加
- `obj.getoption("group_info")`を追加

## 2.1.8 <Badge text='2026/9/5' />

- `--hide`の非表示条件の対象項目を追加

## 2.1.7 <Badge text='2026/8/29' />

- `--hide`の非表示条件の対象項目を追加

## 2.1.6 <Badge text='2026/8/22' />

- 汎用データ領域の保存データを初期化する条件を変更
- `--hide`の非表示対象に指定出来る設定項目と特殊条件を追加

## 2.1.5 <Badge text='2026/8/16' />

- `obj.originframe`を追加
- `--hide`の定義を追加

## 2.1.4 <Badge text='2026/8/8' />

- トラックバー移動スクリプトで`--require`の定義が反映されないのを修正

## 2.1.3 <Badge text='2026/8/2' />

- `require()`の引数にUTF-8文字列を利用出来るようにした
- `obj.frame_s`、`obj.frame_e`、`obj.effect_layer`を追加
- `obj.setanchor()`のオプションに`"offset"`、`"offset.xyz"`の指定を追加
- `obj.data()`の戻り値にサイズを追加

## 2.1.2 <Badge text='2026/7/25' />

- `--dialog`の項目名の重複チェックを定義位置によらず調整するように修正
- トラックバー移動スクリプトの`--param`にチェックボックスやリスト選択を作成出来るようにした
- `obj.load("figure")`にアスペクト比の引数を追加

## 2.1.1 <Badge text='2026/7/18' />

- `print()`で循環参照したテーブルを出力した時に落ちるのを修正
- `--dialog`の色指定で初期値が`nil`の場合に正しく反映されないのを修正 ※互換対応
- `--dialog`の項目名が先に定義された項目名と重複している場合に項目名を調整するようにした ※互換対応

## 2.1.0 <Badge text='2026/7/12' />

- `obj.getoption("camera_param")`、`obj.getoption("camera_focus")`でカメラ制御対象外の場合は既定値を返却するように修正
- `obj.setoption("camera_param")`、`obj.setoption("camera_focus")`でカメラ制御対象外の場合にエラーとならないように修正
- `obj.getoption("camera_mode")`の戻り値を数値型となるように修正

## 2.00 beta53a <Badge text='2026/7/5' />

- `obj.getinfo("bpm_list")`の戻り値を変更
- `obj.getinfo()`に`"frame_max"`、`"layer_max"`を追加
- `obj.getoption()`に`"drawtarget"`、`"draw_state"`を追加
- `obj.getpoint()`に`"frame_s"`、`"frame_e"`の指定を追加

## 2.00 beta53 <Badge text='2026/7/4' />

- `obj.getvalue()`で指定エフェクトが無効状態の場合は対象とならないように修正
- `obj.getinfo("bpm_list")`を追加
- `obj.getoption()`に`"blend"`、`"culling"`、`"billboard"`を追加
- `obj.getfont()`を追加

## 2.00 beta52 <Badge text='2026/6/28' />

- `obj.setoption("camera_focus")`、`obj.getoption("camera_focus")`を追加

## 2.00 beta50 <Badge text='2026/6/14' />

- `--checksection`の定義にセクション毎設定の初期値の引数を追加
- `global`テーブルの変数をバイナリセーフな文字列として保持するようにした
- `obj.getvalue(layer,effect,item,...)`を追加

## 2.00 beta49 <Badge text='2026/6/7' />

- `obj.getvalue()`のセクション毎チェックボックスの戻り値を変更
- スクリプト共用の`global`テーブルを追加

## 2.00 beta48 <Badge text='2026/5/30' />

- `obj.load("layer")`の対象が個別オブジェクトの場合の処理の修正と説明を追加
- `obj.setanchor()`のオプションに`"screen"`の指定を追加

## 2.00 beta45 <Badge text='2026/5/10' />

- 設定項目の項目名の一部のみを表示させる指定を修正
- `obj.multiobject()`のコールバック関数の返却値で個別オブジェクトの基準時間を変更出来るようにした

## 2.00 beta43 <Badge text='2026/4/26' />

- `--font`のデフォルト値のフォントが無い場合に例外になるのを修正
- `obj.load("text.layout")`で文字揃え種別を指定した時に中心座標を返却するようにした

## 2.00 beta42 <Badge text='2026/4/18' />

- `obj.load("movie")`の読み込み失敗時の返却を以前の値に修正 ※互換対応

## 2.00 beta41a <Badge text='2026/4/12' />

- `obj.load()`の読み込み失敗時にオブジェクトの画像をクリアするように修正

## 2.00 beta41 <Badge text='2026/4/12' />

- `obj.load()`で読み込み失敗を返却するようにした
- `obj.load()`に`"movie.frame"`、`"movie.info"`、`"text.layout"`の指定を追加

## 2.00 beta40a <Badge text='2026/4/5' />

- `--separator`の定義を追加した時にスクリプトが動作しなくなるのを修正

## 2.00 beta40 <Badge text='2026/4/5' />

- `obj.load("text")`に文字揃え種別の引数を追加
- `obj.getvalue()`に`"pos"`、`"angle"`、`"center"`、`"scale"`の指定を追加
- `--separator`の定義を追加

## 2.00 beta39 <Badge text='2026/3/29' />

- `error()`で引数messageが無い場合に落ちるのを修正
- `obj.setoption("blend")`で合成モードの指定が無い時は通常を設定するように修正

## 2.00 beta38 <Badge text='2026/3/22' />

- `obj.multiobject()`の終了時に元の`obj.index`、`obj.num`値に戻すように修正
- `obj.getpoint("default")`に移動モードの指定を追加
- `--track`の定義にゼロ値名称,操作倍率の引数を追加
- 設定項目の項目名の一部のみを表示させる指定を追加

## 2.00 beta37 <Badge text='2026/3/14' />

- `print()`関数でログを出力するように修正 ※`debug_print()`も同様の機能に修正します
- `obj.setoption("blend","alpha_sub")`の計算を修正
- `--trackgroup`の定義を追加
- `obj.setanchor()`に複数のトラックバー項目から値を参照する指定を追加
- `obj.pixelshader()`、`obj.computeshader()`に他のスクリプトのシェーダー定義を利用する指定を追加
- `obj.getpoint("default")`を追加

## 2.00 beta36 <Badge text='2026/3/8' />

- オブジェクトが空の状態の時に`obj.load("tempbuffer",x,y,w,h)`で仮想バッファの領域指定が反映されないのを修正
- `obj.multiobject()`を追加 ※`obj.index`、`obj.num`は`obj.multiobject()`の処理内で変更する形に修正します
- `obj.setanchor()`のオプションに`"small"`、`"mesh"`、`"rgba"`、デフォルト座標の指定を追加
- `obj.setoption("blend")`に`"rgba_add"`の指定を追加
- `obj.setoption("focus_mode")`に`"no_resize"`の指定を追加
- `--checksection`の定義を追加

## 2.00 beta35 <Badge text='2026/2/28' />

- `obj.index`、`obj.num`を変更出来るようにした
- `--require`の定義を追加

## 2.00 beta34 <Badge text='2026/2/23' />

- `obj.load("textlayout")`でオブジェクトのパラメータがクリアされていたのを修正

## 2.00 beta32 <Badge text='2026/2/8' />

- `obj.id`の値を描画対象のオブジェクトIDとなるように修正
- `obj.getvalue()`にエフェクト・設定項目名の指定方法を追加
- `obj.setfont()`に太文字、斜体、文字間隔、行間隔の引数を追加
- `obj.load()`に`"textlayout"`の指定を追加

## 2.00 beta30 <Badge text='2026/1/25' />

- `obj.getvalue()`に`"track.xxx"`の指定方法を追加
- `--string`の定義を追加

## 2.00 beta29 <Badge text='2026/1/17' />

- オブジェクトがシーンチェンジ対象の時の`obj.frame`、`obj.time`の値を修正

## 2.00 beta28a <Badge text='2026/1/12' />

- `--folder`の定義を追加

## 2.00 beta28 <Badge text='2026/1/11' />

- `obj.getoption("gui")`の返却が正しくないのを修正
- `obj.clearbuffer()`にサイズ変更の引数を追加

## 2.00 beta26 <Badge text='2025/12/27' />

- フィルタオブジェクトから`obj.effect()`を利用した時にフィルタ効果として処理されないのを修正
- オブジェクトの出力が基本出力の時に仮想バッファへの`obj.draw()`が処理されないのを修正
- トラックバー移動スクリプトの`--param`を複数指定出来るようにした

## 2.00 beta24 <Badge text='2025/12/14' />

- フィルタオブジェクト対応向けの`--filter`の定義、`obj.getinfo("filter")`を追加

## 2.00 beta23a <Badge text='2025/12/7' />

- `obj.getinfo("bpm")`を追加

## 2.00 beta23 <Badge text='2025/12/6' />

- `obj.getvalue()`に`"frame_s"`、`"frame_e"`の指定を追加

## 2.00 beta22a <Badge text='2025/12/2' />

- `--group`にグループの終端の設定方法を追加

## 2.00 beta22 <Badge text='2025/11/30' />

- `--group`の定義を追加
- `obj.getpoint("timecontrol")`の引数を追加

## 2.00 beta21 <Badge text='2025/11/22' />

- `obj.setoption("sampler")`のサンプラーの種類を追加

## 2.00 beta20 <Badge text='2025/11/16' />

- `obj.sx`、`obj.sy`、`obj.sz`の項目を追加
- `obj.getvalue()`に基準拡大率(`"sx"`、`"sy"`、`"sz"`)の指定を追加

## 2.00 beta19 <Badge text='2025/11/8' />

- グループ制御に追加したスクリプトの`obj.draw()`が正しく描画されないのを修正
- `obj.getvalue("scenechange")`の精度を修正
- `obj.computeshader()`にサンプラーの指定を追加
- `obj.pixelshader()`、`obj.computeshader()`の`resource`に`"random"`を追加
- `obj.data()`、`--data`の定義を追加

## 2.00 beta18a <Badge text='2025/11/2' />

- `--dialog`の`/chk`をnumber型で返却するように修正
- `obj.effect_id`を追加

## 2.00 beta18 <Badge text='2025/11/1' />

- `obj.rand1()`の乱数範囲を調整
- `obj.pixelshader()`にサンプラーの指定を追加
- ピクセルシェーダー定義の説明を追加
- チェックボックス項目定義に`boolean`型にする指定を追加
- `obj.getoption("track_mode")`の説明を追加

## 2.00 beta17 <Badge text='2025/10/26' />

- `obj.rand()`の最大最小値の引数の精度を修正
- `obj.rand1()`を追加

## 2.00 beta16 <Badge text='2025/10/19' />

- オブジェクトが無い状態で引数無しの`obj.getpixel()`の返却が正しくないのを修正
- `obj.getvalue()`にオブジェクトの存在確認の指定方法を追加

## 2.00 beta15 <Badge text='2025/10/12' />

- `obj.module()`を追加
- `obj.getaudio()`に音声チャンネルの指定方法を追加

## 2.00 beta14 <Badge text='2025/10/5' />

- テキスト設定項目に入力したバックスラッシュ文字が正しく変数に反映されないのを修正
- `obj.id`を追加

## 2.00 beta13 <Badge text='2025/9/27' />

- テキスト設定項目に入力したダブルクォート文字が正しく変数に反映されないのを修正
- `obj.getpixeldata()`、`obj.putpixeldata()`を追加
- `obj.getinfo("version")`を追加

## 2.00 beta12 <Badge text='2025/9/21' />

- `obj.getvalue("layer.x")`で指定したレイヤーにオブジェクトが無い場合は値を返却しないように修正
- シーンチェンジスクリプトで`obj.setanchor()`を利用出来るように修正
- 設定項目の定義にテキスト設定項目(`--text`)を追加
- `obj.getvalue()`に基準中心座標(`"cx"`、`"cy"`、`"cz"`)の指定を追加

## 2.00 beta11 <Badge text='2025/9/13' />

- スクリプト制御、スクリプトファイルの種別で含めるライブラリを変更
- `obj.copybuffer()`でオブジェクトを更新した時に一部の`obj`変数の変更が破棄されるのを修正
- `obj.layer`の値を描画対象のオブジェクトのレイヤー番号となるように修正
- `obj.drawpoly()`の配列指定(座標+色+法線)が正しく描画出来ないのを修正
- `obj.drawpoly()`に頂点リストのテーブルで指定する方法を追加
- `obj.getinfo("clock")`、`obj.getinfo("script_time")`を追加

## 2.00 beta10 <Badge text='2025/9/7' />

- `obj.setanchor()`で直接テーブル変数を指定した場合に落ちるのを修正
- スクリプト制御に不要なluaのライブラリ関数を含めないように修正

## 2.00 beta9 <Badge text='2025/8/30' />

- トラックバー移動スクリプトでの`obj.rand`のデフォルトの種の計算を修正
- テキストの個別オブジェクトの表示タイミングが`obj`変数に反映されないのを修正

## 2.00 beta8 <Badge text='2025/8/24' />

- 出力ログの内容によって落ちる場合があるのを修正
- `obj.getpixel()`のキャッシュ処理の修正と処理説明を追加
- `obj.putpixel()`、`obj.copypixel()`を追加
- `obj.pixeloption()`のオプションを一部追加
- `obj.setoption()`の合成モードの処理を一部修正

## 2.00 beta6 <Badge text='2025/8/10' />

- `obj.copybuffer()`で画像ファイルのコピーが正しく反映されない場合があるのを修正
- `obj.copybuffer()`でオブジェクトを更新した時に`obj`変数が更新されていないのを修正
- オブジェクトの画像が無い状態で`obj.drawpoly()`を呼び出すと落ちる場合があるのを修正

## 2.00 beta5 <Badge text='2025/8/3' />

- `obj.effect()`のパラメータ値を数値型で指定した場合の対策を追加

## 2.00 beta4 <Badge text='2025/7/27' />

- 仮想バッファ、キャッシュバッファが正しく生成されない場合があるのを修正

## 2.00 beta2 <Badge text='2025/7/12' />

- `copybuffer()`のコピー先種別を追加
