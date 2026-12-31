# Noah Mobile

[Noah](https://avoado.si/noah) のiPhone版とAndroid版のソースコードです。

| アプリ | 主な機能 | 開発資料 |
| --- | --- | --- |
| Noah - Agentと暮らしの道具（iPhone） | Agentを探して保存する、端末内のツールを使う、Eveに相談する、参加型計算 | [iOSのビルドとテスト](toolkits/noah-ios/README.md) · [プライバシー](toolkits/noah-ios/PRIVACY.md) |
| Nöah 計算共有（Android） | 端末をNoahの参加型計算に提供する、共有状態と成果を確認する | [Androidのビルドとテスト](toolkits/noah-shared-android/README.md) · [Pixel実機試験](docs/noah/compute-pool-android-results.md) |

iOSはiOS 17以降で動作します。macOSにXcode 26とXcodeGenを用意し、`toolkits/noah-ios` で `bash prepare.sh` を実行するとXcodeプロジェクトが生成されます。

AndroidはAndroid 11以降向けです。JDK 17、Android SDK Platform 35、Build Tools 35.0.0、Node.js、zipを用意し、リポジトリのルートから `bash toolkits/noah-shared-android/build.sh /tmp/Noah-Participant-unsigned.apk` を実行します。既存の `--play` オプションもAPKを生成します。Google Play申請用の署名付きAABと現行のtarget API対応は別途必要です。

ネットワークを使う機能は既存のNoahサービス（`avoado.si`）に接続します。
