# GDScript（ Windows ）
[[GDScript（for Godot 4.8）基本文法](https://github.com/mubirou/HelloWorld/blob/master/languages/GDScript/GDScript_reference.md)]  

## GDScript について

* [Godot Engine](https://godotengine.org/) で使われるスクリプト言語
* [Python](https://github.com/mubirou/HelloWorld/blob/master/languages/Python/Python_reference.md#python-%E5%9F%BA%E7%A4%8E%E6%96%87%E6%B3%95) に似た構文を採用してはいるが全く別物のプログラミング言語
* Godot 3.0（2018年リリース）から [C#](https://github.com/mubirou/HelloWorld/blob/master/languages/C%23Godot/C%23Godot_win.md#c-with-godot-windows-) も利用可能。4.x でも C# は利用できるが [.NET](https://learn.microsoft.com/ja-jp/dotnet/core/introduction) 対応の Godot が必要。C# はWeb書き出しは非対応。

## Hello,world!

1. https://godotengine.org/download/windows から [Godot Engine 4.8]をダウンロードして[すべて展開]

1. 展開されたフォルダ内の Godot_v4.8-stable_win64.exe を起動

1. [新規プロジェクトを作成]を選択. 以下を設定し[作成]
    * プロジェクト名：20261218_01（任意）
    * プロジェクトパス：〇〇/20261218-01（任意）
    * レンダラー：互換性

1. [シーン]タブから[3D シーン]を選択. 名前を[Node3D]→[Main]に変更

1. [シーン]-[シーンを保存]で"Main.tscn"を[保存]  
（[ファイルシステム]タブ内に"Main.tscn"が生成されます）

1. 再生ボタン[▶]を押すと「メインシーンが定義されていません。選択しますか？」というダイアログが表示されるので[現在のものを選択]を選択

1. [Main]タブ（または[ファイルシステム]-[Main.tscn]）を選択し、[シーン]タブ-[Main]→[右クリック]-[スクリプトをアタッチ...]を選択。[ノードにスクリプトをアタッチする]ダイアログで[作成]を選択すると"main.gd"が生成される

1. コードの変更（[外部エディタ](https://bit.ly/3Ac3vdR)を使用することも可能）

```gdscript
# res://main.gd
extends Node3D

func _ready() -> void:
	print("Hello, world!")
```

9. 再生ボタン[▶]を押すと…  
```
Hello,world!
```
と表示されたら成功！

[[C# 版](https://github.com/mubirou/HelloWorld/blob/master/languages/C%23Godot/C%23Godot_win.md#c-with-godot-windows-)]  
参考：[Qiita](https://qiita.com/2dgames_jp/items/2f8e3690260af7946aed)  
実行環境：Windows 11、Godot Engine 4.8  
作成者：MUBIROU  
作成日：2022年02月11日  
更新日：2026年12月18日 Godot 4.8 対応  