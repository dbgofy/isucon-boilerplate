---
title: "再起動試験（最終）"
milestone: "06 競技終盤"
labels:
  - type:validation
  - type:deployment
depends_on:
  - freeze.md
---

# 目的

提出前に、再起動後もサービスが正しく起動し、最終状態を再現でき、再起動直前のデータが欠損していないことを確認する。

# 前提条件

- 提出候補の実効構成を確認し、凍結済みである。
- 計測機能は無効化済みである。
- モニタリングは再起動後に自動起動しない。

# 対象サーバー

Issue に記録した全競技サーバー。

# 作業

- 各台の実効構成、起動順序、再起動直前に参照できたデータを記録する。
- 各サーバーを再起動し、サービス状態と接続を確認する。
- 再起動後も凍結した成果物と設定で稼働し、同じ経路でデータを参照できることを確認する。
- 再起動後にモニタリングが自動起動していないことを確認する。
- 問題があれば、変更を加える前に現象と提出への影響を記録する。変更できる範囲は `freeze.md` の記録に従う。

## 実行例

コマンドは実行例である。問題や環境によって構成、パス、サービス名、接続方法は異なる。Issue に記録したユーザー提供情報と実機の状態に合わせて読み替える。

```bash
SERVERS=(s1 s2 s3)
STAMP=$(date +%Y%m%d-%H%M%S)
REBOOT_WAIT_SECONDS=180 # 実機の起動時間と残り時間に合わせる
mkdir -p "/tmp/isucon-work/${STAMP}-reboot-final"
```

## 1. 実効構成、起動状態、データを記録する

```bash
for s in "${SERVERS[@]}"; do
  ssh "$s" 'bash -s' <<'EOF' | tee "/tmp/isucon-work/${STAMP}-reboot-final/${s}-before.txt"
hostname
printf 'boot_id=%s\n' "$(cat /proc/sys/kernel/random/boot_id)"
git -C / rev-parse HEAD
git -C / status -sb
systemctl list-units --type=service --state=running --no-pager
ss -lntp
pgrep -a prometheus || echo 'no prometheus'
EOF
done
```

再起動直前に、データが見える Web ページを保存する。保存先が MySQL であるとは限らない。静的ページやヘルスチェックだけでは不足。URL はマニュアルと実機で確認した値を使う。

```bash
# HTTP の接続先とパスは Issue とマニュアルの値。推測で埋めない。
APP_URL=http://s1
PAGES=(
  /
  # データが見えるページを追加する
)
mkdir -p "/tmp/isucon-work/${STAMP}-reboot-final/pages-before"
: > "/tmp/isucon-work/${STAMP}-reboot-final/pages-before.txt"
for p in "${PAGES[@]}"; do
  name=$(printf '%s' "$p" | tr '/?' '__')
  http_code=$(curl -sS -D "/tmp/isucon-work/${STAMP}-reboot-final/pages-before/${name}.headers" \
    -o "/tmp/isucon-work/${STAMP}-reboot-final/pages-before/${name}.body" \
    -w '%{http_code}' "${APP_URL}${p}")
  echo "$p ${http_code} $(wc -c < "/tmp/isucon-work/${STAMP}-reboot-final/pages-before/${name}.body")" \
    | tee -a "/tmp/isucon-work/${STAMP}-reboot-final/pages-before.txt"
done
```

再起動直前に見えているデータの確認結果を Issue に残す。

## 2. 再起動する

到達不能時間がある。コンソール手段があることを確認し、役割と依存関係に応じた順序で実行する。

```bash
for s in "${SERVERS[@]}"; do
  ssh "$s" 'reboot' || true
done
```

## 3. 起動後にサービスと SSH を確認する

```bash
for s in "${SERVERS[@]}"; do
  prefix="/tmp/isucon-work/${STAMP}-reboot-final/${s}"
  old_boot=$(sed -n 's/^boot_id=//p' "${prefix}-before.txt")
  if [[ -z "$old_boot" ]]; then
    printf '%s の再起動前の boot ID が未取得です\n' "$s" | tee -a "${prefix}-reboot-error.txt" >&2
    continue
  fi
  new_boot=
  deadline=$((SECONDS + REBOOT_WAIT_SECONDS))
  while (( SECONDS < deadline )); do
    new_boot=$(ssh -o BatchMode=yes -o ConnectTimeout=5 -o ServerAliveInterval=5 -o ServerAliveCountMax=1 \
      "$s" 'cat /proc/sys/kernel/random/boot_id' 2>"${prefix}-ssh-error.txt") || new_boot=
    [[ -n "$new_boot" && "$new_boot" != "$old_boot" ]] && break
    sleep 5
  done
  if [[ -z "$new_boot" || "$new_boot" == "$old_boot" ]]; then
    printf '%s の再起動を %s 秒以内に確認できませんでした\n' "$s" "$REBOOT_WAIT_SECONDS" |
      tee -a "${prefix}-reboot-error.txt" >&2
    continue
  fi
  ssh "$s" 'bash -s' <<'EOF' | tee "${prefix}-after.txt"
hostname
whoami
printf 'boot_id=%s\n' "$(cat /proc/sys/kernel/random/boot_id)"
git -C / rev-parse HEAD
systemctl list-units --type=service --state=running --no-pager
ss -lntp
pgrep -a prometheus || echo 'no prometheus (expected)'
pgrep -a grafana || echo 'no grafana (expected)'
EOF
done
```

起動確認するサービス名は `check-environment.md` と凍結時の記録を使う。待機時間は実機の起動時間に合わせる。boot ID が変わってから、稼働中の成果物、設定、接続先が凍結時の記録と一致することを確認する。

```bash
# ssh s1 'systemctl is-active APP_UNIT'
```

## 4. 再起動直前の Web ページが残っていることを確認する

同じ URL を取得し、再起動直前と比較する。サービスが起動していても、ページが空、初期化直後、404 なら失敗とする。

```bash
# pages-before と同じ APP_URL と PAGES
mkdir -p "/tmp/isucon-work/${STAMP}-reboot-final/pages-after"
: > "/tmp/isucon-work/${STAMP}-reboot-final/pages-after.txt"
for p in "${PAGES[@]}"; do
  name=$(printf '%s' "$p" | tr '/?' '__')
  http_code=$(curl -sS -D "/tmp/isucon-work/${STAMP}-reboot-final/pages-after/${name}.headers" \
    -o "/tmp/isucon-work/${STAMP}-reboot-final/pages-after/${name}.body" \
    -w '%{http_code}' "${APP_URL}${p}")
  echo "$p ${http_code} $(wc -c < "/tmp/isucon-work/${STAMP}-reboot-final/pages-after/${name}.body")" \
    | tee -a "/tmp/isucon-work/${STAMP}-reboot-final/pages-after.txt"
done
diff -u "/tmp/isucon-work/${STAMP}-reboot-final/pages-before.txt" "/tmp/isucon-work/${STAMP}-reboot-final/pages-after.txt" || true
diff -ru "/tmp/isucon-work/${STAMP}-reboot-final/pages-before" "/tmp/isucon-work/${STAMP}-reboot-final/pages-after" || true
```

API がある場合はデータを取得する API も比較する。

## 5. 結果を記録する

```text
- 結果: 成功 / 失敗
- 実効構成の差分:
- データ欠損: なし / あり
- モニタリング自動起動: なし / あり
```

# 確認方法

```bash
diff -u /tmp/isucon-work/${STAMP}-reboot-final/s1-before.txt /tmp/isucon-work/${STAMP}-reboot-final/s1-after.txt || true
diff -u /tmp/isucon-work/${STAMP}-reboot-final/pages-before.txt /tmp/isucon-work/${STAMP}-reboot-final/pages-after.txt || true
diff -ru /tmp/isucon-work/${STAMP}-reboot-final/pages-before /tmp/isucon-work/${STAMP}-reboot-final/pages-after || true
```

各台の boot ID が変わり、凍結した構成が復元されていること。提出時に止める計測機能が動いていないこと。
再起動直前に見えていた Web ページの内容が残っていること。CSRF や時刻など毎回変わる値の差は欠損ではない。一覧が空、件数が減る、詳細が 404、初期状態に戻るを欠損とする。

# 失敗時の復旧

- 起動しない場合は、利用できる接続手段から `journalctl -xe` と `systemctl --failed` を取得する。データが欠損した場合は、保存先のマウント、起動時の初期化、永続化を確認する。
- 手動作業が必要だった場合や計測機能が自動起動した場合も、差分と影響を記録する。フリーズの解除と修正が許可されていれば、修正後に構成確認と再起動試験をやり直す。

# 完了条件

- 再起動後、凍結したアプリケーションと依存サービスが正常に稼働している。
- 再起動直前に見えていた Web ページの内容が残っており、欠損がない。
- 変更漏れや手動作業への依存がない。

