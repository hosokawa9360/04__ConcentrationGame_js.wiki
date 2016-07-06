## ○背景にグラデーションを表示する

`var gradient = cc.LayerGradient.create(cc.color(0,0,0,255),cc.color(0x46,0x82,0xB4,255));`
`this.addChild(gradient);  `

**○グラデーションの開始と終了の色をRGBA(red,green,blue,alpha)の形式で指定します**
  
cc.Colorは10進数(０から255)と16進数（0x00から0xFF）で指定することできます。  
上記の例では、黒から青にグラデーションされた背景が表示される   

[Sprite クラスを拡張する](extend_Sprite.md)
