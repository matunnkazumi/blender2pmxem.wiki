# pmxstatus
## pmdinfo
### name
### name_e
### comment
### comment_e
## morphs
### morph
|属性名|意味|
---|---
|b_name||
|group||
|name||
|name_e||

## bones
### bone
|属性名|意味|
---|---
|b_name||
|add_move||
|add_rot||
|after_physical||
|fixed_axis||
|ik||
|level||
|local_axis||
|movable||
|name||
|name_e||
|operational||
|power||
|rotatable||
|visible||

#### local_x
|属性名|意味|
---|---
|x||
|y||
|z||

#### local_y
|属性名|意味|
---|---
|x||
|y||
|z||

#### local_z
|属性名|意味|
---|---
|x||
|y||
|z||

## labels
### label
|属性名|意味|
---|---
|name||
|name_e||
|type||

#### tab
|属性名|意味|
---|---
|name||
|type||

## materials
### material
|属性名|意味|
---|---
|b_name|blender上のMaterial名|
|both|両面描画|
|drop_shadow|セルフ影マップ|
|edge_size|エッジ(輪郭)サイズ|
|ground_shadow|地面影|
|name|材質名(日)|
|name_e|材質名(英)|
|on_edge|エッジ|
|on_shadow|セルフ影|
|toon|トゥーン|
|use_systemtoon|ユーザー設定トゥーン|
|power|反射強度|

#### edge_color
エッジ色

|属性名|意味|
---|---
|a|アルファ値 0〜1|
|r|赤 0〜1|
|g|緑 0〜1|
|b|青 0〜1|

#### deffuse
拡散色

|属性名|意味|
---|---
|a|アルファ値 0〜1, PMXEditor上の非透過度|
|r|赤 0〜1|
|g|緑 0〜1|
|b|青 0〜1|

#### specular
反射色

|属性名|意味|
---|---
|r|赤 0〜1|
|g|緑 0〜1|
|b|青 0〜1|

#### ambient
環境色

|属性名|意味|
---|---
|r|赤 0〜1|
|g|緑 0〜1|
|b|青 0〜1|

#### sphere
スフィア設定

|属性名|意味|
---|---
|path|スフィアマップ画像へのファイルパス|
|type|0:無効 1:乗算スフィア 2:加算スフィア 3:サブTex|

## rigid_bodies

### rigid
|属性名|意味|
---|---
|attach||
|friction||
|group||
|groups||
|mass||
|name||
|name_e||
|pos_dump||
|restitution||
|rot_dump||
|shape||
|type||

#### size
|属性名|意味|
---|---
|a||
|b||
|c||

#### rot
|属性名|意味|
---|---
|x||
|y||
|z||

## constraints

### constraint
|属性名|意味|
---|---
|body_A||
|body_B||
|name||
|name_e||

#### pos
|属性名|意味|
---|---
|x||
|y||
|z||

#### rot
|属性名|意味|
---|---
|x||
|y||
|z||

#### pos_limit
##### from
|属性名|意味|
---|---
|x||
|y||
|z||

##### to
|属性名|意味|
---|---
|x||
|y||
|z||

#### rot_limit
##### from
|属性名|意味|
---|---
|x||
|y||
|z||

##### to
|属性名|意味|
---|---
|x||
|y||
|z||

#### pos_spring
|属性名|意味|
---|---
|x||
|y||
|z||

#### rot_spring
|属性名|意味|
---|---
|x||
|y||
|z||
