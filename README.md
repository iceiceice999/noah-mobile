# Noah Mobile

[Noah](https://avoado.si/noah) のiPhone版とAndroid版のソースコードです。

| アプリ | 主な機能 | 開発資料 |
| --- | --- | --- |
| Noah - Agentと暮らしの道具（iPhone） | Agentを探して保存する、端末内のツールを使う、Eveに相談する、参加型計算 | [iOSのビルドとテスト](toolkits/noah-ios/README.md) · [プライバシー](toolkits/noah-ios/PRIVACY.md) |
| Nöah 計算共有（Android） | 端末をNoahの参加型計算に提供する、共有状態と成果を確認する | [Androidのビルドとテスト](toolkits/noah-shared-android/README.md) · [Pixel実機試験](docs/noah/compute-pool-android-results.md) |

iOSはiOS 17以降で動作します。macOSにXcode 26とXcodeGenを用意し、`toolkits/noah-ios` で `bash prepare.sh` を実行するとXcodeプロジェクトが生成されます。

AndroidはAndroid 11以降向けで、Android 16（API 36）を対象にビルドします。試験用APKとGoogle Play用AABの作成・署名は [Androidの手順](toolkits/noah-shared-android/README.md) を参照してください。

ネットワークを使う機能は既存のNoahサービス（`avoado.si`）に接続します。
