# command_strage
このリポジトリは自作したコマンドを置いておくためのものである。
# f_cコマンド(frequency_comparisonコマンド)
![test](https://github.com/nanano35/command_strage/actions/workflows/test.yml/badge.svg)

簡易的に文章中に最も多く含まれると思われるアルファベット'e'と最も少なくなると思われるアルファベット'z'を比較するコマンド。渡されたテキストにおいて、アルファベットの"e"は"z"の何倍存在するかを表示する。
## 使用例
1. 実行例
```
$ cat sample_text.txt | ./f_c  
4.62
```  
2. エラー例
```
$ echo eeEip | ./f_c  
error: 'z' or 'Z' was not found in input  
```
## 用途例
- 1.簡易的なアルファベット分布の調査。  
  2.誤字・文字化けや想定外のデータの混入がないかの簡易的なチェック。
## インストール方法
- 1. このリポジトリから'f_c'のコードをコピーする。  
  2. 自分のワーキングディレクトリに'f_c'というファイルを作成し、コピーしたコードを貼り付ける。  
  3. 作成したファイルに実行権限を付与する。  
    ```bash  
    chmod +x f_c  
    ```
## 必要なソフトウェア
- Python
  - テスト済みバージョン: 3.10~3.14
## テスト環境
- Ubuntu 24.04 LTS
## 著作権とLICENSE
- このソフトウェアパッケージは、3条項BSDライセンスの下、再頒布および使用が許可されます。
- © 2026 Yoshiaki Iwasawa
### 使用例で使用したsample_text.txtの中身
The small café on the corner serves amazing espresso and warm croissants every morning. Yesterday, a breezy afternoon arrived, bringing a dozen hungry customers seeking shelter from the sudden drizzle. While jazz music played softly in the background, everyone enjoyed their cozy seats and watched the rain fall outside.
- 上記のsample_text.txtはGoogle Geminiにより作成。 
