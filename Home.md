# 本アプリケーションについて

テキストのデータをExcelのシートに延々と貼り付けるような単調でしんどい作業は無いでしょうか。

一時間程度の作業が一回きりであれば、致し方ないと諦めるかもしれません。
でも、意外と定例作業になったりします。

こんな問題をなんとかしたいと思ってコードを書いてみました。

NotenKeeは、テキストファイルのデータをExcelのシートに貼り付ける機能を提供するライブラリです。

現在は、CSVファイルのデータが入力データとして利用できます。

データを貼り付けるExcelファイルは、罫線や書式などを設定したテンプレートとして作成しておく必要があります。
また、Excelのシートへデータを貼り付けるためのマッピング情報を定義するファイルを使用します。

マッピング情報の定義は、XML形式で定義します。

マッピング情報として、単票形式や表形式の貼り付け位置の定義が可能です。

キーとなるデータを指定することでシートやブックを切り替えるタイミングを指定することができます。
また、貼り付けるデータの書式(日付、時刻や数値)が可能です。

# 開発環境・動作確認について
IDEとしてVisual Studio 2019を使用してます。

プログラム言語はC#を使用しています。

動作確認は、Windows 10で行っています。
アプリケーションの実行には、.NetFrameworkが必要です。

テストフレームワークとして、MS-Testを使用しています。
Microsoft 365のExcelを使用して作成されたBookの内容を確認しています。

# NotenKeeプロジェクトの入手

Githubから本プロジェクトをダウンロードしてください。
Visual Studioで当プロジェクトを開いてください。

本プロジェクトでは、下記のライブラリを使用しています。
* ClosedXML
* CsvHelper
* coverlet.collector

Visual Studioを使用している場合、NuGetパッケージマネージャーのパッケージマネージャーコンソールより、ライブラリを取得してください。
コマンドは下記のとおりです。
```
PM> Install-Package ClosedXML 
PM> Install-Package System.Text.Encoding.CodePages 
PM> Install-Package CsvHelper
```
エラーが無いことを確認して、プロジェクトをビルドしてください。

## NotenKeeの利用について

Visual Studioで新規のプロジェクトを作成してください。
今回は、NotenKeeDemoとしています。

ソリューションエクスプローラの[依存関係]で[プロジェクトの参照の追加...]を選択してください。

[参照]でNoTenKee.dllを参照設定してください。

[依存関係]-[アセンブリ]-[NoTenKee]となっていることを確認してください。

NotenKeeDemoプロジェクトのProgram.csを下記のように記述します。

```C#

using System;
using NoTenKee;             // NotenKeeの参照設定

namespace NotenKeeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
            NotenKee ntk = new NotenKee();      // NotenKeeのオブジェクト生成
            string[] param = {
                @"C:\workspace\NoTenKee\xml\NoTenkee_environment.xml",  // ①環境設定ファイル
                @"C:\workspace\NoTenKee\xml\Excel_Report_N1.xml",       // ②帳票定義ファイル
                @"C:\workspace\NoTenKee\input\testData.csv",            // ③入力データ
                @"C:\workspace\NoTenKee\output\NotenKeeDemo" };         // ④Exce出力先パス
            ntk.Execute(param);                 // NotenKeeでExcelの生成
        }
    }
}

```
# 実行時のパラメタについて

NotenKeeのExecuteメソッドの引数に指定する値について説明します。

## ①環境設定ファイル

## ②帳票定義ファイル

## ③入力データ

## ④Exce出力先パス
