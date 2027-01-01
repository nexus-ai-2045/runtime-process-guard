<!-- repo-preflight:review-record -->

# `Repo` `preflight`レビュー記録

> 2026-12-22 から、このリポジトリでは repo-preflight と AI Ratchet Gate を使っていません。以下は当時の記録です。

## 対象と公開境界

- `repository`: `nexus-ai-2045/runtime-process-guard`
- `visibility`: `public`（`MIT`。`Release` 作成は別承認）
- 対象`branch`: `main`
- `public`化: 済 / `release`・外部告知: 別承認（本記録はゲート測定用）
- 人間による最終目視と`merge`判断: 未完了

## 開発保証ゲート

検査ロジックは本リポジトリへコピーしない。上流を直接呼ぶ。`engineering-brain` は埋め込まない。

| 契約 | 上流 | 設定 | 扱い |
|---|---|---|---|
| 文書・実装の宣言整合 | `nexus-ai-2045/repo-preflight`（`pin` `SHA`） | `.repo-preflight-consistency.json`（`shadow`） | `consistency_gate` + `readiness_scan`。`shadow` 所見は止めない。`tool_error` は `fail-closed` |
| `tracked` ∧ `ignored` の新規悪化 | `nexus-ai-2045/ai-ratchet-gate` `v0.2.0`（`wheel` + `SHA-256`） | `.ai-ratchet-gate/baseline.txt` | 既存分は `grandfather`。`baseline` に無い新規だけ `deny` |

整合契約は `.repo-preflight-consistency.json` を正とする。検査ロジックの複製はしない。

### 手元の確認手順

```bash
python -m pytest -q
```

`Actions` では `ci.yml` が `pull_request` と `main` への `push` で走り、必須チェック `all-green` は `test` が全部成功した時だけ成功する。

自動検査の`job`は30分で打ち切る（`timeout-minutes: 30`）。処理が止まっても、既定の6時間まで動き続けない。

## 自動確認

- `working` `tree` / `diff`: `git status --short --branch`, `git diff --check`
- `test`: `python -m pytest -q`
- `CI`: `Ubuntu` / `Windows`、`Python` 3.11 / 3.13（`ci.yml`）
- `GitHub` `identity` / `remote` `owner` / `visibility`: `github-cli-ops-guard`

## 保証境界

自動検査の `pass` は、`secret` 不存在の完全保証、依存脆弱性不存在、`live` `runtime` の継続動作、
`Scheduled` `Task` 再登録、公開承認、`merge` 承認を意味しない。`unknown` と人間レビュー待ちは完了へ丸めない。

`merge` は人間のみ。`Settings` / `rulesets` / `Actions` `permissions` の変更、
および `required` `status` `checks` の追加は本記録の範囲外。

## 復旧

`plugin` `cache` への `apply` は別承認とし、異常時は `receipt` の `aborted` / `next_action` に従う。
`partial-write` では自動 `rollback` せず、適用済み件数と対象 `manifest` を人間が確認する。


## 外部検査器の参照修復

取得不能になった旧固定コミットを、配布元の公開済み主ブランチで確認した固定コミットへ更新した。両方の実行手順と設定スキーマの参照を同じ版へそろえる。実行条件、検査の必須指定、運用モード、権限設定は変更しない。変更前から使う採用済み検査器と、更新先の検査器の両方で同じ差分を検査する。
