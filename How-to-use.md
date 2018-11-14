# 内容
VSCodeで競プロするのに使っている。main.cppとかのほうは自由に各自使いやすいように書き換えてしまえばOK。
コンパイル用のタスク、及びデバッグの際の設定ファイルがすでに書いてあるのですぐ使えます。

# 使い方
Ctrl+Shift+Bでタスクを起動する。A,B,Cのタスクがでるが、自分がコンパイルしたいmain.cppのあるディレクトリ名と一致するものを選ぶ。

無事コンパイルできたらF5でデバッグ開始。ブレークポイントとかもちゃんと止まる。横のデバッグの画面でウォッチ式とかで変数の中身も見ることができる。

rootにあるinput.txtが入力ファイル、output.txtが出力ファイルになっているのでサンプルはinput.txtに書き込んでおけば自動で入力してくれる。（実態はただのリダイレクト）

# 動作環境
OS:Ubuntu 18.04 LTS
Visual Studio Code 1.28.1

Windows 10
Visual Studio Code 1.28.1
Windowsで使う場合はlanch.jsonのところに「"miDebuggerPath": "C:\\MinGW\\bin\\gdb.exe",」などとgdbのパスを追加すれば動く。