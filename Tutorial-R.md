
# R版 動作確認方法

## ソースの取得

### git コマンドの確認

git コマンドで必要な環境を取得します。環境に git コマンドがインストール
されていない場合、Ubuntu Linux であれば次のようにします。

    sudo apt-get install git

### 動作環境の取得

git コマンドで本リポジトリをダウンロードします。

    git clone https://github.com/nbic-ist-osaka-u-ac-jp/YLPF-Core.git

ダウンロードに成功すると以下のように表示されます。

    % git clone https://github.com/nbic-ist-osaka-u-ac-jp/YLPF-Core.git
    Cloning into 'YLPF-Core'...
    remote: Enumerating objects: 7, done.
    remote: Counting objects: 100% (7/7), done.
    remote: Compressing objects: 100% (5/5), done.
    remote: Total 7 (delta 0), reused 0 (delta 0), pack-reused 0
    Unpacking objects: 100% (7/7), done.

## 動作確認

### ディレクトリの移動

ダウンロードした動作環境のトップディレクトリに移動し、ls でファイル内容を
確認します。

    cd YLPF-Core
    ls

次のように結果が表示されます。ソースは pf ディレクトリ、動作確認用の
スクリプト・データファイル群は test ディレクトリに存在します。

    % ls
    clean.sh  LICENSE  pf   README.md  test

スクリプト・データが存在するディレクトリに移動します。

    cd test/pf/src/main/R/dcm/model/battm

### スクリプトと入力ファイル一覧

このディレクトリの中には以下のファイルが存在しています。

     % ls
    clean.sh  current_obs_stimulus.csv  current_traffic_pat.csv  test.sh


| ファイル名                | 用途                                               |
----------------------------|-----------------------------------------------------
| clean.sh                  | テスト実行時生成されるファイルを削除するスクリプト |
| current_obs_stimulus.csv  | 入力データ                                         |
| current_traffic_pat.csv   | アトラクター定義ファイル                           |
| test.sh                   | テスト実行スクリプト                               |

current_traffic_pat.csv はアトラクター定義ファイルです。

      1,   2,   3   アトラクタIndex
    0.8, 0.0, 0.0   特徴量 1
    0.0, 0.8, 0.0   特徴量 2
    0.0, 0.8, 0.8   特徴量 3

1 行目にアトラクタIndex番号、2行目以降に各アトラクターの特徴量の平均値が記載されています。

current_obs_stimulus.csv は入力データファイルです。

![current_obs_stimulus.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/stimulus.jpg)

理想的な値のアトラクタ1～3がそれぞれ20個、合計60個並んだ疑似データです。

### テストの実行

R 及び必須ライブラリが正しくインストールされ、実行できる状態かを確認するために、
test.sh を実行します。

    ./test.sh

実行結果は例えば、以下のように表示されます。

     % ./test.sh
    + BASE_DIR=../../../../../../../../pf/src/main/R/dcm/model/battm/
    + ../../../../../../../../pf/src/main/R/dcm/model/battm//est.R
    [1] " INFO: Started BAttM run_in_python[0] pwd[../../../../../../../../pf/src/main/R/dcm/model/battm] ver[2019.04.02.1145]"
    [1] " INFO: Reading category patterns from file..."
    [1] " INFO: Creating new configuration with given category patterns..."
    [1] "DEBUG: i=1, dim_z=3, num_a=3"
    [1] "DEBUG: i=2, dim_z=3, num_a=3"
    [1] "DEBUG: i=3, dim_z=3, num_a=3"
    [1] " INFO: Reading stimulus from current_obs_stimulus.csv..."
    [1] " INFO: Loaded 60 items in stimulus file."
    [1] " INFO: Making BAttM model..."
    [1] " INFO: BAttM estimation for 60 steps"
    [1] " INFO: BAttM.estimation.1step for 1 step"
    [1] " INFO: Saving configuration file to serialized.rds..."
    [1] " INFO: Restoring configuration file from serialized.rds..."
    [1] " INFO: BAttM.estimation.1step for 2 step"
    [1] " INFO: Saving configuration file to serialized.rds..."
    [1] " INFO: Restoring configuration file from serialized.rds..."
    [1] " INFO: BAttM.estimation.1step for 3 step"
    [1] " INFO: Saving configuration file to serialized.rds..."
    [1] " INFO: Restoring configuration file from serialized.rds..."
    ...
    [1] " INFO: BAttM.estimation.1step for 59 step"
    [1] " INFO: Saving configuration file to serialized.rds..."
    [1] " INFO: Restoring configuration file from serialized.rds..."
    [1] " INFO: BAttM.estimation.1step for 60 step"
    [1] " INFO: Saving configuration file to serialized.rds..."
    [1] " INFO: Saving configuration file to serialized.rds..."
    [1] " INFO: Formatting results..."
    [1] " INFO: Writing CSVs..."
    [1] " INFO: Finished."

### 出力ファイル一覧

テストを実行すると、以下のファイルが生成されます。


| ファイル名       | 説明                                               |
-------------------|-----------------------------------------------------
| iBAttM.csv       | 最大確信度になるIndex番号                          |
| zBAttM.csv       | z空間の位置 
| pBAttM.csv       | アトラクタ毎の共分散和                             |
| serialized.rds   | モデル状態をシリアライズしたファイル               |
| prob_static.csv  | 確信度                                             |
| result.csv       | prob_static.csv と同様                             |


prob_stat.csv には BAttM の判定結果である確信度が出力されます。

![prob_stat.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/prob_stat.jpg)

zBAttM.csv には Z 空間の位置が出力されます。

![zBAttM.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/zbattm.jpg)

pBAttM.csv には アトラクタ毎の共分散和が表示されます。

![pBAttM.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/pBattM.jpg)


## 準備されているデータ以外でのテスト

current_traffic_pat.csv 及び current_obs_stimulus.csv の
2 ファイルにアトラクタ定義と入力データを記述すれば、自分が
試したいデータでテストすることができます。

但し、`pf/src/main/R/dcm/model/battm/Configs.R` の
パラメータ s は入力データ毎に調整する必要があります。

    # センサの不確実性 (sensory uncertainty)
    config$s <- 0.100

また、入力データは 0.0 - 1.0 で正規化されているものとしています。

