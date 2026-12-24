---
title: "OpenTelemetry プロファイルを徒然なるままに振り返る、2026 年"
emoji: "🎄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [OpenTelemetry,eBPF,Profiling,Observability,Kubernetes]
published: true
---

Hi 👋 逆井（さかさい）と申します。

こちらは OpenTelemetry Advent Calendar 2026 の 12/23 の記事です。
https://qiita.com/advent-calendar/2026/otel

---

個人的に 2026 年は OTel プロファイルにいろいろなアップデートがあったと感じる年だったので、徒然なるままに綴っていきます。なお執筆に AI はほぼ使っていません（情報収集にはもちろん使ったけど）。AI が書いた過不足のない文章ではなく、わたしが気になったところを徒然とピックアップしてるので、過不足のある部分は AI で適宜埋めていただけることを期待しています。

2023 年の KubeCon + CloudNativeCon でログ、トレース、メトリクス（オブザーバビリティの `3 本柱`ではなく、CNCF TAG Observability の [ホワイトペーパー](https://github.com/cncf/tag-observability/blob/main/whitepaper.md) にならってプライマリーシグナルと呼んでいきたい派）の仕様が [1.0 としてリリース](https://www.cncf.io/blog/2023/11/07/opentelemetry-at-kubecon-cloudnativecon-north-america-2023-update/) されたのは懐かしい記憶です。

プロファイルの検討はその前から進んでいて 2022 年の KubeCon + CloudNativeCon Europe（バレンシア）で Profiling SIG が立ち上がり、2024 年 3 月に [プロファイルのデータモデルの OTEP がマージ](https://opentelemetry.io/ja/blog/2024/profiling/) されました。2023 年は懐かしく感じるのに、2024 年は不思議とつい最近のことのように感じます。1 年しか変わらないのに。その後、プロファイルのシグナルが OTLP の仕様として `opentelemetry-proto` に [追加（v1.3.0 として）](https://github.com/open-telemetry/opentelemetry-proto/releases/tag/v1.3.0) されました。ただこの時点では変更が続けられていたため `unstable` としてマークされていました。当初は pprof との互換性を保つ形で仕様策定が進められていましたが、その後その方針は見直され、厳密な互換性ではなく変換可能性を目指す形で仕様が策定されました。[このあたりの議論](https://github.com/open-telemetry/opentelemetry-proto/issues/567#issuecomment-2286565449) は当時活発で、ROM としてとても興味深かった記憶があります。そこから 2 年を経て、今年 2026 年の 3 月に [プロファイルのシグナルがアルファになったことが発表](https://opentelemetry.io/ja/blog/2026/profiles-alpha/) されました。

---

仕様はまだ [アルファ](https://opentelemetry.io/ja/docs/concepts/signals/profiles/) ではあるものの安定しつつありますが、実装についてはどうでしょう？

2024 年 3 月の [ブログ](https://opentelemetry.io/ja/blog/2024/profiling/) では、Elastic の eBPF エージェントの寄贈と、Splunk による .NET プロファイラーの寄贈の動きが紹介されていました。このうち Elastic の寄贈は、2024 年 6 月に [正式に受け入れられています](https://opentelemetry.io/ja/blog/2024/elastic-contributes-continuous-profiling-agent/)。公式メンテナーも錚々たる顔ぶれで、Datadog の同僚からもわたしが大ファンである [Felix](https://felixge.de/) さんが名を連ねており胸熱です。

さて、プロファイラーの実装としては、Elastic が寄贈したプロファイリングエージェントが基となり、eBPF の仕組みを使ったプロファイリングツールとして [opentelemetry-ebpf-profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) の開発が進められました。OTel Collector のなかに ebpf-profiler がレシーバー（`profiling`）として内蔵されており、以下のような YAML 定義で起動できます（[local.example.yaml](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/cmd/otelcol-ebpf-profiler/local.example.yaml)）。

```yaml
receivers:
  profiling:

exporters:
  otlp:

service:
  pipelines:
    profiles:
      receivers: [profiling]
      exporters: [otlp]
```

プロファイルのパイプラインは執筆段階でまだ feature gate の裏にあり、`service.profilesSupport` を有効にして起動します。また eBPF を使う都合上、root 権限（または `CAP_SYS_ADMIN`、`CAP_PERFMON`、`CAP_BPF` などの capability）が必要です。Kubernetes で動かす場合は `hostPID: true` と privileged（または必要な capability の付与）が前提になります。Linux カーネルは 5.10 以上が必要です。ただオーバーヘッドはとても小さく、CPU 1%、メモリ 250MB を上限としてテストされているようです（[README](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)）。ありがたいですね。

---

ちなみに、ebpf-profiler が内蔵されている OTel Collector のディストリビューション（[otelcol-ebpf-profiler](https://github.com/open-telemetry/opentelemetry-collector-releases/tree/main/distributions/otelcol-ebpf-profiler)）は個別のものが用意されています。中身の manifest を見るにノードエージェントとしてプロファイルを集めることに特化していて、`k8sattributes` や `resourcedetection` などのプロセッサーと、OTLP 系のエクスポーターに絞った構成のようです。
全部入り（本番利用非推奨）で知られている `contrib` ディストリビューションには内蔵されていないことに留意が必要です（なお、みんな大好き `OBI` レシーバーはあります）。なぜ contrib に `ebpf-profiler` が入っていないのか、その経緯は不明なので、有識者の方がいれば教えてください。

若干余談ですが、[OBI](https://opentelemetry.io/ja/docs/zero-code/obi/) は eBPF を使った計装ツールで、OTel Collector のレシーバーとしてすでに使えるようになっています。OBI の仕組みも面白いのですが、やや込み入るので、詳しいところは [とんぷーさん](https://x.com/ymotongpoo) の Zenn Books に委ねます。
https://zenn.dev/ymotongpoo/books/go-ebpf-primer/viewer/35-obi

---

いろいろ進んでいることがわかりましたが、まだピュアな eBPF プロファイラーを、クリティカルな本番ワークロードで使うことは [推奨されていません](https://opentelemetry.io/ja/blog/2026/profiles-alpha/)。ただ、本番での活用も出始めており、それがベンダーディストリビューションです。複数のベンダーがこれをベースとしたディストリビューションを展開しています。

- Elastic: 寄贈元であり、eBPF Profiler レシーバーを EDOT Collector に統合しています（[Get started with OpenTelemetry profiling](https://www.elastic.co/docs/solutions/observability/infra-and-hosts/get-started-with-otel-profiling)）。
- Grafana: Grafana Alloy の [`pyroscope.ebpf`](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/) が eBPF プロファイラーをベースにしています。また Pyroscope は、OTel の eBPF Profiler から [OTLP でプロファイルを受け取る](https://grafana.com/docs/pyroscope/next/configure-client/opentelemetry/ebpf-profiler/) こともできます。
- Datadog: [Full-Host Profiler](https://docs.datadoghq.com/profiler/enabling/full_host) を提供しています。

などなど、他にもあるかもですがパッと目についたものだけピックアップしています。なお、Datadog での活用については、以下のブログに書いたので貼っておきます。
https://zenn.dev/k6s4i53rx/articles/2026-advent-calendar-datadog-full-host-profiler

各社のエージェントに eBPF プロファイラーが組み込まれ、OTLP でのプロファイル収集が標準になっていく未来が楽しみですね！

---

ここまで聞いて、アプリケーション側のプロファイルはどうなのか、と気になった読者の方もいるでしょう。eBPF Profiler はプロセスの外側からホスト全体を見る、ホストプロファイル的な位置付けです。OpenTelemetry の [ドキュメント](https://opentelemetry.io/ja/docs/concepts/signals/profiles/) には、次のように書かれています。

> OpenTelemetry は、コード変更なしにほとんどの言語をプロファイリングできる Linux 向け eBPF ベースのプロファイリングエージェントを提供します。Java の JFR や Go の pprof のような組み込みのランタイムプロファイリングフレームワークに接続する言語固有のプロファイリング統合も、シグナルが成熟するにつれ利用可能になります。

つまり、まずは eBPF で広くカバーし、言語ごとのランタイムのプロファイラーとの統合はこれから、という段階と読み取れます。たとえば Go であれば pprof が持つ `goroutine` や `mutex` のプロファイルにも今後対応していくことを期待しています。ランタイム固有のプロファイルも OpenTelemetry で欲しいもんね。

## まとめ
OpenTelemetry のプロファイルについて、2026 年の Public Alpha を軸に、これまでの経緯と eBPF Profiler の現在地を徒然なるままに振り返ってみました。仕様の検討が始まってから約 4 年、Elastic の寄贈、Collector への統合、各社ディストリビューションの登場と、少しずつ着実に歩みが進んできたことを改めて感じます。

まだ Alpha ですが、今後の Beta、そして Stable に向けて、仕様の安定やアプリケーション側との連携などがさらに進んでいくことを一緒に楽しみにしましょう！

あとこのブログ執筆のためにドキュメントをさまざま読書してたんですが、OTel のドキュメント大体日本語訳されててスゲェとなりました。[docs-ja](https://github.com/open-telemetry/opentelemetry.io/tree/main/content/ja) なかたがた本当にありがとうございます！

明日は [@shioccii](https://x.com/shioccii) さんです！


