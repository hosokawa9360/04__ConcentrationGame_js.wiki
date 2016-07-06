# Sprite クラスを拡張する

タッチやクリックに反応するSpriteクラス

`var MemoryTile = cc.Sprite.extend({  `
`ctor:function() {`  
`this._super();`  
`this.initWithFile(res.cover_png);`  
//イベントマネージャにイベントリスナーを追加     `cc.eventManager.addListener(listener.clone(),this);`  
//addListener メソッドで使用した変数に合わせてlistenerを定義している  ** ※補足説明参照 **  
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

   `var location = target.convertToNodeSpace(touch.getLocation());`  
//touch.getLocation() タッチまたはクリック時のゲーム内の座標を取得することができる  

   //convertToNodeSpace タイル地震からの相対座標に変換する これにより、タイルを基準とした座標となる  

   `var targetSize = target.getContentSize();`     
//target.getContentSize ターゲットの幅と高さを返す この場合はタイル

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


####(補足説明)   ` listener.clone()　` について  
` cc.eventManager.addListener( ** listener.clone() ,this); `  
イベントリスナーは１度しか追加することができません。イベントリスナーに登録フラグを設定し、フラグがすでに設定されている場合には、再度イベントリスナを登録できない仕組みになっています。  
そこで、clone（） を用いてリスナーを複製し、各タイルに独自のリスナを持たせています。  


####　まとめ
1. 各タイルは、タッチまたはクリックアクションを検出し、タイルの内側または外部かを判断する　　
2. タッチ・クリックによるタイルの相対座標を取得する
3. これらの座標がタイルの内側にあるかどうかを参照する
4. もしクリックまたは、タッチされていれば、タイルがクリックされたことを伝えることができる


`//app.js`
`var gameScene = cc.Scene.extend({`
    `onEnter: function() {`
        `this._super();`
         `var backgroundLayer = new cc.LayerColor(new cc.Color(140, 200, 140, 128));`
        `this.addChild(backgroundLayer);`

        `gameLayer = new game();`
        `this.addChild(gameLayer);`
    `}`
`});`

`var console_label;`
`var game = cc.Layer.extend({`
    `ctor: function() {`
        `this._super();`

        `var gradient = cc.LayerGradient.create(cc.color(0, 0, 0, 255), cc.color(0x46, 0x82, 0xB4, 255));`
        `this.addChild(gradient);`

        `for (i = 0; i < 16; i++) {`
            `//var tile = cc.Sprite.create(res.cover_png);`
            `var tile = new MemoryTile();`
            `this.addChild(tile, 0);`
            `//タイルを格子状に配置する計算式`
            `tile.setPosition(49 + i % 4 * 74, 400 - Math.floor(i / 4) * 74);`
        `}`
        `var size = cc.director.getWinSize();`
        `console_label = cc.LabelTTF.create("Concentration Game", "Arial", 26);`
        `console_label.setPosition(size.width / 2, size.height / 6);`
        `this.addChild(console_label, 1);`

        `return true;`
    `},`
`});`

`//Spriteクラスを拡張して実装してみた`
`var MemoryTile = cc.Sprite.extend({`
    `ctor:function() {`
        `this._super();`
        `this.initWithFile(res.cover_png);`
        `//イベントマネージャにイベントリスナーを追加`
        `cc.eventManager.addListener(listener.clone(),this);`
    `},`
`});`

`//listnerの宣言`
`var listener = cc.EventListener.create({`
    `event: cc.EventListener.TOUCH_ONE_BY_ONE,`
    `swallowTouches: true,`
    `onTouchBegan: function (touch, event) {`
      `var target = event.getCurrentTarget();`
      `var location = target.convertToNodeSpace(touch.getLocation());`
      `var targetSize = target.getContentSize();`
      `var targetRectangle = cc.rect(0, 0, targetSize.width, targetSize.height);`

      `if (cc.rectContainsPoint(targetRectangle, location)) {`
          `console.log("I piced a tile!!");`
          `console_label.setString("I piced a tile!!");`
          `// 一秒後に消える`
       `setTimeout(function() {`
           `console_label.setString("");`
       `}, 1500);`

      `}`
    `}`
`});`
