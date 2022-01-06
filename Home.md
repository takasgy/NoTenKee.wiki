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

# NotenKeeのライセンスについて

本ソフトウェアは、「MIT License」に基づいて公開しています。
誰でも無償で無制限にご利用いただけます。
本開発プロジェクトは、ソフトウェアに関してなんら責任を負いませんのでご了承ください。
バグ等の報告は大歓迎です。
ライセンスの詳細は、コードに添付しているライセンスファイルをご確認ください。

# NotenKeeを使用する場合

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
                @"C:\workspace\NoTenKee\xml\NoTenkee_environment.xml",  // (1)環境設定ファイル
                @"C:\workspace\NoTenKee\xml\Excel_Report_N1.xml",       // (2)帳票定義ファイル
                @"C:\workspace\NoTenKee\input\testData.csv",            // (3)入力データ
                @"C:\workspace\NoTenKee\output\NotenKeeDemo" };         // (4)Exce出力先パス
            ntk.Execute(param);                 // NotenKeeでExcelの生成
        }
    }
}

```
# 実行時のパラメタについて

NotenKeeのExecuteメソッドの引数に指定する値について説明します。

## (1) 環境設定ファイル
システムが動作する環境を定義したファイルです。
記述例は下記のとおりです。

```XML
<?xml version="1.0" encoding="UTF-8"?>
<env>
	<path>
		<template_path>C:\\NoTenKee\\template</template_path>
		<temporary_path>C:\\NoTenKee\\temporary</temporary_path>
	</path>
</env>
```

環境設定ファイルで使用するタグは下記のとおりです。
* env
環境設定を記載するタグです。

* path
環境設定にまつわるフォルダ、ファイルのパスを指定するタグです。

* template_path
帳票の書式を格納するテンプレートファイルのパスを指定します。

* temporary_path
帳票データを作成する際に使用する、一時的なデータ格納フォルダを指定します。

## (2) 帳票定義ファイル
帳票の出力形式やテンプレートファイルと入力データの出力位置の関連付けなどを指定します。
詳細については、別途記載します。

## (3) 入力データ
帳票に出力するデータが可能されたファイルとファイルを格納しているパスを指定します。
入力データは、CSV形式のファイル(以降、CSVファイル)とします。
CSVファイルの文字コード、ヘッダの有無やデリミタ、クォートについては、帳票定義ファイルで指定します。

## (4) Exce出力先パス
帳票データが格納されたExcelのBook形式ファイルの格納先を指定します。
