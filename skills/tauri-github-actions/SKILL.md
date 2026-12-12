---
name: tauri-github-actions
license: MIT
description: Tauri v2 アプリの GitHub Actions で、既存の CI を見直すか、CI・リリースワークフローを設計する。PR の Linux CI への集約、ランナー使用量の調査、Windows・macOS など配布対象のネイティブ検証、Cargo feature の確認、ビルド・署名・公開の順序を見直すときに使う。
---

# Tauri v2 の GitHub Actions CI・リリース設計

## 1. 既存の設定と実行履歴を調べる

- `.github/workflows/` のイベント、ブランチ・タグ・パス条件、matrix、再利用ワークフローの呼び出し先をたどり、展開後のジョブとランナーを確認する。ブランチ保護とルールセットの必須チェック名、マージキューの有無も確認する。
- パッケージマネージャーと Node.js のバージョンはマニフェスト、ロックファイル、バージョン指定、既存の CI から確認する。Rust は `rust-toolchain.toml` などのバージョン指定、`Cargo.toml` のワークスペースと feature、`Cargo.lock` を確認する。配布対象 OS・CPU、Rust ターゲット、配布形式、タグ規則、署名・公証・公開手順は Tauri の設定、既存のワークフロー、リリース履歴から特定する。
- 使用量を調べる場合は期間を決め、`pull_request`、既定ブランチへの push、タグ push、手動実行などに分ける。YAML 上のジョブ定義数、matrix 展開や再実行を含む API 上のジョブ件数、ランナー割り当て後の実行時間をそれぞれ集計する。 [ワークフローのジョブ API](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run)
- 実行履歴はページをたどり、`filter=all` または実行試行ごとの API で再実行も拾う。ランナー情報と開始・終了時刻が確認できるジョブの `completed_at - started_at` を OS・ランナー別に合計する。割り当て前の失敗、キャンセル、時刻が揃わないジョブは別に数え、ワークフロー全体が起動前に失敗した場合も記録する。この集計は実測の目安とし、請求上の使用量は GitHub の利用明細で確認する。 [実行試行のジョブ API](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run-attempt)

## 2. 通常 CI を設計する

- ランナー使用量を抑えたい場合は、PR と必要に応じた既定ブランチへの push を Linux に集約する。フロントエンドの lint・型チェック・テストと Rust の整形・Clippy・テストは既存のコマンドを再利用し、Linux に必要な Tauri のシステム依存関係を入れる。対象 OS 固有の動作を PR ごとに確認する要件がある場合は、その OS のチェックを残す。 [Tauri の OS 別前提条件](https://v2.tauri.app/start/prerequisites/)
- 必須チェック名やパス条件を変える場合は、ルールセットやブランチ保護と変更の順序を調整する。ワークフロー全体をパス条件で除外すると必須チェックが Pending のまま残る場合がある。コード変更のある PR と、パス条件から外れる PR の両方でマージ条件を確認する。マージキューを利用する場合は `merge_group` でも必要なチェックが報告されることを確認する。 [GitHub Actions のワークフロー構文](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

## 3. 配布対象で事前チェックを行う

- 既存のリリーストリガーを使い、配布する OS・CPU の組み合わせを matrix に入れる。各行にランナーと Rust ターゲットを対応付け、そのターゲットでコンパイルしたテストを実行できるランナーを選ぶ。ユニバーサルバンドルを作る場合は、構成する各 Rust ターゲットの検証とバンドルの生成条件を確認する。 [GitHub ホステッドランナーの仕様](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- Windows・macOS の事前チェックでは、プロジェクトの Rust ツールチェーンに `rustfmt`、`clippy`、対象の Rust ターゲットを用意する。Tauri の crate または対象ワークスペースで次の順に実行する。`<target>` には配布ビルドと同じ Rust ターゲットを指定する。 [Cargo のターゲットと feature の指定](https://doc.rust-lang.org/cargo/commands/cargo-check.html) · [Clippy の使い方](https://doc.rust-lang.org/stable/clippy/usage.html)

  ```text
  cargo fmt --check
  cargo clippy --locked --all-targets --all-features --target <target>
  cargo test --locked --all-features --target <target>
  ```

- feature が両立しない場合は `--all-features` をサポート対象の組み合わせごとの指定に置き換え、配布時の組み合わせを含める。既定 feature を切る構成では `--no-default-features` も指定する。ヘッドレス CI で通したテストの範囲を記録し、画面操作や OS 連携など実機が必要な確認は別の検証手順にする。

## 4. ビルド・署名・公開をつなぐ

- 各 matrix ジョブで、事前チェックの成功後に同じランナーで配布物をビルド・署名する。OS の署名・公証や Tauri Updater の署名が必要な場合は、対応するリリースステップの `env` や入力にだけ鍵を渡す。 [Tauri の GitHub Actions 配布例](https://v2.tauri.app/distribute/pipelines/github/) · [Tauri Updater の署名](https://v2.tauri.app/plugin/updater/#signing-updates)
- GitHub Releases を使う場合は、タグに対応する下書きの ID を一度確定し、各対象の成果物を重複しない名前でアップロードする。全対象のジョブを公開ジョブの `needs` に含め、下書きに必要な配布物・署名・更新メタデータが揃ったことを確認してから公開する。対象間で共有する更新メタデータは全対象の情報が揃った段階で生成する。
- 必須のチェック、ビルド、署名、アップロードの失敗を成功扱いにしない。公開ジョブには成功時だけ進む既定の依存条件を使う。再実行では下書きのタグ、コミット、添付済み成果物を照合する。 [GitHub Actions のジョブ依存](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds)

## 5. 署名鍵や公開タグを使わずに検証する

次の例は PR とタグ push の振り分け、matrix の各ジョブ内のステップ順序、公開ジョブの依存関係を示す。ランナーとタグパターンは例示用。実際の導入時は対象プロジェクトの配布先・タグ規則・コマンドに合わせ、対象ごとの Rust ターゲットを matrix に追加する。例のビルド・署名・アップロード・公開はログ出力で代用する。

```yaml
name: Tauri CI and release example
on:
  pull_request:
  push:
    tags: ['release-*']
  workflow_dispatch:
    inputs:
      fail_runner:
        description: 事前チェックを失敗させるランナー
        type: choice
        options: [none, windows-latest, macos-latest]
        default: none

permissions: {}

jobs:
  ci:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - run: echo "CI"

  package:
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    strategy:
      fail-fast: false
      matrix:
        runner: [windows-latest, macos-latest]
    runs-on: ${{ matrix.runner }}
    env:
      TARGET_RUNNER: ${{ matrix.runner }}
    defaults:
      run:
        shell: bash
    steps:
      - name: 事前チェック
        env:
          FAIL_RUNNER: ${{ inputs.fail_runner }}
        run: |
          echo "Verify $TARGET_RUNNER"
          if [[ "$FAIL_RUNNER" == "$TARGET_RUNNER" ]]; then exit 1; fi
      - name: ビルド
        run: echo "Build $TARGET_RUNNER"
      - name: 署名
        run: echo "Sign $TARGET_RUNNER"
      - name: 下書きへアップロード
        run: echo "Upload $TARGET_RUNNER"

  publish:
    needs: package
    runs-on: ubuntu-latest
    steps:
      - run: echo "Publish draft"
```

1. YAML を保存し、`actionlint <ファイル>` で構文、コンテキスト式、依存関係を検査する。
2. テスト用リポジトリの `.github/workflows/` に配置し、既定ブランチから利用できるようにする。PR では Linux の `ci` だけにランナーが割り当てられ、手動実行で `fail_runner=none` を選ぶと Windows・macOS の `package` が両方成功した後に `publish` が実行されることを確認する。
3. `fail_runner` に各ランナーを一つずつ指定して手動実行する。失敗した対象でビルド・署名とアップロードがスキップされ、もう一方が成功しても `publish` がスキップされることを確認する。テスト用のコピーでビルド、署名、アップロードのコマンドを一つずつ `exit 1` に置き換え、公開が止まることを確認する。 [GitHub Actions の手動実行](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onworkflow_dispatch)

ジョブの分岐と失敗時のスキップを手元で確認する場合は、`act pull_request` と `act workflow_dispatch --input fail_runner=<ラベル>` を使える。各ランナーラベルを `-P <ラベル>=-self-hosted` で同じホストに割り当てる方法では、検証範囲は制御フローに限られる。実際のランナー割り当てと OS 固有の動作は GitHub Actions 上で確認する。 [act のランナー設定](https://nektosact.com/usage/runners.html)
