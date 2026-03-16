Japanese markdown chunk:
# vr-lenspark
The Japanese README is here: [README.ja.md](README.ja.md)

VR-lenspark は Three.js ベースの WebXR アプリケーションで、仮想現実のカフェ「LensPark」の様々な食べ物を紹介します。

## デモ
デモは[https://code4fukui.github.io/vr-lenspark/](https://code4fukui.github.io/vr-lenspark/)で閲覧できます。Quest及びVision Proヘッドセットに対応しています。

## 機能
- ワッフルとホットサンドイッチの3Dモデルを仮想環境に表示する
- 各アイテムにテキストラベルを追加する
- WebXRによる没入型仮想現実エクスペリエンスをサポートする
- レンダリングと操作には Three.js およびその関連ライブラリを使用する

## 要件
- WebXRに対応したブラウザ(Chrome、Edgeなど)または、Oculus Quest、Vision ProのようなVRヘッドセット

## 使用方法
アプリケーションをローカルで実行するには:

1. リポジトリをクローンします: `git clone https://github.com/code4fukui/vr-lenspark.git`
2. プロジェクトディレクトリに移動します: `cd vr-lenspark`
3. ローカルWebサーバを使ってファイルを配信します (例: `python -m http.server 8000`)
4. ブラウザで `http://localhost:8000` にアクセスします

## データ / API
アプリケーションでは、ローカルの `lenspark-waffle.glb` および `lenspark-hotsand.glb` ファイルから読み込まれる食品アイテムの3Dモデルを使用しています。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
