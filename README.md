# Orca 導入手順と入門ハンズオン

コーディングエージェントを並列で動かすアプリ「[Orca](https://github.com/stablyai/orca)」を、Windows 11 Home に導入して使い方を学ぶための資料です。Claude Code（Claude Pro）と Codex（ChatGPT Free）を使います。

個人が学習用に作った非公式の資料です。Stably AI、Anthropic、OpenAI とは関係ありません。

## 読む順番

1. **[導入手順](orca-install/orca-install.html)**：専用の Windows ユーザーを作り、Claude Code と Orca を入れて連携を確認する（約 1 時間）
2. **[入門ハンズオン](orca-handson/orca-handson.html)**：練習用の TODO アプリを題材に、Orca ならではの機能を体験する（2 日間の日程。作業の目安は必修 約 3 時間 40 分、選択 約 1 時間 45 分）

GitHub の画面では、HTML はソースコードとして表示されます。このページの **Code → Download ZIP** でダウンロードし、展開した HTML を Edge や Chrome で開いてください。外部のファイルは読み込まないので、オフラインでも読めます。

チェックや完了の記録は、開いたブラウザの中だけに保存されます。どこにも送信されません。

## 注意

- 内容は 2026 年 12 月時点のものです。画面や手順は、アプリの更新で変わることがあります。
- コマンドは、内容を確かめてから、ご自身の判断で実行してください。
- 間違いなどを連絡するときは、パスワード、API キー、メールアドレス、ユーザー名の写った画面を載せないでください。

## ライセンス

- この資料の文章と図は、[クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)で公開しています。全文は [LICENSE](LICENSE) にあります。
- サンプルコードは、[MIT License](LICENSE-CODE) で公開しています。対象は、2 つの HTML の「コードとコマンドの欄」にあるもの（TODO アプリ、`orca.yaml`、PowerShell のコマンドなど）です。エージェントに送るプロンプトは、文章として CC BY 4.0 の対象です。
- 文章や図の転載や改変をするときは、資料名「Orca 導入手順と入門ハンズオン」、このリポジトリの URL、CC BY 4.0 であることを示し、変更した場合はその旨を書いてください。
- 次のものは、どちらのライセンスの対象でもありません。`orca-handson/orca-handson.html` には、図を描くためのライブラリ Mermaid（MIT License）を埋め込んでいます。詳しくは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) をご覧ください。
- 画面の画像に写っている他社のアプリの画面、製品名、ロゴも対象外で、権利は各社にあります。
