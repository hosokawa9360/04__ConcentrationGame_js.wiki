### ○タイルをシャッフルする
  /外部変数  
  var console_label;
  var gameArray = [0, 0, 1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7];
  var pickedTiles = [];  
  `var screText; `  
  `var moves=0;  `

  //配列をシャッフルする関数  

      var shuffle = function(v) {  
    for(var j, x, i = v.length; i; j = parseInt(Math.random() * i),x = v[--i], v[i] = v[j], v[j] = x);    
    return v;  
    };     

  ##### for文の処理
  -  変数 j x を定義
  -  i = v.length
  -  i を　配列の要素の数で初期化
  -  -
  継続条件：iが真（i>0のとき）    増分（実行）：
j = parsInt(Math.random() * i)  
x = v[--i]  
v[i] = v[j]
v[j] = x  

※Math.random()は0.0以上1.0未満までのランダムな浮動小数点を生成する
※parsIntは整数化する関数。実数の端数を切り捨てる関数でMath.floor関数とほぼ同じ  

var gameScene = cc.Scene.extend({  
    onEnter:function () {  

      var backgroundLayer = new cc.LayerColor(new cc.Color(140, 200, 140, 128));  
        this.addChild(backgroundLayer);  

      **  gameArray = shuffle(gameArray);  **
   //ここでshuffleを利用する
        this._super();
        gameLayer = new game();
        gameLayer.init();

### スコアを追加する　　  

var game = cc.Layer.extend({  
    init:function () {  
        this._super();  
        var gradient = cc.LayerGradient.create(cc.color(0,0,0,255), cc.color(0x46,0x82,0xB4,255));  
        this.addChild(gradient);    

  **      scoreText = cc.LabelTTF.create("Moves:0","Arial","32",cc.TEXT_ALIGNMENT_CENTER);  **  
**        this.addChild(scoreText);  　**  
  **      scoreText.setPosition(90,50);　**  

//ゲームに得点テキストを追加するには、ラベルが必要です。
//ここでは、Moves:0　のテキストを含むピクセルのArialフォントで描画された
//scoreTextというラベルを作成します

######　最後に、タイルが一致したら、移動回数を増やし、scoreTextの文字をSetStringメソッドで更新します


function checkTiles(){
**  `  moves++; ` **
**  ` scoreText.setString("Moves: "+moves); ` **
    var pause = setTimeout(function(){
        if(pickedTiles[0].pictureValue!=pickedTiles[1].pictureValue){
            pickedTiles[0].initWithFile(res.cover_png);
            pickedTile
