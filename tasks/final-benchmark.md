---
title: "提出用の最終ベンチマークを実行する"
milestone: "06 競技終盤"
labels:
  - type:performance
  - type:validation
depends_on:
  - reboot-final.md
---

# 目的

凍結した一つの提出候補でベンチマークを実行し、得点と動作結果を記録する。反復する場合は同じ構成でばらつきを測る。

# 前提条件

- 計測機能は無効化済みで、凍結した構成が再起動後も稼働している。
- ベンチマークの実行方法はマニュアル / ポータルを正とする。
- 試行回数と変更制限は、当日のルール、残り時間、ユーザーの指示に従う。

# 対象サーバー

提出対象として凍結した構成。

# 作業

ユーザーの指示がない限り、Issue コメントや Project 更新などを待たずベンチマークを開始し、記録・更新は並行する。

- 各試行前に、各台の実効設定と稼働中の構成が凍結時と同じ動作をすることを確認する。初期化など、マニュアルで定めた計測条件も維持する。
- 候補の比較は凍結前に済ませる。予定した反復は途中で候補を切り替えず、アルゴリズム、経路、負荷に影響する設定を維持する。変更そのものが禁止されている場合は、その範囲の変更を行わない。
- 試行ごとに実 Job ID、環境識別、条件、開始・終了時刻、スコア、合否、エラーを記録する。再作成で Job ID が重なる場合も計測を識別できる `BENCH_ID` を使う。
- 全試行の結果を Issue または Pull Request に記録する。反復した場合は、有効スコアの中央値と範囲、失敗の有無を記録する。提出する結果は当日のルールに従う。
- default branch で実行した各ベンチマークについて、実行時の exact commit を target とする GitHub Release を作成する。

## 実行例

コマンドは実行例である。問題や環境によって構成、パス、サービス名、接続方法は異なる。Issue に記録したユーザー提供情報と実機の状態に合わせて読み替える。

```bash
STAMP=$(date +%Y%m%d-%H%M%S)
mkdir -p /tmp/isucon-work
DIR=$(mktemp -d "/tmp/isucon-work/${STAMP}-final.XXXXXX")
SERVERS=(s1 s2 s3)
```

## 1. 試行の条件を記録する

次の記録は試行のたびに残す。`TARGET_COMMIT` は、default branch の計測を Release に記録する場合に、凍結時に確認済みの commit を指定する。各サーバーの役割と実効設定は凍結時の記録を参照する。

```bash
{
  printf 'stamp=%s\ncommit=%s\nservers=%s\n' "$STAMP" "${TARGET_COMMIT:-}" "${SERVERS[*]}"
} | tee "$DIR/meta.txt"
for s in "${SERVERS[@]}"; do
  ssh "$s" 'git -C / rev-parse HEAD; git -C / status -sb' | tee "$DIR/${s}-git.txt"
done
```

## 2. 提出用ベンチマークを実行する

ポータルまたはマニュアル記載の方法で実行する。コマンドは確認した原文を使う。

```bash
# JOB_ID はポータル等で確認した実 Job ID、BENCH_ENV は実環境の識別子
printf 'job_id=%s\nenvironment=%s\nrecorded_at=%s\n' "$JOB_ID" "$BENCH_ENV" "$(date -Is)" | tee -a "$DIR/meta.txt"
```

## 3. 結果を保存する

```bash
# ポータルの結果を見て記入する。取れなかった値は未取得と書く。
tee -a "$DIR/score.txt" <<'EOF'
started_at=
finished_at=
score=
result=
errors=
EOF
```

必要なログは、実機で確認したサービスの既存出力から取得する。提出用の計測機能は無効のままとし、ログを保存する場合は秘密情報を除いて Release か Issue から参照できるようにする。

## 4. Pull Request または Issue に書く

```bash
gh issue comment "$ISSUE" --body "$(cat <<EOF
## 最終ベンチマーク ${STAMP}

\`\`\`
$(cat "$DIR/meta.txt")
$(cat "$DIR/score.txt")
\`\`\`

- 提出可否:
- 残課題:
- 保存先: \`$DIR\`
EOF
)"
```

## 5. GitHub Release を作成する

default branch で実行した最終ベンチマークごとに、実行時に記録した exact commit を対象として Release を作成する。失敗も記録し、スコア欄は実際の結果に従って `fail` または `0` とする。

```bash
(
  TARGET_COMMIT=$(grep '^commit=' "$DIR/meta.txt" | cut -d= -f2)
  : "${TARGET_COMMIT:?実行時の commit を指定してください}"
  : "${BENCH_ID:?試行識別子を指定してください}"
  TAG="bench-${BENCH_ID}"
  gh release create "$TAG" \
    --repo "$REPO" \
    --target "$TARGET_COMMIT" \
    --title "final ${STAMP} score ${SCORE}" \
    --notes "$(cat <<EOF
- 種別: 最終ベンチマーク
- 実 Job ID: ${JOB_ID}
- 実行日時: ${STAMP}（計測時刻は Issue を参照）
- 対象 commit: ${TARGET_COMMIT}
- 対象サーバー: ${SERVERS[*]}
- 条件: Issue を参照
- スコア: ${SCORE}
- エラー: ${ERRORS}
- 関連 Issue: #${ISSUE}
EOF
)"
)
```

# 確認方法

```bash
cat "$DIR/meta.txt" "$DIR/score.txt"
```

各試行を同じ凍結構成で実行したこと、結果と試行時の条件が実 Job ID から確認できること。

# 失敗時の復旧

- 実行できない場合や失敗した場合は、障害と実効構成を記録する。凍結の解除と修正が認められる場合は、修正後に構成確認と再起動試験をやり直す。構成を変えた場合は、その後の試行を別の計測として記録する。
- スコアを取得できない場合は、その理由と確認できた結果を残す。数値を補完しない。

# 完了条件

- 予定した試行の結果が記録されている。未実施の試行があれば理由が分かる。
- 提出可否、反復のばらつき、残課題がチーム内で共有されている。

