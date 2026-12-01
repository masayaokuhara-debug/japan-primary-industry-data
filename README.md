# Japan Primary Industry Data

# 日本の一次産業データセット

日本の一次産業（農業・漁業・畜産・林業）の公的統計データを、
分析しやすいCSV形式に整理したデータセットです。

Curated CSV datasets on Japan's primary industries
(agriculture, fishery, livestock, forestry) — ready for analysis.

---

## データ一覧 / Datasets

### 国内 / Domestic (Japan)

| ファイル                                             | 内容                                       | データソース                        | 期間      | 更新頻度 |
| ---------------------------------------------------- | ------------------------------------------ | ----------------------------------- | --------- | -------- |
| `agriculture/production-timeseries.csv`              | 農業産出額（耕種・畜産・合計）の推移       | 農水省「生産農業所得統計」          | 1960–2022 | 年次     |
| `agriculture/census-timeseries.csv`                  | 農業経営体数・基幹的農業従事者数           | e-Stat「農林業センサス」            | 2005–2020 | 5年      |
| `agriculture/prefecture-ranking.csv`                 | 都道府県別 農業産出額ランキング            | 農水省「生産農業所得統計」          | 最新年    | 年次     |
| `agriculture/international-comparison.csv`           | 世界の農業生産額ランキング（億USドル）     | FAOSTAT                             | 最新年    | 年次     |
| `agriculture/commodity-ranking.csv`                  | 品目別 農業産出額ランキング                | 農水省「生産農業所得統計」          | 最新年    | 年次     |
| `agriculture/food-selfsufficiency-timeseries.csv`    | 食料自給率（カロリー・生産額・飼料）の推移 | 農水省「食料需給表」                | 1965–     | 年次     |
| `agriculture/food-selfsufficiency-by-item.csv`       | 品目別食料自給率                           | 農水省「食料需給表」                | 最新年    | 年次     |
| `agriculture/food-selfsufficiency-international.csv` | 主要国の食料自給率比較                     | 農水省試算                          | 最新年    | 年次     |
| `agriculture/abandoned-farmland-timeseries.csv`      | 耕作放棄地面積の推移                       | e-Stat「農林業センサス」            | 1985–     | 5年      |
| `fishery/production-timeseries.csv`                  | 漁業・養殖業生産量（海面・内水面）の推移   | 農水省「漁業・養殖業生産統計」      | 1960–2021 | 年次     |
| `fishery/census-timeseries.csv`                      | 漁業経営体数・従事者数・平均年齢           | e-Stat「漁業センサス」              | 2003–2018 | 5年      |
| `fishery/prefecture-ranking.csv`                     | 都道府県別 漁業生産量ランキング            | 農水省「海面漁業生産統計」          | 最新年    | 年次     |
| `fishery/international-comparison.csv`               | 世界の漁業・養殖業生産量ランキング         | FAO Yearbook                        | 最新年    | 年次     |
| `fishery/species-ranking.csv`                        | 主要魚種別の漁獲量と比較年変化率           | 農水省「海面漁業生産統計」          | 最新年    | 年次     |
| `fishery/output-value-timeseries.csv`                | 漁業産出額の推移（億円）                   | 農水省「漁業産出額」                | 1990–     | 年次     |
| `fishery/self-sufficiency-timeseries.csv`            | 水産物自給率の推移                         | 農水省「食料需給表」                | 1965–     | 年次     |
| `livestock/production-timeseries.csv`                | 畜産産出額（牛・豚・鶏など）の推移         | 農水省「生産農業所得統計」          | 1960–2022 | 年次     |
| `livestock/prefecture-ranking.csv`                   | 都道府県別 畜産産出額ランキング            | 農水省「生産農業所得統計」          | 最新年    | 年次     |
| `livestock/international-comparison.csv`             | 世界の食肉生産量ランキング                 | FAOSTAT                             | 最新年    | 年次     |
| `livestock/per-farm-headcount.csv`                   | 畜種別 戸数・飼養頭羽数・1戸あたり飼養頭数 | e-Stat「畜産統計」                  | 1990–     | 5年      |
| `livestock/feed-price-timeseries.csv`                | 配合飼料価格の推移                         | 農水省「飼料月報」                  | 2000–     | 年次     |
| `livestock/output-composition.csv`                   | 畜種別 産出額の構成比推移                  | 農水省「生産農業所得統計」          | 1990–     | 年次     |
| `forestry/production-timeseries.csv`                 | 素材生産量（製材・合板・チップ用材）の推移 | 農水省「木材統計」                  | 1960–2022 | 年次     |
| `forestry/census-timeseries.csv`                     | 林業経営体数・従事者数                     | e-Stat「農林業センサス」            | 2000–2020 | 5年      |
| `forestry/prefecture-ranking.csv`                    | 都道府県別 素材生産量ランキング（千m³）    | 農水省「木材統計」                  | 最新年    | 年次     |
| `forestry/international-comparison.csv`              | 世界の丸太生産量ランキング                 | FAO Yearbook                        | 最新年    | 年次     |
| `forestry/self-sufficiency-timeseries.csv`           | 木材自給率の推移                           | 林野庁「木材需給表」                | 1960–     | 年次     |
| `forestry/timber-price-timeseries.csv`               | スギ・ヒノキ素材価格の推移                 | 農水省「木材統計調査」              | 2000–     | 年次     |
| `forestry/production-value-timeseries.csv`           | 林業産出額の推移（木材・きのこ・薪炭）     | e-Stat「生産農業所得統計 林業部門」 | 1971–     | 年次     |

### グローバル / Global (50 countries)

Long形式（1行 = 1国×1年×1品目×1指標）で整理しています。

| ファイル                            | 内容                                   | データソース  | 期間      |
| ----------------------------------- | -------------------------------------- | ------------- | --------- |
| `global/agriculture/land.csv`       | 耕地・農地面積                         | FAOSTAT (RL)  | 1990–2024 |
| `global/agriculture/value.csv`      | 農業生産額（構成価格）                 | FAOSTAT (QV)  | 1990–2024 |
| `global/fishery/production.csv`     | 漁獲・養殖生産量（魚種別）             | FAO Fisheries | 1990–2024 |
| `global/fishery/trade.csv`          | 水産物の輸出入額                       | FAO Fisheries | 1990–2024 |
| `global/fishery/value.csv`          | 水産業生産額                           | FAO Fisheries | 1990–2024 |
| `global/livestock/production.csv`   | 食肉・乳製品・卵等の生産量             | FAOSTAT (QCL) | 1990–2024 |
| `global/livestock/stocks.csv`       | 家畜飼養頭数                           | FAOSTAT (QCL) | 1990–2024 |
| `global/livestock/trade.csv`        | 畜産物の輸出入額                       | FAOSTAT (TCL) | 1990–2024 |
| `global/livestock/value.csv`        | 畜産業生産額                           | FAOSTAT (QV)  | 1990–2024 |
| `global/forestry/production.csv`    | 丸太・製材・合板等の生産量             | FAOSTAT (FO)  | 1990–2024 |
| `global/forestry/land.csv`          | 森林面積                               | FAOSTAT (RL)  | 1990–2024 |
| `global/forestry/trade.csv`         | 林産物の輸出入額                       | FAOSTAT (FO)  | 1990–2024 |

---

## データ形式 / Data Format

- エンコーディング: UTF-8 (BOM付き / with BOM) — Excelで日本語がそのまま開けます
- 改行: CRLF
- ヘッダー: 1行目 日本語 / 2行目 英語
- 欠損値: 空セル
- 数値: カンマ区切りなし（例: 123456）

例:

```
年,国コード,国名,品目,指標,値,単位
year,country_iso3,country_name_ja,item_ja,indicator,value,unit
2022,JPN,日本,リンゴ,production,737100,t
```

---

## データソースと利用条件 / Data Sources & Licenses

| ソース                                           | ライセンス                                     | 注意事項               |
| ------------------------------------------------ | ---------------------------------------------- | ---------------------- |
| [e-Stat / 農林水産省](https://www.e-stat.go.jp/) | 政府統計・利用規約に基づく（出典表記義務あり） | 商用利用可             |
| [FAOSTAT](https://www.fao.org/faostat/)          | CC BY-NC-SA 3.0 IGO                            | 非商用・継承ライセンス |
| [FAO Fisheries](https://www.fao.org/fishery/)    | CC BY-NC-SA 3.0 IGO                            | 非商用・継承ライセンス |

FAOSTAT / FAO Fisheries が CC BY-NC-SA 3.0 IGO のため、
このリポジトリ全体は **CC BY-NC-SA 4.0** で配布します。

---

## 更新スケジュール / Update Schedule

毎月1日（JST 9:00 / UTC 00:00）に GitHub Actions で自動更新されます。
データソース側に更新がない場合、その月のコミットはスキップされます。

Monthly auto-update on the 1st of each month (09:00 JST).
Skipped if no upstream change.

---

## このデータを使った分析 / Analysis Examples

これらのデータを使ったインタラクティブなダッシュボードを公開しています:

- [農業ダッシュボード](https://sanchi.jp/data/agriculture/)
- [漁業ダッシュボード](https://sanchi.jp/data/fishery/)
- [畜産ダッシュボード](https://sanchi.jp/data/livestock/)
- [林業ダッシュボード](https://sanchi.jp/data/forestry/)
- [世界の農業](https://sanchi.jp/data/global/agriculture/)
- [世界の漁業](https://sanchi.jp/data/global/fishery/)
- [世界の畜産](https://sanchi.jp/data/global/livestock/)
- [世界の林業](https://sanchi.jp/data/global/forestry/)

---

## 引用方法 / How to Cite

このデータセットを利用する場合は、以下の形式での出典表記をお願いします:

```
出典: sanchi.jp (https://sanchi.jp) — Japan Primary Industry Data
Source: sanchi.jp (https://sanchi.jp) — Japan Primary Industry Data
```

加えて、各CSVの元データソース（e-Stat, FAOSTAT等）の出典表記も必要です。
For each CSV, please also cite the original source (e-Stat, FAOSTAT, etc.).

---

## 変更履歴 / Changelog

| 日付 | ファイル | 変更 | 理由 |
| --- | --- | --- | --- |
| 2026-11-20 | `fishery/output-value-timeseries.csv` | 列名 `海面漁業_百万円`→`海面漁業_億円`、`海面養殖業_百万円`→`海面養殖業_億円`、`内水面_百万円`→`内水面_億円`、`合計_百万円`→`合計_億円`（英語 `*_million_yen`→`*_100m_yen`）。値は変更なし | 値は億円なのに列名が百万円になっていた |
| 2026-11-20 | `agriculture/international-comparison.csv` | 列名 `穀物生産量_百万トン`→`農業生産額_億USドル`（英語 `cereal_production_million_tons`→`production_value_100m_usd`）。値は変更なし | 中身は FAOSTAT の農業生産額（億USドル）で、穀物生産量ではなかった |
| 2026-11-20 | `agriculture/production-timeseries.csv`・`agriculture/prefecture-ranking.csv`・`agriculture/commodity-ranking.csv`・`livestock/production-timeseries.csv`・`livestock/prefecture-ranking.csv`・`livestock/output-composition.csv`・`forestry/production-value-timeseries.csv` | 英語の列名 `*_billion_yen`→`*_100m_yen`（`crops_billion_yen`→`crops_100m_yen`、`livestock_billion_yen`→`livestock_100m_yen`、`total_billion_yen`→`total_100m_yen`、`production_billion_yen`→`production_100m_yen`、`value_billion_yen`→`value_100m_yen`、`beef_cattle_billion_yen`→`beef_cattle_100m_yen`、`dairy_cattle_billion_yen`→`dairy_cattle_100m_yen`、`pigs_billion_yen`→`pigs_100m_yen`、`poultry_billion_yen`→`poultry_100m_yen`、`wood_billion_yen`→`wood_100m_yen`、`mushroom_billion_yen`→`mushroom_100m_yen`、`charcoal_billion_yen`→`charcoal_100m_yen`、`byproduct_billion_yen`→`byproduct_100m_yen`）。日本語の列名と値は変更なし | 値は億円（1億円）なのに、英語の列名が billion yen（10億円）になっていた |
| 2026-11-20 | `forestry/prefecture-ranking.csv` | 列名 `林業産出額_億円`→`素材生産量_千立方メートル`（英語 `production_billion_yen`→`roundwood_production_thousand_m3`）。ファイルの説明も「都道府県別 林業産出額ランキング」→「都道府県別 素材生産量ランキング（千m³）」、出典を「生産農業所得統計」→「木材統計」に。値は変更なし | 中身は農水省「木材統計」の素材生産量（千m³）で、林業産出額（億円）ではなかった |

---

## 運営 / Maintained by

[sanchi.jp](https://sanchi.jp) — 一次産業データメディア
AjiTokyo株式会社
