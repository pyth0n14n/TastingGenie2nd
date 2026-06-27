# ききさけ帖

「ききさけ帖」は、日本酒の情報と利き酒師の評価軸に沿ったテイスティング記録を、端末内で管理する Android アプリです。
2018 年に開発した「利酒魔人」から仕様を抽出し、現在の Android アプリとして再構成しています。

[ききさけ帖 紹介サイト](https://pyth0n14n.github.io/TastingGenie2nd-site/)もご覧ください。

## スナップショットの状態

このリポジトリは、クローズドテスト実施前時点の開発スナップショットです。

- バージョン: `0.1.1`
- `minSdk`: 26
- `targetSdk` / `compileSdk`: 36

## 主要機能

- 日本酒の登録・編集・削除、検索、並べ替え、ピン留め
- 同一銘柄に対する複数のテイスティングレビューと料理相性レビュー
- 外観・香り・味わい・総合評価などの記録
- 画像の選択・撮影・閲覧
- オンボーディング、用語集、入力ガイド、ヘルプ表示
- ZIP 形式でのローカルバックアップと復元

## 技術構成

- Kotlin / Jetpack Compose / Material Design 3
- ViewModel + StateFlow
- Repository pattern
- Room / DataStore
- Hilt
- Kotlin Serialization / Coil

## 開発環境

- JDK 17
- Android Studio
- Android SDK 36

Android Studio でプロジェクトを開き、SDK のパスを `local.properties` に設定してください。

## ビルドと検証

ローカル開発では、フォーマット、静的解析、ユニットテスト、Debug ビルドをまとめて実行します。

```shell
./gradlew localFix
```

CI / Pull Request と同じゲートは次のコマンドで確認できます。

```shell
./gradlew ciCheck
```

Instrumentation test は、エミュレータまたは実機を接続して実行します。

```shell
./gradlew connectedDebugAndroidTest
```

## ドキュメント

- [仕様概要](docs/spec/overview.md)
- [機能仕様](docs/spec/)
- [QA ガイドライン](docs/spec/qa.md)
- [内部・クローズドテストチェックリスト](<docs/test/Inner-closed test checklist.md>)
- [開発ワークフロー](AGENTS.md)

機能の正式な仕様は `docs/spec/` を参照してください。

## License

[MIT License](LICENSE)
