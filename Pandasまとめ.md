# Pandaｓとは
- pandasは、NumPyを基盤にシリーズ(Series)とデータフレーム(DataFrame)というデータ型を提供しています。

# Pandas使い方

- NumPyをインポート方法 `import ｐandaｓ as pd`


- 各種命令


| No| 命令 | 説明 | 書き方 | 例 | 備考 |
|:---:|:---:|:---|:---|:---|:---|
| 01 | pd.read_csv()|  csvデータ読み取り |  pd.read_csv(対象データ,エンコード |  `pd.read_csv("data/201705health.csv",encoding="utf-8",index_col='日付',parse_dates=True)` | - |
| 01 | dataFrame.dropna()|  欠損値の行を削除 |  dataFrame.dropna() |  `dataFrame.dropna()` | - |
| 01 | dataFrame.fillna(0)|  欠損値に「0」を代入 |  dataFrame.fillna(0) |  `dataFrame.fillna(0)` | - |
| 01 | dataFrame.mean()|  平均値で欠損値を保管 |  dataFrame.fillna(dataFrame.mean())|  `dataFrame.fillna(dataFrame.mean())` | - |
| 01 | dataFrame.median()|  中央値で欠損値を保管 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | dataFrame.mode()|  最頻値で欠損値を保管 |  dataFrame.fillna(dataFrame.mode().iloc[0,:]) |  `dataFrame.fillna(dataFrame.mode().iloc[0,:])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |
| 01 | Series|  Seriesオブジェクト作成 |  Series(配列) |  `pd.Series([10,20,30,40])` | - |

$$
    y = ax
$$


