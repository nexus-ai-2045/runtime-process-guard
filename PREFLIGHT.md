<!-- repo-preflight:review-record -->

# `Repo` `preflight`レビュー記録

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

### トリガ方針（`Actions` 課金）

- 開発保証の専用 `workflow`（旧 `repository-guarantees.yml`、`workflow_dispatch` のみ）は、実行 0 回で検査が必須チェック `all-green`（`preflight.yml`）と `ci.yml` の `consistency` に重なるため 2026-10-25 に外した
- `workflow_dispatch` で `BASE` と `HEAD` が同一（空 `diff`）のときは差分検査を緑にしない（`fail-closed`）
- 既存の `ci.yml`（`pytest` + 薄い `consistency`）は別契約。本節の開発保証とは混ぜない
- `ci.yml` は `pull_request` と `main` への `push` で走る（全枝の `push` は `PR` と二重になるため 2026-10-25 に `main` だけにした）
- 自動検査の`job`は30分で打ち切る（`timeout-minutes: 30`）。処理が止まっても、既定の6時間まで動き続けない
- `ci.yml` の `consistency` の比較元は、`PR` なら `base` `branch`、`push` なら直前の `push`（無ければ直前のコミット、初回コミットは空ツリーで全ファイル）
- `repo-preflight` の `pin` `SHA` は `main` に入っている `commit` にする。`PR` ブランチの `SHA` は `squash` `merge` と枝削除のあと `clone` から取れなくなる

### 手元同等の確認手順

`feature` 枝で `origin/main` との差分がある状態で実行する（`BASE==HEAD` は意図的に失敗させる）。

```bash
# 1) ai-ratchet-gate（tracked∧ignored の新規悪化だけ deny）
python -m pip install --require-hashes -r requirements-tools.txt
python -m ai_ratchet_gate --repo .

# 2) repo-preflight（上流 clone。検査ロジックはコピーしない）
REPO_PREFLIGHT_SHA=fe2e90f91615a5e5ed3f9b2b497c99f5786e5847
git clone --no-checkout https://github.com/nexus-ai-2045/repo-preflight.git /tmp/repo-preflight
git -C /tmp/repo-preflight checkout --detach "$REPO_PREFLIGHT_SHA"
test "$(git -C /tmp/repo-preflight rev-parse HEAD)" = "$REPO_PREFLIGHT_SHA"

git fetch origin main
BASE="$(git rev-parse origin/main)"
HEAD="$(git rev-parse HEAD)"
test "$BASE" != "$HEAD"  # 空diff fail-closed

python /tmp/repo-preflight/scripts/consistency_gate.py \
  --repo . --base-ref "$BASE" --require-config --require-mode shadow --json

python /tmp/repo-preflight/scripts/readiness_scan.py \
  --repo . --release --consistency-base-ref origin/main
```

`Actions` では必須チェック `all-green`（`preflight-gate` の `consistency_gate`・`readiness_scan`・`ratchet`）と `ci.yml` の `consistency` が `PR` ごとに同じ範囲を見る。

## 自動確認

- `working` `tree` / `diff`: `git status --short --branch`, `git diff --check`
- `test`: `python -m pytest -q`
- `CI`: `Ubuntu` / `Windows`、`Python` 3.11 / 3.13（`ci.yml`）
- `secret` / `personal` `path` / `required` `documents`: `repo-preflight`（上流 `pin`）
- `tracked` ∧ `ignored` の新規悪化: `ai-ratchet-gate`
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
