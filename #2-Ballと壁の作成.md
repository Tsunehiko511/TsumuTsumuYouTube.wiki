## 目標
* 画像の用意
* ボールの作成
* 受け皿の作成

## 画像の用意
https://github.com/Tsunehiko511/TsumuTsumuYouTube/releases/tag/v1.0.0

Assets→Import Package→Custom Package  
またはプロジェクトを開いた状態でインポートしたいUnity Packageをクリックしてインポート  
<img width="585" alt="スクリーンショット 2021-07-12 22 15 28" src="https://user-images.githubusercontent.com/53932961/125294221-0ded8400-e35f-11eb-95a5-0c1ee74dd370.png">

## 画面サイズ
* 1920×1080

## ボールの作成
* ヒエラルキーにボールの画像をドラッグドロップ
<img width="278" alt="スクリーンショット 2021-07-12 22 34 01" src="https://user-images.githubusercontent.com/53932961/125296471-49894d80-e361-11eb-8e9c-48d721e0c9c0.png">

* ボールのInspectorからRigidbody 2Dを追加
<img width="276" alt="スクリーンショット 2021-07-12 22 35 14" src="https://user-images.githubusercontent.com/53932961/125296643-750c3800-e361-11eb-9e36-1b2c2cdb0ce1.png">

* ボールにCircle Collider 2Dを追加
<img width="276" alt="スクリーンショット 2021-07-12 22 47 09" src="https://user-images.githubusercontent.com/53932961/125298462-1d6ecc00-e363-11eb-83a6-aa93e9d4ebb5.png">

## 壁の作成
* Create Emptyで空のObjectを作成し、Wallという名前に変更
<img width="281" alt="スクリーンショット 2021-07-12 22 39 26" src="https://user-images.githubusercontent.com/53932961/125297423-2e6b0d80-e362-11eb-8b1b-0b534685a172.png">
<img width="285" alt="スクリーンショット 2021-07-12 22 41 38" src="https://user-images.githubusercontent.com/53932961/125297616-58243480-e362-11eb-8f60-7317cfcc0182.png">

* WallにEdge Collider 2Dを追加
<img width="276" alt="スクリーンショット 2021-07-12 22 42 39" src="https://user-images.githubusercontent.com/53932961/125297867-991c4900-e362-11eb-82ee-0fb5288ac214.png">

* Edit Colliderを選択し、受け皿の形になるよう編集
<img width="1153" alt="スクリーンショット 2021-07-12 22 45 10" src="https://user-images.githubusercontent.com/53932961/125298280-f57f6880-e362-11eb-9c1f-6598d5301054.png">

## ボールを跳ねさせる
* Assets配下にPhysics Material 2Dを作成、名前を「BallPhysicsMaterial2D」に変更（何でも可）
<img width="489" alt="スクリーンショット 2021-07-12 22 51 57" src="https://user-images.githubusercontent.com/53932961/125299171-dc2aec00-e363-11eb-8110-8b2cd74bf9ca.png">

* 跳ねる率を0.5に調整
<img width="289" alt="スクリーンショット 2021-07-12 22 54 35" src="https://user-images.githubusercontent.com/53932961/125299546-37f57500-e364-11eb-8a63-730b70beddbf.png">

* ボールのRigidbody 2DとCircle Collider 2Dに作成したマテリアルを設定
<img width="290" alt="スクリーンショット 2021-07-12 22 56 32" src="https://user-images.githubusercontent.com/53932961/125299897-860a7880-e364-11eb-8af5-8626f3ac09ab.png">