# PowerShell スクリプトのダメさ加減について

UTF-8, CRLF でよいとの情報を信じてその通り書いていたら、どうやっても下記エラーが解消できなかった。
![image](https://github.com/user-attachments/assets/9ae588af-3a82-477c-8b75-517b4b19df5a)

→ 日本語文字列が存在すると勝手に Shift_JIS だと解釈する模様（参考: <a href="https://tech.sparrow-tune.work/post/dev/powershell/%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%82%92%E5%90%AB%E3%82%80%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%A7%E7%B5%82%E7%AB%AF%E8%A8%98%E5%8F%B7%E3%81%8C%E3%81%82%E3%82%8A%E3%81%BE%E3%81%9B%E3%82%93%E3%81%A8%E3%81%84%E3%81%86%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%8C%E5%87%BA%E3%82%8B/">[【PowerShell】"日本語を含むスクリプトで「終端記号がありません」というエラーが出る" - ](https://tech.sparrow-tune.work/post/dev/powershell/%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%82%92%E5%90%AB%E3%82%80%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%A7%E7%B5%82%E7%AB%AF%E8%A8%98%E5%8F%B7%E3%81%8C%E3%81%82%E3%82%8A%E3%81%BE%E3%81%9B%E3%82%93%E3%81%A8%E3%81%84%E3%81%86%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%8C%E5%87%BA%E3%82%8B/)</a>）  
→ PowerShell 5.1 だからかもしれないが、とにかくストレスフル  
→ 日本語文字列を問題なく使用するためには UTF-8 BOM にしなければならないようだ  
→ それだけは絶対にしたくないので日本語文字列をすべて排除した
→ UTF-8, CRLF でようやくエラーが解消できた。  

やっぱり決して PowerShell は使いたくないと改めて思ったのだった。