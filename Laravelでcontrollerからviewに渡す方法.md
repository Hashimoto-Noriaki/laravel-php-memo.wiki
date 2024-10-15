2022年05月01日投稿

# はじめに
Laravel９でcontrollerからviewに変数を渡せたので共有します。

# withを使う
変数を渡す時にまず***compact***を使いました。

⚫︎ルーティング
```web.php
Route::get('/test', [App\Http\Controllers\TaskController::class, 'test']);
```
⚫︎view
```home\index.blade.php
<html>
<body>
     <h1>{{$programming}}</h1>
</body>
</html>
```
⚫︎controller
```taskcontroller.php
 public function test(){
        $programming = 'Laravel学習';
        return view('home.index')->with('programming',$programming); 
    }
```

![スクリーンショット 2022-05-01 19.13.44.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/44a5d377-0cbd-4d83-3ed0-0bcaa5473da1.png)


# compactを使う
ルーティングとviewは同じでcontrollerの部分だけ変わります。
⚫︎controller
```taskcontroller.php
public function test(){
        $programming = 'Laravel学習';
        return view('home.index',compact('programming'));
    }
```
上と同じ出力結果です。


# 複数の値を送信
上は1つの値のみでしたが、複数の値を渡し方を書いていきます。

### with

⚫︎ルーティング
上と変わらないのですが念のため記述します。
```web.php
Route::get('/test', [App\Http\Controllers\TaskController::class, 'test']);
```

⚫︎view
```home\index.blade.php
<html>
<body>
     <h1>{{$programming_1}}</h1>
     <h1>{{$programming_2}}</h1>
     <h1>{{$programming_3}}</h1>
</body>
</html>
```


⚫︎Controller

```taskcontroller.php
 public function test(){
        $programming_1 = 'Laravel学習';
        $programming_2 = 'Rails学習';
        $programming_3 = 'React学習';
        return view('home.index')->with([
            "programming_1" => $programming_1,
            "programming_2" => $programming_2,
            "programming_3" => $programming_3,
        ]);
    }
```

![スクリーンショット 2022-05-01 19.45.00.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/70238c9f-df69-de8d-d375-53d2396c2496.png)


### compact
compactでもみていきます。

```TaskController.php
public function test(){
         $programming_1 = 'Laravel学習';
         $programming_2 = 'Rails学習';
         $programming_3 = 'React学習';
         
        return view('home.index',compact('programming_1','programming_2','programming_3'));     
    }
```
ルーティングとviewは同じで出力結果も同じです。


# 配列の値を送信
withを使って配列で複数の値を渡す時は連想配列で渡します。
上の複数の値をwithで渡すのと同じです。

compactを使った方法を記述します。

```TaskController.php

public function test()
{
       $programming_array = ['Laravel学習','Rails学習','React学習'];
        return view('home.index',compact('programming_array'));  
         }
```

```index.blade.php
<html>
<body>
     <h1>{{$programming_array[0]}}</h1> 
     <h1>{{$programming_array[1]}}</h1> 
     <h1>{{$programming_array[2]}}</h1> 
</body>
</html>
```

![スクリーンショット 2022-05-01 20.32.29.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/981589d0-0d92-ec4c-e07c-b8852b12d6cc.png)


# 最後に
postデータの送信やeloquentで取得したデータベースの値の送信などあるみたいですが、
この記事ではやらないので下の参考資料をみてください。



# 資料
https://qiita.com/ryo2132/items/63ced19601b3fa30e6de

https://pgmemo.tokyo/data/archives/1279.html
