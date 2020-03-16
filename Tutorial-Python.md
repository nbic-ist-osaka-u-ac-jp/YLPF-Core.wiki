
# Python 版 動作確認方法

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

    cd test/pf/src/main/python/dcm/model/battm

### スクリプトと入力ファイル一覧

このディレクトリの中には以下のファイルが存在しています。

     % ls
    average.csv  test.csv      train.csv      validation.csv
    clean.sh     test_norm.sh  train_norm.sh  vlabel.csv
    install.sh   test.sh       train.sh       ylabel.csv


| ファイル名     | 用途                                               |
-----------------|-----------------------------------------------------
| average.csv    | アトラクター定義ファイル                           |
| clean.sh       | テスト実行時生成されるファイルを削除するスクリプト |
| install.sh     | 必要なモジュールをインストールするスクリプト       |
| test.csv       | テスト用 入力データ                                |
| test_norm.sh   | 入力データに対して正規化を行いテストを行う         |
| test.sh        | テストを行う                                       |
| train.csv      | 訓練用 入力データ                                  |
| train_norm.sh  | 入力データに対して正規化を行い訓練を行う           |
| train.sh       | 訓練を行う                                         |
| validation.csv | 訓練時の精度確認用のファイル                       |
| vlabel.csv     | 訓練時の精度確認時に使用する正解ラベル             |
| ylabel.csv     | 正解ラベル                                         |

average.csv はアトラクター定義ファイルです。

      1,   2,   3   アトラクタIndex
    0.8, 0.0, 0.0   特徴量 1
    0.0, 0.8, 0.0   特徴量 2
    0.0, 0.8, 0.8   特徴量 3

1 行目にアトラクタIndex番号、2行目以降に各アトラクターの特徴量の平均値が記載されています。
訓練を実行することで train.csv から average.csv を生成することも可能です。

test.csv はテストデータファイルです。

![test.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/stimulus.jpg)

理想的な値のアトラクタ1～3がそれぞれ20個、合計60個並んだ疑似データです。


### 訓練の実行

train.csv、validation.csv、ylabel.csv、vlabel.csv を用意し、train.sh を実行します。

    train.csv -> train.sh -> average.csv

実行すると以下のように表示されます。

     % ./train.sh
    + BASE_DIR=../../../../../../../../pf/src/main/python/dcm/model/battm
    + python3 ../../../../../../../../pf/src/main/python/dcm/model/battm/bam_py/est.py
     --Xfile train.csv --train_only 1 --AVGfile average.csv --base_dir . 
     --logfile log.txt --bam_s 0.1 --bam_r 2.7 --bam_rambda 1.4 
     --bam_q 0.489898 --ukf_alpha 0.01 --ukf_beta 2.0 --ukf_kappa 0.0 
     --reset_every 0 --repeat_cnt 1 --select_data : --select_feat : --normalize 0 --level 20

ログは log.txt に出力されているため、中身を確認します。

     % cat log.txt
    2020-03-11 16:39:32,008 INFO BAttM :Started BAttM ver[2020.02.21.1500] with 
      args: Namespace(AVGfile='average.csv', Xfile='train.csv', bam_q=0.489898, 
      bam_r=2.7, bam_rambda=1.4, bam_s=0.1, base_dir='.', cli_mode=1, 
      conf_file='cBAttM.csv', idx_file='iBAttM.csv', json_file='cfg.json', 
      level=20, logfile='log.txt', min_max_all='min_max_all.csv', no_out=0, 
      normalize=0, p_file='pBAttM.csv', pkl_name='', repeat_cnt=1, reset_every=0, 
      result_file='', save_cfg=0, select_attr='0,1', select_data=':', 
      select_feat=':', test_file='test.csv', timestamp='', train_only=1, 
      ukf_alpha=0.01, ukf_beta=2.0, ukf_kappa=0.0, valid_file='validation.csv', 
      vlabel_name='vlabel.csv', ylabel_name='ylabel.csv', z_file='zBAttM.csv')
    2020-03-11 16:39:32,009 INFO BAttM :Loaded (3, 3) shape category patterns from average.csv.
    2020-03-11 16:39:32,009 INFO BAttM :Reading stimulus from validation.csv...
    2020-03-11 16:39:32,009 INFO BAttM :Loaded 3 items in stimulus file.
    2020-03-11 16:39:32,010 INFO BAttM :BAttM.estimation.1step for 0 step
    2020-03-11 16:39:32,011 INFO BAttM :BAttM.estimation.1step for 1 step
    2020-03-11 16:39:32,013 INFO BAttM :BAttM.estimation.1step for 2 step
    2020-03-11 16:39:32,014 INFO BAttM :Formatting results...
    2020-03-11 16:39:32,015 INFO BAttM :Writing CSVs...
    2020-03-11 16:39:32,016 INFO BAttM :Finished.



### テストの実行

average.csv、test.csv、ylabel.csv が存在する状態で test.sh を実行します。

     % ./test.sh
    + BASE_DIR=../../../../../../../../pf/src/main/python/dcm/model/battm
    + python3 ../../../../../../../../pf/src/main/python/dcm/model/battm/bam_py/est.py 
      --test_file test.csv --train_only 0 --AVGfile average.csv --base_dir . 
      --logfile log.txt --bam_s 0.1 --bam_r 2.7 --bam_rambda 1.4 --bam_q 0.489898 
      --ukf_alpha 0.01 --ukf_beta 2.0 --ukf_kappa 0.0 --reset_every 0 --repeat_cnt 1 
      --select_data : --select_feat : --normalize 0 --level 20

実行結果は例えば、以下のように log.txt に出力されています。

    % cat log.txt
    2020-03-11 16:43:41,907 INFO BAttM :Started BAttM ver[2020.02.21.1500] with args: 
    Namespace(AVGfile='average.csv', Xfile='train.csv', bam_q=0.489898, bam_r=2.7, 
    bam_rambda=1.4, bam_s=0.1, base_dir='.', cli_mode=1, conf_file='cBAttM.csv', 
    idx_file='iBAttM.csv', json_file='cfg.json', level=20, logfile='log.txt', 
    min_max_all='min_max_all.csv', no_out=0, normalize=0, p_file='pBAttM.csv', 
    pkl_name='', repeat_cnt=1, reset_every=0, result_file='', save_cfg=0, 
    select_attr='0,1', select_data=':', select_feat=':', test_file='test.csv', 
    timestamp='', train_only=0, ukf_alpha=0.01, ukf_beta=2.0, ukf_kappa=0.0, 
    valid_file='validation.csv', vlabel_name='vlabel.csv', ylabel_name='ylabel.csv', 
    z_file='zBAttM.csv')
    2020-03-11 16:43:41,907 INFO BAttM :Loaded (3, 3) shape category patterns from average.csv.
    2020-03-11 16:43:41,907 INFO BAttM :Reading stimulus from test.csv...
    2020-03-11 16:43:41,908 INFO BAttM :Loaded 60 items in stimulus file.
    2020-03-11 16:43:41,909 INFO BAttM :BAttM.estimation.1step for 0 step
    2020-03-11 16:43:41,910 INFO BAttM :BAttM.estimation.1step for 1 step
    2020-03-11 16:43:41,913 INFO BAttM :BAttM.estimation.1step for 2 step
    ...
    2020-03-11 16:43:42,000 INFO BAttM :BAttM.estimation.1step for 58 step
    2020-03-11 16:43:42,001 INFO BAttM :BAttM.estimation.1step for 59 step
    2020-03-11 16:43:42,002 INFO BAttM :Formatting results...
    2020-03-11 16:43:42,015 INFO BAttM :Writing CSVs...
    2020-03-11 16:43:42,017 INFO BAttM :Finished.

### 出力ファイル一覧

テストを実行すると、以下のファイルが生成されます。


| ファイル名       | 説明                                               |
-------------------|-----------------------------------------------------
| iBAttM.csv       | 最大確信度になるIndex番号                          |
| zBAttM.csv       | z空間の位置                                        |
| pBAttM.csv       | アトラクタ毎の共分散和                             |
| cBAttM.csv       | 確信度                                             |


cBAttM.csv には BAttM の判定結果である確信度が出力されます。

![cBAttM.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/prob_stat.jpg)

zBAttM.csv には Z 空間の位置が出力されます。

![zBAttM.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/zbattm.jpg)

pBAttM.csv には アトラクタ毎の共分散和が表示されます。

![pBAttM.csv](https://raw.githubusercontent.com/nbic-ist-osaka-u-ac-jp/YLPF-Core/master/images/pBattM.jpg)


## 準備されているデータ以外でのテスト

average.csv 及び test.csv の
2 ファイルにアトラクタ定義と入力データを記述すれば、自分が
試したいデータでテストすることができます。

但し、test.sh の パラメータ s は入力データ毎に調整する必要があります。

    --bam_s 0.1 \

また、入力データは 0.0 - 1.0 で正規化されているものとしています。

正規化を行う場合は train_norm.sh 及び test_norm.sh を使用します。


## コマンドライン引数

test.sh 及び train.sh で指定されているコマンドライン引数以外にも、以下の引数を指定できます。


| オプション    | 型       | 初期値            | 説明                                                   |
----------------|----------|-------------------|---------------------------------------------------------
| -h, --help    |          |                   | ヘルプメッセージを表示してプログラムを終了する         |
| --Xfile       | 文字列   | "train.csv"       | 訓練用入力データファイル名                             |
| --train_only  | 整数     | 1                 | 訓練モード or テストモードの指定。                     |
| --AVGfile     | 文字列   | "average.csv"     | アトラクターファイル名                                 |
| --conf_file   | 文字列   | "cBAttM.csv"      | 確信度ファイル名                                       |
| --z_file      | 文字列   | "zBAttM.csv"      | Z 空間情報ファイル名                                   |
| --p_file      | 文字列   | "pBAttM.csv"      | アトラクタ毎の共分散和情報ファイル名                   |
| --idx_file    | 文字列   | "iBAttM.csv"      | 最大確信度Index情報ファイル名                          |
| --level       | 整数     | 20                | ログレベル(Debug:10 Info:20 Warn:30 Error:40 Fatal:50) |
| --base_dir    | 文字列   | "./"              | 作業ディレクトリ                                       |
| --bam_r       | 実数     | 3.0000000         | BAttM パラメータ R                                     |
| --bam_rambda  | 実数     | 1.0000000         | BAttM パラメータ β                                    |
| --bam_q       | 実数     | 0.4898979         | 動的不確実性                                           |
| --bam_s       | 実数     | 0.4000000         | センサ不確実性                                         |
| --ukf_alpha   | 実数     | 0.0100000         | UKF パラメータα                                       |
| --ukf_beta    | 実数     | 2.0000000         | UKF パラメータβ                                       |
| --ukf_kappa   | 実数     | 0.0000000         | UKF パラメータκ                                       |
| --repeat_cnt  | 整数     | 10                | 1 入力データ毎の繰り返し回数                           |
| --logfile     | 文字列   | "log.txt"         | ログファイル名                                         |
| --reset_every | 整数     | 1                 | 入力データ毎に内部状態をリセットする                   |
| --select_data | 文字列   | ':'               | 入力データを選択する                                   |
| --select_feat | 文字列   | ''                | 使用する特徴量次元を選択する                           |
| --ylabel_name | 文字列   | 'ylabel.csv'      | 正解ラベルファイル名                                   |
| --normalize   | 整数     | 1                 | 正規化モード(1:既存ファイル参照, 2:新規正規化)         |
| --min_max_all | 文字列   | 'min_max_all.csv' | 正規化指定ファイル                                     |
| --test_file   | 文字列   | 'test.csv'        | テスト用入力データファイル名                           |
| --valid_file  | 文字列   | 'validation.csv'  | 検証用入力データファイル名                             |
| --vlabel_name | 文字列   | 'vlabel.csv'      | 検証用入力データ正解ラベルファイル名                   |


