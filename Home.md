# PowerShell スクリプトのダメさ加減について

UTF-8, CRLF でよいとの情報を信じてその通り書いていたら、どうやっても下記エラーが解消できなかった。
![image](https://github.com/user-attachments/assets/9ae588af-3a82-477c-8b75-517b4b19df5a)

→ 日本語文字列が存在すると勝手に Shift_JIS だと解釈する模様（参考: <a href="https://learn.microsoft.com/ja-jp/powershell/scripting/dev-cross-plat/vscode/understanding-file-encoding?view=powershell-7.5&viewFallbackFrom=powershell-7.2">[VS Code と PowerShell でのファイルのエンコードの概要 - PowerShell | Microsoft Learn](https://learn.microsoft.com/ja-jp/powershell/scripting/dev-cross-plat/vscode/understanding-file-encoding?view=powershell-7.5&viewFallbackFrom=powershell-7.2)</a>）  
→ PowerShell 5.1 だからかもしれないが、とにかくストレスフル  
→ 日本語文字列を問題なく使用するためには UTF-8 BOM にしなければならないようだ  
→ それだけは絶対にしたくないので日本語文字列をすべて排除した
→ UTF-8, CRLF でようやくエラーが解消できた。  

やっぱり決して PowerShell は使いたくないと改めて思ったのだった。