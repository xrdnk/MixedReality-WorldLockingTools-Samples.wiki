# 概要

WorldLockingTools-SamplesにあるQRSpacePinsを多少拡張したシーン．  
アプリを起動し，QRコードを読み取るとQRコードのTransform情報に合わせて，  
Unityのワールド空間との位置合わせが行われる．   
一度QRコード読み取りが完了すると，そこでSpacePinが打たれる．  
SpacePinが複数あるとワールド空間がおかしくなるため，  
SpacePinの更新(QRCode読み取り更新)を行う場合は，一度SpacePinをクリアする処理が現段階必要．  
本シーンは全てローカルで完結しているので，ネットワークの接続は必要ない． 

# 検証環境

* Unity 2019.4.27f1
* Legacy XR (XR Plugin Management を利用した場合は未検証)

# 利用方法

## コンテンツ準備

位置合わせを行いたいコンテンツを準備する．コンテンツはモデル，舞台，ワールド，フィールド等の意味が含まれる．  

例えば現実空間との位置合わせを行いたい場合，以下の手順が想定される．  

Unity側の準備
1. 現実空間をTangoやLiDARスキャナアプリを利用するなどしてスキャンする．
2. スキャンしたオブジェクトをUnityに読み込み，フィールドオブジェクトとする．
3. 位置合わせを行いたい箇所に空のオブジェクトを作り，QRCode_i (i >= N, Nは自然数) と命名する．
4. QRCode_i の高さ(transform.position.y)は現実空間の高さに合わせる（経験則的に1.45～1.55m程度が望ましい)
5. QRCode_i の位置調整が完了した後，フィールドオブジェクトを透明化(オクルージョンのため)する．

現実側の準備
1. 「Unity側の準備」手順4と同じ高さの所にQRCodeを貼る．高さは「地面からQRCodeの中心の距離」のことを言う．

QRコードは鉛直方向あるいは水平方向に平行にして（つまり壁や地面，机に貼る．斜めにしない）設置するのが推奨される．

## World Locking Tools を用いた QRコード読み取り方法の解説

### WorldLockingManager

WorldLocking.Core/Prefab で提供されている．  

WorldLockingContext.csコンポーネントがアタッチされているが，  
上辺はプロパティ設定が行うためだけにある，実質中身はWorldLockingManagerが担っている．  
WorldLockingToolsを利用するのに必要な管理オブジェクト．  

#### Adjustment Frame

### QRCodeMiniManager

Microsoft.MixedReality.QR.QRCodeWatcher のラッパークラス．  
QRCodeに対する読取・更新・削除を行う管理コンポーネント．  

### QRSpacePinGroup

Inspectorを通してOrienterコンポーネントとQRCodeオブジェクトのTransform情報を参照する．  
MarkerHighlightPrefabにはQRコードを発見した時に表示するオブジェクトを設定する．  

### Orienter と QRCode