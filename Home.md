Welcome to the PostGISJapan wiki!

https://postgis.net/docs/manual-3.1/ST_AsGeoJSON.html


- ST_Unionはシングルポリゴンを返す
- ST_Unionは内側の線消す
- ST_Collectはマルチ系(マルチポリゴン、マルチラインストリング)を返す
- ST_Collectは内側の線を消さない
- ST_CollectはST_Unionよりコストが低い
- ST_ExteriorRingはシングルポリゴンに対して効く、マルチポリゴンには効かない
- 内側の線を消すときはST_UnionしたポリゴンをST_ExteriorRingする
