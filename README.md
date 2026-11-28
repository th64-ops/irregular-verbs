# 不規則動詞 101（中2英語）

プリント「動詞の不規則変化」1〜101 を覚えるためのスマホ用アプリです。

## できること
- 一覧：意味・原形・過去形・過去分詞を「かくす」→ タップで1つずつ確認（赤シート代わり）
- カード：原形（または意味）を見て、過去形・過去分詞を言ってからタップでめくる
- テスト：入力して答える／4択。続けて2回正解すると「苦手」から外れる
- 苦手：まちがえた動詞だけをテスト・カード
- 範囲（1〜25 など、番号指定）と変化のかたち（AAA・ABB・ABC・ABA）でしぼりこみ
- 🔊 読み上げ、オフラインで使える、記録は端末の中だけに保存

## GitHub Pages で公開する手順
1. GitHub で新しいリポジトリを作る（例：irregular-verbs、Public）
2. 「Add file」→「Upload files」で、このフォルダのファイルを全部アップロード → Commit
3. 「Settings」→「Pages」→ Source を「Deploy from a branch」、Branch を「main」「/(root)」→ Save
4. 1〜2分後に https://<ユーザー名>.github.io/irregular-verbs/ で開けます
5. PCでそのURLを開き、下の「QR・設定」タブに出るQRコードをスマホのカメラで読み取る
6. スマホで「ホーム画面に追加」

## 中身を直したとき
- data.js を直してアップロードし、sw.js の `irrverb101-v1` を `v2` などに上げると、スマホ側も新しい版に入れ替わります

## 注意
- プリントの誤記2か所を修正：29 forgottten → forgotten、53 meat → meant
- 入力テストでは別のつづりも正解にしています（burned／smelled、get の過去分詞 got、show・sew の過去分詞 showed・sewed など）
- QRコード作成ライブラリ：qrcode-generator（Kazuhiko Arase、MIT License）
