---
title: "OpenTelemetry のプロファイルはどう始まり、eBPF Profiler はどこまで来たか（仮）"
emoji: "🔥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [OpenTelemetry,eBPF,Profiling,Observability,Kubernetes]
published: false
---

<!--
【この下書きの使い方】
- 各章の HTML コメントは、調べた事実と出典のメモ。本文を書いたら消してOK。
- ✅ = 一次情報（Issue / PR / README / マニフェスト）を直接読んで確認済み
- ⚠️ = 検索結果の要約や二次情報のみ。書く前に一次情報で要確認
- ❓ = 未確認。調べるか、書かない
- 機械翻訳（日本語表示）の GitHub ページを貼って確認した部分は、原文確認を推奨
-->

こんにちは 👋 逆井（さかさい）です。

<!-- TODO: 書き出し。なぜ今 eBPF Profiler の「歴史」を書くのか。 -->
<!-- 関連記事: Datadog Full-Host Profiler の記事（slug: 2026-advent-calendar-datadog-full-host-profiler）→ Zenn の記事 URL を貼る -->

## OTel のプロファイル、どう始まったか
<!--
⚠️ 2024 年前半: OTel がプロファイリング対応を発表。Elastic が eBPF エージェントの寄贈を表明、Splunk も .NET プロファイラーの寄贈を開始
   https://opentelemetry.io/blog/2024/profiling/
⚠️ 2024 年 6 月: Elastic エージェントの寄贈が完了（受理日 6/7 は二次情報）
   https://opentelemetry.io/blog/2024/state-profiling/
   https://www.elastic.co/observability-labs/blog/elastic-profiling-agent-acceptance-opentelemetry
⚠️ 2024 年 10 月: Collector v0.112.0 で OTLP のプロファイル対応（SIG 発表資料）
⚠️ 2025 年 1 月: eBPF プロファイラーの Collector レシーバーがマージ（同上）
⚠️ 2026 年 3 月: プロファイルシグナルが Public Alpha に。pprof と無損失で相互変換、文字列辞書でワイヤサイズ約 40% 減、Collector v0.148.0 以降
   https://opentelemetry.io/blog/2026/profiles-alpha/
❓ 仕様検討の初期（ビジョン、SIG 立ち上げ。2021〜2022 年ごろ？）→ 要調査。前回記事の「2022 年ごろに SIG」も裏付け未確認
❓ Elastic 側の出自（Optimyze / Prodfiler → Elastic）→ 要調査
-->

## eBPF Profiler とは
<!--
✅ README: 全システム・多言語の Linux 向けプロファイラー。Alpha の OTel Profiles シグナルを実装
✅ .eh_frame を使い、DWARF なしで C/C++ をアンワインド。CPU 1% / メモリ 250MB が上限（テスト時）
✅ 対応: JVM, Python, Ruby, PHP, Node.js, V8, Perl, Erlang, .NET, native(C/C++/Rust/Zig/Go)。ARM64 対応
✅ 計装・再起動不要（100% non-intrusive）
✅ 最小カーネル 5.10。`no-kernel-version-check` オプションあり
✅ メンテナ: Datadog / Elastic。Approver に Grafana Labs, Datadog など
✅ バックエンド: 本番向けの成熟したものはまだ。Pyroscope など
   https://github.com/open-telemetry/opentelemetry-ebpf-profiler
-->

## トレースと結びつける: Thread Context
<!--
✅ 課題: プロセスの外から動くプロファイラーは、アプリ内のトレース（今どの span か）が見えない
✅ 解決案: SDK がスレッドごとの文脈を TLS（TLSDESC）に書き、プロファイラーが eBPF で読む
   - レコード: trace_id(16B) / span_id(8B) / valid / 属性（http_route など）。先頭 28B、64B キャッシュライン想定
   - プロセス共通の情報（スキーマ版・キー対応表）は別 OTEP 4719「Process Context」に置く
✅ ランタイム: C/C++, Rust, Java, .NET, Python, Ruby は対応見込み。Go は pprof labels、Node.js は対象外と文書にあるが、
   README 側のコミットに「thread context: implement Node.js support (#2137)」があり方針が変わった可能性 ❓
✅ 先行事例: Elastic の相関機構、Polar Signals の custom labels
⚠️ 文書によると OTEP 化: opentelemetry-specification#4947、プロファイラー実装: opentelemetry-ebpf-profiler#1229（当時 WIP。現在の状態は未確認）
→ 前回記事の「Full-Host Profiler はリクエスト単位の紐付けがまだ弱い」と対応する話
-->

## OBI との連携
<!--
✅ OBI = opentelemetry-ebpf-instrumentation。ゼロコード計装（トレース・メトリクス）。プロファイラーとは別物
✅ #1137「Integrate with the OTel eBPF profiler」: OBI とプロファイラーが「発見した情報を共有する」プロトコルを作る。
   2026/1/21 起票 → 5/25 に「OBI ↔ プロファイラーの通信は両側で実装済み」として close
   ❓ 共有されるデータの具体的な形式（OTEP の中身）は未確認
-->

## Collector との関係
<!--
✅ OBI: otelcol-contrib に同梱された（collector-releases #1386、2026/7/2 マージ。PR 時点 v0.10.0 → マニフェストでは v0.15.3）
   経緯: #1156（生成 BPF コードの扱い）→ #1378（リリース成果物にソース一式、v0.6.0）→ #1386 → #1157 解決（7/22）
   OBI は生成物をリポジトリに含めない方式で苦労。プロファイラーは生成物をリポジトリに直接コミット（#1156 の本文より）
✅ プロファイラー: Collector のレシーバー。otelcol-contrib（v0.167.0 マニフェスト）には入っていない
⚠️ 専用ディストリビューション otelcol-ebpf-profiler が collector-releases にある（検索結果の要約。manifest は未確認）
✅ README: リポジトリからビルドするバイナリは開発専用で本番非サポート。サポート版ディストリビューションを推奨
✅ 起動例: sudo ./otelcol-ebpf-profiler --feature-gates=+service.profilesSupport --config local.example.yaml
✅ #1157 にあった「OBI とプロファイラーを同居させる ebpf-collector」案は、実現していない（解決は OBI のみの contrib 追加）
❓ なぜ contrib に入っていないのか → 理由は不明。推測で書かない
-->

## 今後
<!-- TODO: Alpha の先、トレースとの相関、OBI との連携、ディストリビューションの行方 -->

## まとめ
<!-- TODO -->
