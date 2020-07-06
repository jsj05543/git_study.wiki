| No| |グラフ名|メソッド引数|説明|
|:---:|:---:|:---|:---|:---|
|/2. 01 |/2.折れ線グラフ|/2.matplotlib.pyplot.plot|xdata (必須)	|X 軸方向の数値|
                                           |ydata (必須)	|Y 軸方向の数値|




		　　　　　　　　　　　　　|linewidth	|線の太さ|
		　　　　　　　　　　　　　|linestyle	|線のスタイル。‘solid’ (実線), ‘dashed’ (破線), ‘dashdot’ (破線&点線), ‘dotted’ (点線) から指定。
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　(デフォルト値:”solid”)|
		|color|	線の色
		|marker|	マーカーの種類。参考: matplotlib.markers (デフォルト値:”None”)|
		|markersize|	マーカーの大きさ|
		|markeredgewidth|	マーカーの枠線の太さ|
		|markeredgecolor|	マーカーの枠線の色|
		|markerfacecolor|	マーカーの塗りつぶしの色|
		|markerfacecoloralt|	マーカーの塗りつぶしの色 2。fillstyle で left, right, bottom, top を指定した際、塗りつぶされない領域が 　　　　　　　　　　　　　　　　　　　　　　　　‘markerfacecoloralt’ で指定された色となります。 (デフォルト値: ‘none’)|
		|fillstyle|	マーカーの塗りつぶしのスタイル。‘full’ (全体), ‘left’ (左半分), ‘right’ (右半分), ‘bottom’ (下半分), ‘top’ (上半分), ‘none’ (塗りつぶしなし) から選択。|
		|antialiased|	アンチエイリアス (線を滑らかに描画する処理) を適用するかどうか。False または True から選択。|


|  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 11 | 21 ¦    ¦    ¦    ¦    ¦    ¦    ¦    |
|    | 22 | 32 ¦    ¦    ¦    ¦    ¦    | 92 |
|    |    | 33 | 43 ¦    ¦    ¦    | 83 |    |
|    |    |    | 44 | 54 ¦    | 74 |    |    |
|    |    |    |    | 55 | 65 |    |    |    |
|    |    |    |    ¦ 56 |    |    |    |    |
|    |    |    ¦    ¦    ¦ 67 |    |    |    |
|    |    ¦    ¦    ¦    ¦    ¦ 78 |    |    |
|    ¦    ¦    ¦    ¦    ¦    ¦    ¦ 89 |    |
