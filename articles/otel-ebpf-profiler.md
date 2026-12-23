---
title: "OpenTelemetry のプロファイルはどう始まり、eBPF Profiler はどこまで来たか（仮）"
emoji: "🔥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [OpenTelemetry,eBPF,Profiling,Observability,Kubernetes]
published: false
---

こんにちは 👋 逆井（さかさい）です。

## OTel のプロファイルの経緯
2023 年の KubeCon + CloudNativeCon でログ、トレース、メトリクスの仕様が 1.0 としてリリースされました（[CNCF のブログ](https://www.cncf.io/blog/2023/11/07/opentelemetry-at-kubecon-cloudnativecon-north-america-2023-update/)）。
<!-- TODO: この辺りのリンクを紐付ける -->

その後、プロファイルも OTLP の仕様に入りました。OTLP の v1.3.0 でマージされています。
https://github.com/open-telemetry/opentelemetry-proto/releases/tag/v1.3.0
<!-- TODO(要確認): 下書きでは「約 1 年後、プロファイラーも OTLP として v1.0 で仕様の安定をしました（ほんとか）」だった。
     - v1.3.0 でのマージが「安定」なのか、開発段階なのか
     - 2023 年 11 月から v1.3.0 までの間隔（「約 1 年後」でよいか）
     - 2026 年 3 月に Public Alpha になったと公式ブログにあるため、「安定」とは食い違う
     https://opentelemetry.io/blog/2026/profiles-alpha/ -->

当初は pprof との互換性を保つ形で仕様策定が進められていましたが、その後その方針は見直され、変換性を高めた形で仕様が策定されました。このあたりの議論は当時活発で、ROM としてとても興味深かった記憶があります。
https://github.com/open-telemetry/opentelemetry-proto/issues/567#issuecomment-2286565449

## eBPF Profiler
プロファイラーの実装としては、Elastic が寄贈したプロファイリングエージェントが基となり、eBPF の仕組みを使ったプロファイリングツールとして [opentelemetry-ebpf-profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) の開発が進められました。Splunk は .NET 用のプロファイラーを別に寄贈しています。
<!-- 下書きでは「Elastic が寄贈したエージェントや、Splunk が寄贈した .NET 用のエージェントが基となり」だった。
     OTel の発表（https://opentelemetry.io/blog/2024/profiling/）では、Elastic は eBPF エージェント、Splunk は .NET プロファイラーを別々に寄贈とあるため、分けて書いた。要確認 -->

執筆現在、このステータスはアルファで、本番利用は非推奨です。Collector のなかに ebpf-profiler が内蔵されており、以下のような YAML 定義で起動できるようです。

```yaml
receivers:
  otlp:
    protocols:
      grpc:
exporters:
  otlp:
    endpoint: 'localhost:4317'
service:
  pipelines:
    profiles:
      receivers: [otlp]
      exporters: [otlp]
```
<!-- TODO(要確認): この YAML の receivers は `otlp` で、eBPF プロファイラーのレシーバーではない。
     リポジトリの cmd/otelcol-ebpf-profiler/local.example.yaml などで、正しい定義を確認する。
     起動コマンドは README に `sudo ./otelcol-ebpf-profiler --feature-gates=+service.profilesSupport --config <yaml>` -->

## Collector での提供のされ方
ちなみに、ebpf-profiler が内蔵されている Collector のディストリビューションは個別のものが用意されています。全部入りで知られている contrib ディストリビューションには内蔵されていないことに留意が必要です（OBI レシーバーはあります※）。なぜ contrib に ebpf-profiler が入っていないのか、その経緯は不明なので、有識者の方がいれば教えてください。
<!-- TODO: ※ の注釈（OBI のこと）を書く。contrib の v0.167.0 マニフェストで OBI は確認済み、プロファイラーは無いことも確認済み
     専用ディストリビューションは opentelemetry-collector-releases の distributions/otelcol-ebpf-profiler（検索結果の要約のみ。manifest は未読） -->

ちなみに、みなさん大好き OBI という eBPF 計装ツールは、Collector で使えるようになっています。OBI の仕組みも面白いのですが、やや込み入るので、詳しいところは以下のスライドに任せます。
<!-- TODO: スライドのリンクを貼る -->

## ベンダーでの活用
eBPF プロファイラーの本番活用については、複数のベンダーがこれをベースとしたディストリビューションを展開しています。Elastic、Grafana、Datadog など。Datadog での活用については、以下のブログに書きました。
<!-- TODO: 前回の記事（slug: 2026-advent-calendar-datadog-full-host-profiler）の Zenn URL を貼る -->
<!-- TODO(要確認): Grafana のディストリビューションの具体名。Elastic は EDOT Collector、Datadog は Full-Host Profiler -->

各社のエージェントに eBPF プロファイラーが組み込まれ、OTLP でのプロファイル収集が標準になっていく未来が楽しみです。

## アプリケーションのプロファイルは？
ここまで聞いて、アプリケーションのプロファイルはどうなのか、と思った読者の方もいるかもしれません。
これはホストプロファイル的な位置付けですが、アプリケーションプロファイルはどうなのか。SDK は。まだ仕様も策定されていないのか。
<!-- TODO(要調査): 下書きに「（Claude 向け、要調査します）」とあった箇所。
     アプリケーション側（SDK）のプロファイルの仕様・実装の状況。
     関連: Thread Context の OTEP（opentelemetry-specification#4947）、Process Context の OTEP 4719 -->

<!--
【記事全体で確認したいこと】
- 仕様検討の初期（ビジョン、Profiling SIG の立ち上げ時期）。前回記事の「2022 年ごろに SIG が立ち上がり」の裏付けも未確認
- Elastic 側の出自（Optimyze / Prodfiler → Elastic）
- 年表の日付（寄贈完了 2024 年 6 月、Collector レシーバーのマージ 2025 年 1 月、Public Alpha 2026 年 3 月）は、検索結果の要約ベース
- OBI とプロファイラーの連携（opentelemetry-ebpf-instrumentation#1137）の具体的な仕組み
-->
