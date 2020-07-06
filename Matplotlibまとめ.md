| 引数|	説明|
|:---:|:---|
|xdata (必須)|	X 軸方向の数値|
|ydata (必須)|	Y 軸方向の数値|
|linewidth|	線の太さ|
|linestyle|	線のスタイル。‘solid’ (実線), ‘dashed’ (破線), ‘dashdot’ (破線&点線), ‘dotted’ (点線) から指定。(デフォルト値:”solid”)|
|color|	線の色|
|marker|	マーカーの種類。参考: matplotlib.markers (デフォルト値:”None”)|
|markersize|	マーカーの大きさ|
|markeredgewidth|	マーカーの枠線の太さ|
|markeredgecolor|	マーカーの枠線の色|
|markerfacecolor|	マーカーの塗りつぶしの色|
|markerfacecoloralt|	マーカーの塗りつぶしの色 2。fillstyle で left, right, bottom, top を指定した際、塗りつぶされない領域が ‘markerfacecoloralt’ で指定された 
                        色となります。 (デフォルト値: ‘none’)|
|fillstyle|	マーカーの塗りつぶしのスタイル。‘full’ (全体), ‘left’ (左半分), ‘right’ (右半分), ‘bottom’ (下半分), ‘top’ (上半分), ‘none’ (塗りつぶしなし) か 
               ら選択。|
|antialiased|	アンチエイリアス (線を滑らかに描画する処理) を適用するかどうか。False または True から選択。|
	
x, y	グラフに出力するデータ
s	サイズ (デフォルト値: 20)
c	色、または、連続した色の値
marker	マーカーの形 (デフォルト値: ‘o’= 円)
cmap	カラーマップ。c が float 型の場合のみ利用可能です。
norm	c を float 型の配列を指定した場合のみ有効。正規化を行う場合の Normalize インスタンスを指定。
vmin, vmax	正規化時の最大、最小値。 指定しない場合、データの最大・最小値となります。norm にインスタンスを指定した場合、vmin, vmax の指定は無視されます。
alpha	透明度。0(透明)～1(不透明)の間の数値を指定。
linewidths	線の太さ。
edgecolors	線の色。
	
left (必須)	各棒の X 軸上の数値
height (必須)	各棒の高さ
width	棒の太さ (デフォルト値: 0.8)
bottom	各棒の下側の余白。(主に積み上げ棒グラフを出力するために使います)
color	棒の色。
edgecolor	棒の枠線の色
linewidth	棒の枠線の太さ。
tick_label	X 軸のラベル
xerr	X 軸方向のエラーバー (誤差範囲) を出力する場合、数値または配列を指定。
yerr	Y 軸方向のエラーバー (誤差範囲) を出力する場合、数値または配列を指定。
ecolor	エラーバーの色を値または配列で指定。
capsize	エラーバーの傘のサイズを指定。
align	棒の位置。’edge’ (垂直方向の場合:左端, 水平方向の場合:下端) または ‘center’ (中央)を指定。 (デフォルト値: ‘edge’ )
log	True に設定すると、対数目盛で出力します。 (デフォルト値: False)
	
x (必須)	ヒストグラムを作成するための生データの配列。
bins	ビン (表示する棒) の数。階級数。(デフォルト値: 10)
range	ビンの最小値と最大値を指定。(デフォルト値: (x.min(), x.max()))
normed	True に設定すると正規化 (合計値が 1 になるように変換) を実施。 (デフォルト値: False)
cumulative	True に設定すると、累積ヒストグラムを出力。 (デフォルト値: False)
bottom	各棒の下側の余白を数値または配列で指定。
histtype	‘bar’ (通常のヒストグラム), ‘barstacked’ (積み上げヒストグラム), ‘step’ (線), ‘stepfilled ‘ (塗りつぶしありの線) から選択。 (デフォルト値: ‘bar’)
align	各棒の中心を X 軸目盛上のどの横位置で出力するか。 ‘left’, ‘mid’, ‘right’ から選択。(デフォルト値: ‘mid’)
orientation	棒の方向。’horizontal’ (水平方向), ‘vertical’ (垂直方向) から選択。(デフォルト値: ‘vertical’)
rwidth	各棒の幅を数値または、配列で指定。
log	True に設定すると、縦軸を対数目盛で表示します。
color	ヒストグラムの色。配列で指定し、データセット単位で色を指定することができます。
label	凡例を載せる際に使用します。
stacked	True に設定すると積み上げヒストグラムで出力します。False に設定すると、横に並べて出力します。
	
	
x (必須)	各要素の大きさを配列で指定。
explode	各要素を中心から離して目立つように表示。
labels	各要素のラベル。
colors	各要素の色を指定。
autopct	構成割合をパーセンテージで表示。 (デフォルト値: None)
pctdistance	上記のパーセンテージを出力する位置。円の中心 (0.0) から円周 (1.0) を目安に指定。autopct を指定した場合のみ有効。 (デフォルト値: 0.6)
shadow	True に設定すると影を表示。 (デフォルト値: False)
labeldistance	ラベルを表示する位置。円の中心 (0.0) から円周 (1.0) を目安に指定。 (デフォルト値: 1.1)
startangle	各要素の出力を開始する角度。 (デフォルト値: None)
radius	円の半径。 (デフォルト値: 1)
counterclock	True に設定すると時計回りで出力。False に設定すると反時計回りで出力。 (デフォルト値: True)
wedgeprops	ウェッジ (くさび形の部分) に関する指定。枠線の太さなどを設定可能。 (デフォルト値: None)
textprops	テキストに関するプロパティ。 (デフォルト値: None)
引数	説明
xdata (必須)	X 軸方向の数値
ydata (必須)	Y 軸方向の数値
linewidth	線の太さ
linestyle	線のスタイル。‘solid’ (実線), ‘dashed’ (破線), ‘dashdot’ (破線&点線), ‘dotted’ (点線) から指定。(デフォルト値:”solid”)
color	線の色
marker	マーカーの種類。参考: matplotlib.markers (デフォルト値:”None”)
markersize	マーカーの大きさ
markeredgewidth	マーカーの枠線の太さ
markeredgecolor	マーカーの枠線の色
markerfacecolor	マーカーの塗りつぶしの色
markerfacecoloralt	マーカーの塗りつぶしの色 2。fillstyle で left, right, bottom, top を指定した際、塗りつぶされない領域が ‘markerfacecoloralt’ で指定された色となります。 (デフォルト値: ‘none’)
fillstyle	マーカーの塗りつぶしのスタイル。‘full’ (全体), ‘left’ (左半分), ‘right’ (右半分), ‘bottom’ (下半分), ‘top’ (上半分), ‘none’ (塗りつぶしなし) から選択。
antialiased	アンチエイリアス (線を滑らかに描画する処理) を適用するかどうか。False または True から選択。
	
x, y	グラフに出力するデータ
s	サイズ (デフォルト値: 20)
c	色、または、連続した色の値
marker	マーカーの形 (デフォルト値: ‘o’= 円)
cmap	カラーマップ。c が float 型の場合のみ利用可能です。
norm	c を float 型の配列を指定した場合のみ有効。正規化を行う場合の Normalize インスタンスを指定。
vmin, vmax	正規化時の最大、最小値。 指定しない場合、データの最大・最小値となります。norm にインスタンスを指定した場合、vmin, vmax の指定は無視されます。
alpha	透明度。0(透明)～1(不透明)の間の数値を指定。
linewidths	線の太さ。
edgecolors	線の色。
	
left (必須)	各棒の X 軸上の数値
height (必須)	各棒の高さ
width	棒の太さ (デフォルト値: 0.8)
bottom	各棒の下側の余白。(主に積み上げ棒グラフを出力するために使います)
color	棒の色。
edgecolor	棒の枠線の色
linewidth	棒の枠線の太さ。
tick_label	X 軸のラベル
xerr	X 軸方向のエラーバー (誤差範囲) を出力する場合、数値または配列を指定。
yerr	Y 軸方向のエラーバー (誤差範囲) を出力する場合、数値または配列を指定。
ecolor	エラーバーの色を値または配列で指定。
capsize	エラーバーの傘のサイズを指定。
align	棒の位置。’edge’ (垂直方向の場合:左端, 水平方向の場合:下端) または ‘center’ (中央)を指定。 (デフォルト値: ‘edge’ )
log	True に設定すると、対数目盛で出力します。 (デフォルト値: False)
	
x (必須)	ヒストグラムを作成するための生データの配列。
bins	ビン (表示する棒) の数。階級数。(デフォルト値: 10)
range	ビンの最小値と最大値を指定。(デフォルト値: (x.min(), x.max()))
normed	True に設定すると正規化 (合計値が 1 になるように変換) を実施。 (デフォルト値: False)
cumulative	True に設定すると、累積ヒストグラムを出力。 (デフォルト値: False)
bottom	各棒の下側の余白を数値または配列で指定。
histtype	‘bar’ (通常のヒストグラム), ‘barstacked’ (積み上げヒストグラム), ‘step’ (線), ‘stepfilled ‘ (塗りつぶしありの線) から選択。 (デフォルト値: ‘bar’)
align	各棒の中心を X 軸目盛上のどの横位置で出力するか。 ‘left’, ‘mid’, ‘right’ から選択。(デフォルト値: ‘mid’)
orientation	棒の方向。’horizontal’ (水平方向), ‘vertical’ (垂直方向) から選択。(デフォルト値: ‘vertical’)
rwidth	各棒の幅を数値または、配列で指定。
log	True に設定すると、縦軸を対数目盛で表示します。
color	ヒストグラムの色。配列で指定し、データセット単位で色を指定することができます。
label	凡例を載せる際に使用します。
stacked	True に設定すると積み上げヒストグラムで出力します。False に設定すると、横に並べて出力します。
	
	
x (必須)	各要素の大きさを配列で指定。
explode	各要素を中心から離して目立つように表示。
labels	各要素のラベル。
colors	各要素の色を指定。
autopct	構成割合をパーセンテージで表示。 (デフォルト値: None)
pctdistance	上記のパーセンテージを出力する位置。円の中心 (0.0) から円周 (1.0) を目安に指定。autopct を指定した場合のみ有効。 (デフォルト値: 0.6)
shadow	True に設定すると影を表示。 (デフォルト値: False)
labeldistance	ラベルを表示する位置。円の中心 (0.0) から円周 (1.0) を目安に指定。 (デフォルト値: 1.1)
startangle	各要素の出力を開始する角度。 (デフォルト値: None)
radius	円の半径。 (デフォルト値: 1)
counterclock	True に設定すると時計回りで出力。False に設定すると反時計回りで出力。 (デフォルト値: True)
wedgeprops	ウェッジ (くさび形の部分) に関する指定。枠線の太さなどを設定可能。 (デフォルト値: None)
textprops	テキストに関するプロパティ。 (デフォルト値: None)
引数	説明
xdata (必須)	X 軸方向の数値
ydata (必須)	Y 軸方向の数値
linewidth	線の太さ
linestyle	線のスタイル。‘solid’ (実線), ‘dashed’ (破線), ‘dashdot’ (破線&点線), ‘dotted’ (点線) から指定。(デフォルト値:”solid”)
color	線の色
marker	マーカーの種類。参考: matplotlib.markers (デフォルト値:”None”)
markersize	マーカーの大きさ
markeredgewidth	マーカーの枠線の太さ
markeredgecolor	マーカーの枠線の色
markerfacecolor	マーカーの塗りつぶしの色
markerfacecoloralt	マーカーの塗りつぶしの色 2。fillstyle で left, right, bottom, top を指定した際、塗りつぶされない領域が ‘markerfacecoloralt’ で指定された色となります。 (デフォルト値: ‘none’)
fillstyle	マーカーの塗りつぶしのスタイル。‘full’ (全体), ‘left’ (左半分), ‘right’ (右半分), ‘bottom’ (下半分), ‘top’ (上半分), ‘none’ (塗りつぶしなし) から選択。
antialiased	アンチエイリアス (線を滑らかに描画する処理) を適用するかどうか。False または True から選択。
	
x, y	グラフに出力するデータ
s	サイズ (デフォルト値: 20)
c	色、または、連続した色の値
marker	マーカーの形 (デフォルト値: ‘o’= 円)
cmap	カラーマップ。c が float 型の場合のみ利用可能です。
norm	c を float 型の配列を指定した場合のみ有効。正規化を行う場合の Normalize インスタンスを指定。
vmin, vmax	正規化時の最大、最小値。 指定しない場合、データの最大・最小値となります。norm にインスタンスを指定した場合、vmin, vmax の指定は無視されます。
alpha	透明度。0(透明)～1(不透明)の間の数値を指定。
linewidths	線の太さ。
edgecolors	線の色。
	
left (必須)	各棒の X 軸上の数値
height (必須)	各棒の高さ
width	棒の太さ (デフォルト値: 0.8)
bottom	各棒の下側の余白。(主に積み上げ棒グラフを出力するために使います)
color	棒の色。
edgecolor	棒の枠線の色
linewidth	棒の枠線の太さ。
tick_label	X 軸のラベル
xerr	X 軸方向のエラーバー (誤差範囲) を出力する場合、数値または配列を指定。
yerr	Y 軸方向のエラーバー (誤差範囲) を出力する場合、数値または配列を指定。
ecolor	エラーバーの色を値または配列で指定。
capsize	エラーバーの傘のサイズを指定。
align	棒の位置。’edge’ (垂直方向の場合:左端, 水平方向の場合:下端) または ‘center’ (中央)を指定。 (デフォルト値: ‘edge’ )
log	True に設定すると、対数目盛で出力します。 (デフォルト値: False)
	
x (必須)	ヒストグラムを作成するための生データの配列。
bins	ビン (表示する棒) の数。階級数。(デフォルト値: 10)
range	ビンの最小値と最大値を指定。(デフォルト値: (x.min(), x.max()))
normed	True に設定すると正規化 (合計値が 1 になるように変換) を実施。 (デフォルト値: False)
cumulative	True に設定すると、累積ヒストグラムを出力。 (デフォルト値: False)
bottom	各棒の下側の余白を数値または配列で指定。
histtype	‘bar’ (通常のヒストグラム), ‘barstacked’ (積み上げヒストグラム), ‘step’ (線), ‘stepfilled ‘ (塗りつぶしありの線) から選択。 (デフォルト値: ‘bar’)
align	各棒の中心を X 軸目盛上のどの横位置で出力するか。 ‘left’, ‘mid’, ‘right’ から選択。(デフォルト値: ‘mid’)
orientation	棒の方向。’horizontal’ (水平方向), ‘vertical’ (垂直方向) から選択。(デフォルト値: ‘vertical’)
rwidth	各棒の幅を数値または、配列で指定。
log	True に設定すると、縦軸を対数目盛で表示します。
color	ヒストグラムの色。配列で指定し、データセット単位で色を指定することができます。
label	凡例を載せる際に使用します。
stacked	True に設定すると積み上げヒストグラムで出力します。False に設定すると、横に並べて出力します。
	
	
x (必須)	各要素の大きさを配列で指定。
explode	各要素を中心から離して目立つように表示。
labels	各要素のラベル。
colors	各要素の色を指定。
autopct	構成割合をパーセンテージで表示。 (デフォルト値: None)
pctdistance	上記のパーセンテージを出力する位置。円の中心 (0.0) から円周 (1.0) を目安に指定。autopct を指定した場合のみ有効。 (デフォルト値: 0.6)
shadow	True に設定すると影を表示。 (デフォルト値: False)
labeldistance	ラベルを表示する位置。円の中心 (0.0) から円周 (1.0) を目安に指定。 (デフォルト値: 1.1)
startangle	各要素の出力を開始する角度。 (デフォルト値: None)
radius	円の半径。 (デフォルト値: 1)
counterclock	True に設定すると時計回りで出力。False に設定すると反時計回りで出力。 (デフォルト値: True)
wedgeprops	ウェッジ (くさび形の部分) に関する指定。枠線の太さなどを設定可能。 (デフォルト値: None)
textprops	テキストに関するプロパティ。 (デフォルト値: None)
