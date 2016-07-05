# Sprite クラスを拡張する

タッチやクリックに反応するSpriteクラス

`var MemoryTile = cc.Sprite.extend({  `
`ctor:function() {`  
`this._super();`  
`this.initWithFile(res.cover_png);`  
//イベントマネージャにイベントリスナーを追加     `cc.eventManager.addListener(listener.clone(),this);`     //addListener メソッドで使用した変数に合わせてlistenerを定義している  ** ※補足説明参照 **  
}, });  

//listnerの宣言  
 var listener = cc.EventListener.create({  
    //リスナーを生成している
    //イベントのタイプを指定してる TOUCH_ONE_BY_ONE は シングルタッチを許可してる
    event: cc.EventListener.TOUCH_ONE_BY_ONE,
`swallowTouches: true, `//１つのアクティブなタッチがあったら他のタッチは無視  

onTouchBegan: function (touch, event) {  
  //タッチやマウスクリックの処理が始まる

   var target = event.getCurrentTarget();  
   //クリックされたターゲットを返している  

   `** var location = target.convertToNodeSpace(touch.getLocation());`     //touch.getLocation() タッチまたはクリック時のゲーム内の座標を取得することができる**  

   //convertToNodeSpace タイル地震からの相対座標に変換する これにより、タイルを基準とした座標となる  

   `var targetSize = target.getContentSize();`     //target.getContentSize ターゲットの幅と高さを返す この場合はタイル

   `var targetRectangle = cc.rect(0, 0, targetSize.width, targetSize.height);`  
   //cc.rect はタイルと同じ大きさの矩形を定義、クリックがこの矩形の中にあったかどうか知ることができるようになる  

   ' if (cc.rectContainsPoint(targetRectangle, location)) { '  
   // 座標が矩形の内側にあるかどうか調べています   
  ` console_label.setString("I piced a tile!!");  `  
  ` setTimeout(function() { `  
  ` console_label.setString(""); `  
      ** //補足説明参照 **  
`}, 1500);`   
// 一秒後に消える
  }  
}  


});

##（補足） 関数、クラスへのデータの受け渡し　　

今回は、gameレイヤでインスタンスした console_label に var listener = cc.EventListener.create({ ～で 文字列を与えています。　　

`console_label.setString("I piced a tile!!");`　　
 この場合は、console_labelのインスタンス場所と処理される場所が異なるため、 gameレイヤの中で次のように定義しても、関数を跨いで利用できません。   

 `var label = cc.LabelTTF.create("This is Next Scene!!", "Arial", 26);`  
`label.setPosition(size.width / 2, size.height / 2);`  

※関数の中の内部var変数は関数の処理が終わったら消去される。
外部の関数からは参照できない. そこで、console_labelを事前に外部変数として定義しておき、プログラムのどこからでも参照できるようにしています。   

`var console_label;`


####(補足説明)   ` listener.clone()　`について  
` cc.eventManager.addListener( ** listener.clone() ,this); `  
イベントリスナーは１度しか追加することができません。イベントリスナーに登録フラグを設定し、フラグがすでに設定されている場合には、再度イベントリスナを登録できない仕組みになっています。  
そこで、clone（） を用いてリスナーを複製し、各タイルに独自のリスナを持たせています。  


####　まとめ
1. 各タイルは、タッチまたはクリックアクションを検出し、タイルの内側または外部かを判断する2\. タッチ／クリックによるタイルの相対座標を取得する
2. これらの座標がタイルの内側にあるかどうかを参照する
3. もしクリックまたは、タッチされていれば、タイルがクリックされたことを伝えることができる

[]()
