# WPF 2つのコントロール間でドラッグアンドドロップ

2 つの ListView の間で、項目をドラッグアンドドロップで移すサンプルです。
ListView の項目に `DragDropManager.DragSource`、ListView に `DragDropManager.DropTarget` を設定し、同じチャンネル (`ChannelA`) で結びつけます。
ドロップされたときに、ドラッグ元のコレクションから項目を削除して、ドロップ先のコレクションに追加します。

詳しい解説は、KB 記事「[WPF 2つのコントロール間でドラッグアンドドロップ](https://kb.jp.infragistics.com/?p=1390)」を参照してください。

## ポイント

- [MainWindow.xaml](KB1390_DragDropSample_TwoControls/MainWindow.xaml): 項目の `DragSource` と、ListView の `DropTarget` を宣言しています。
- [MainWindow.xaml.cs](KB1390_DragDropSample_TwoControls/MainWindow.xaml.cs): `Drop` イベントのハンドラーで、項目を 1 つのコレクションから、もう 1 つのコレクションに移しています。
- [TaskViewModel.cs](KB1390_DragDropSample_TwoControls/ViewModels/TaskViewModel.cs): 2 つの ListView にバインドするコレクションを持つ ViewModel です。

## 実行方法

Visual Studio でソリューション `KB1390_DragDropSample_TwoControls.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.DragDrop.v19.1`, `InfragisticsWPF4.v19.1`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
