# インストール方法

## R 版

Ubuntu/Raspbian の例を示します。

### 基本パッケージのインストール
R を APT でインストールします。

    apt install -y r-base r-cran-mvtnorm

### MASS のインストール
MASS ライブラリをインストールします。

    r=https://ftp.yz.yamagata-u.ac.jp/pub/cran/
    sudo -H R -q -e "install.packages('MASS', repo='$r')"

以上で完了です。    

## Python 版

scipy, numpy, scikit-learn を pip3 でインストールします。
    pip3 install scipy
    pip3 install numpy
    pip3 install scikit-learn

システム全体に変更を加える場合は sudo を付与して実行します。

    sudo pip3 install scipy
    sudo pip3 install numpy
    sudo pip3 install scikit-learn

