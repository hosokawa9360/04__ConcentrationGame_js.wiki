### その場でスプライトを変更する   
- 外部変数の画像の番号を配列で定義する  
`var gameArray = [0,0,1,1,2,2,3,3,4,4,5,5,6,6,7,7];
`  

- pictureValueというプロパティを利用して、値を入れている

`tile.pictureValue = gameArray[i];
`  
- 別の画像を割り当てる処理  
target.initWithFile("res/tile_"+target.pictureValue+".png");  


次は[05カードの一致不一致の判定](checkTiles.md)  
