Welcome to the DeepLearningShogi wiki!

# How to enjoy DeepLeaningShogi(dlshogi)
**注：本記事は有志による執筆であり、内容の正しさや動作することを保証するものではありません**

## 事前準備
### 必要なハードウエア
- AVX命令に対応したx86-64 CPU
- CUDA 10以上に対応したGPU(GeForce 1080など)

### 必要なソフトウエア
- NVIDIA ドライバ(詳細は後述)
- CUDA 10.1 or 10.0 
- cuDNN 7.6 or 7.5
- g++,または,VisualStudio (ソースコードからビルドする場合)

### お勧めな環境
- Ubuntu18
  - windowsユーザでもubuntu18とのデュアルブートやバーチャルマシンの利用を検討することをお勧めします

### NVIDIAドライバのインストール方法
Ubuntuユーザについてはdockerを使うことをお勧めします。
どうしてもwindowsを使いたいユーザは頑張ってください。macは動作が[色々不安定で怪しい](https://qiita.com/tand826/items/dad36366c069cd538dd3)ので諦めることをお勧めします。以下のリンクがヒントになるでしょう。

- [windows向けの導入記事(NVIDIAドライバ+cuda+cudnn)](https://qiita.com/rhene/items/31bf4713b9dbda28bcc1)
- [Ubuntu18向け導入記事(楽)](https://qiita.com/kannkyo/items/c506437704cd62b31077)

### dockerのインストール(ubuntu)
最新版のdlshogiは`pytorch/pytorch:1.3-cuda10.1-cudnn7-devel`環境下で動かせます。dockerの導入に関しては、例えば以下が参考になります。

- [dockerを経由してpytorchの環境構築](https://qiita.com/tomp/items/50081b99df7963462488)

dockerが正しく導入できた場合、以下のコマンドでcuda10.1+cudnn7が入ったコンテナを起動することが出来ます。

    docker pull pytorch/pytorch:1.3-cuda10.1-cudnn7-devel
    docker run -v :/home:/home -it pytorch/pytorch:1.3-cuda10.1-cudnn7-devel

## dlshogiをビルドする(ubuntu)

    git clone https://github.com/TadaoYamaoka/DeepLearningShogi.git
    cd DeepLearningShogi/usi/
    make

## dlshogiの実行

### windows
[dlshogiのリリースページ](https://github.com/TadaoYamaoka/DeepLearningShogi/releases)からバイナリをダウンロードすることで動かすことが出来ます(動いてなかったら恐らく導入を失敗しています)

## ubuntu
`usi/bin`に`usi`という名前のバイナリが生成されます。これを実行することで動かすことが出来ます。

## 動かす場合の注意点
### バイナリのファイル名
- dlshogiは複数のネットワーク構造を単一の実行ファイルで扱うことが出来ます。どのネットワーク構造を使うかは[**評価関数のファイル名**を参照して決定](https://github.com/TadaoYamaoka/DeepLearningShogi/blob/master/usi/UctSearch.cpp#L180)しています。具体的には現在最新版の評価関数名には`fused_wideresnet10`が含まれている必要があります。有志評価関数などを使う際には注意してください。
  - ネットワークの読み込みに失敗した場合、`isready`コマンドを押した時点で落ちます

### 探索中にクラッシュする
- uctのハッシュメモリが足りていない可能性が高いです。詳しくは[このへん](https://github.com/TadaoYamaoka/DeepLearningShogi/issues/10)を参照すると良いでしょう。