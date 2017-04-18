先簡單地瞭解下什麽是 webpack ， 對於我的理解 webpack 就是一個整合器
將一推很多的Js 和 Css 整合一個 bundle.js & bundle.css.
想要更瞭解的話，可以 看下官方 & 這個文章（個人覺得不錯）：
https://webpack.github.io/
http://blog.andrewray.me/webpack-when-to-use-and-why/
but 更簡單來説明的話就看這個圖片就懂了

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492533393778_undefined?fit=max&w=882)

簡單吧！

ok，然後挺起來好像不錯哦？怎樣用呢？

首先你需要在你的電腦安裝 Node Js 
然後選擇你要的 Folder 再打開 CMD （快捷鍵: WIN + R 輸入 cmd）
打開后，再輸入下面的 command 來安裝
* cd [copy & paste 你的 Folder 的 URL]
* npm install webpack --save-dev

所以你就會看到你的 Folder 裏面建立了一個叫做 node_modules 的 Folder 

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492534073356_undefined?fit=max&w=882)

然後建立一個 index.html

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492541520029_undefined?fit=max&w=882)

一個 index.js 

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492541611599_undefined?fit=max&w=882)

然後在你的 CMD 打 
webpack index.js

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492534876058_undefined?fit=max&w=882)

webpack 就會在你的 Folder 建立一個叫做 bundle.js 的 file 

這個時候你就可以 run 你的 index.html 
然後打開 Developer Tool (F12 / Inspect Element) 查看 Console 的 tab 就會看到下面這個

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492535001750_undefined?fit=max&w=882)

噹噹~ 簡單的 bundle.js 就完成啦！

接下來，如果我們有一個 folder 裏面有很多的 js files 又該怎麽做呢？

首先我們建立一個 Folder - assets 裏面我們可以建立好幾個 js files 

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492536836494_undefined?fit=max&w=882)

然後你還需要update index.js
console.log('welcome to webpack');
var requireTest = require.context('./assets', true, /\.js$/);
requireTest.keys().forEach(requireTest);

這裏的 './assets' 其實就是你的 folder 的 path，可以隨意跟著你的 folder 的命名來修改。

然後基本上就完成了，我們再回到 CMD 這邊 run 多一次

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492536974759_undefined?fit=max&w=882)

然後 refresh 我們的 index.html 去 Console 查看下，就會看到下面的 logs

![](https://hackpad-attachments.imgix.net/infet.hackpad.com_ntYEGQVYD5v_p.726361_1492537060338_undefined?fit=max&w=882)

結果都 load 進來了。
本來我們可能需要在 Index.html 那邊寫每一個 但是在這邊通過 webpack 
我們衹需要這樣就可以把所有的 js files load 進來了！超棒的！
 
更多詳細更深入的内容可以到官方去查看 Get Started 或是 Document 。

https://webpack.js.org/guides/get-started/

https://webpack.js.org/configuration/

參考：

https://www.sitepoint.com/beginners-guide-to-webpack-2-and-module-bundling/
https://webpack.js.org


