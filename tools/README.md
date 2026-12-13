# AtCoderの問題をInboxに登録する

Python 3.11以降を使います。ローカルソースの照合には、`atc source` を備えたatc-rsがPATH上に必要です。

```sh
python3 tools/note.py add 'https://atcoder.jp/contests/abc484/tasks/abc484_a'
python3 tools/note.py resolve
python3 tools/note.py list
```

`add` にはAtCoderの問題URLを指定します。登録時はPython内でURLを検証し、問題と登録日時を記録します。解決後は `list` またはVaultルートの `Inbox.md` で取得状態を確認できます。一覧の再生成は `python3 tools/note.py rebuild` です。

引数なしで `resolve` を使うには、Vaultルートの `.local/config.toml` にWorkspaceを設定します。実行ごとに `--workspace` で指定することもできます。[Workspaceの設定方法](resolve.md#workspaceを設定する)

原本、スナップショット、生成した一覧はGitの除外対象です。[照合と再実行](resolve.md)・[Inbox仕様](../管理/Inbox仕様.md)

## 解法パターンの一覧同期

`python3 -B tools/note.py sync-domain-links` は [解法ノート一覧](../管理/解法ノート一覧.md) を読み、`問題/解法パターン/<分野>/<分野>.md` の `domain-solutions` の内側を更新します。再実行時に更新が0件で、未管理の分野も報告されなければ同期完了です。未管理の分野が報告された場合も終了コードは0なので、出力で確認してください。[一覧の書式と同期のルール](../管理/分類ルール.md#解法パターン入口の同期)

`分野/` の実装一覧と [C++ チートシート](../C++%20チートシート.md) は、分野ノートの承認反映時に必要な相対リンクを追記して管理します。[承認された候補の反映](../.codex/workflows/apply-approved.md)

テストは `python3 -B -m unittest discover -s tools` で実行できます。
