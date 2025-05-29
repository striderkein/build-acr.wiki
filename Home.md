# PowerShell スクリプトのダメさ加減について

UTF-8, CRLF でよいとの情報を信じてその通り書いていたら、どうやっても下記エラーが解消できなかった。
![image](https://github.com/user-attachments/assets/9ae588af-3a82-477c-8b75-517b4b19df5a)

→ 日本語文字列が存在すると勝手に Shift_JIS だと解釈する模様  
→ PowerShell 5.1 だからかもしれないが、とにかくストレスフル  
→ 結局、UTF-8 BOM, CRLF かつ日本語文字列排除してようやくエラーが解消できた。  

やっぱりなるべく PowerShell は使いたくないと改めて思ったのだった。