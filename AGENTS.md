# AGENTS.md

このファイルは、このrepositoryで作業するcoding agent向けの指示である。人のcontributor向けの手順は[CONTRIBUTING.md](CONTRIBUTING.md)を正典とする。

## 公開repositoryとしての注意

- このrepositoryは公開OSSである。commit、PR、Issue、コメント、文書に、非公開のURL、ホスト名、社内の運用やツールの詳細、個人の連絡先、秘密情報を書かない。
- テストやサンプルには、実在の鍵や認証情報を使わない。

## タスク

- タスクの置き場: workbench
- メンテナーの開発作業の作業単位は、非公開のタスク管理（Workbench）のタスク（`T-<タスク番号>`）とし、agentはGitHub Issueを作業単位として新しく作らない。タスクの調査と変更はメンテナー環境の`task` Skillで行う。
- GitHub Issuesは、外部からのバグ報告、機能要望、公開の議論の窓口として有効のまま残す。外部からのIssueを閉じたり移したりする判断はメンテナーが行う。
- 宣言の前から残るOpenのGitHub Issueは、そのIssueの作業として消化するか、選んでWorkbenchのタスクへ移す。移したIssueの扱い（コメント、Close）はメンテナーの明示承認を得てから行う。
- タスクのbranchは`<type>/t-<タスク番号>-<slug>`、タスクを伴わないbranchは`<type>/<slug>`とする。タスクのPR本文には`## タスク`節に`T-<タスク番号>`を書き、`Closes #N`を使わない。
- 公開のGitHub Issueを解決するPRは、CONTRIBUTING.mdの`<type>/<issue-number>-<short-description>`のbranchと、単一の`Closes #N`を使う。
- `T-<タスク番号>`は非公開のタスク管理の識別子であり、公開のPR本文に書くのは番号だけとし、タスクの本文や内部の議論を転記しない。
