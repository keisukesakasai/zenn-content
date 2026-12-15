---
title: "OTel eBPF Profiler をベースにした、Datadog Full-Host Profiler とは"
emoji: "🎄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [Datadog,OpenTelemetry,Observability,eBPF,Xmas]
published: true
---

こんにちは 👋 Advent Calendar 2026 の 12/13 担当の逆井（さかさい）です。
https://qiita.com/advent-calendar/2026/datadog

2026 年も終わりに近づいてきましたが、みなさんプロファイルはもう使っていますか？
CPU やメモリのリソースコストがどこで発生しているかをコードレベルで探れるプロファイルは、パフォーマンス改善やコスト削減のための AI に食わせる良いフィードになります。

このブログでは、Datadog の Continuous Profiler に比較的新しく生えた **Full-Host Profiler** について書きます（執筆段階ではプレビュー）。OTel eBPF Profiler（後述）がベースになっているので OTel に興味のある方もぜひ目を通してください。

## Datadog のプロファイラーについて
以下は Datadog のプロファイラーの [ドキュメント](https://docs.datadoghq.com/profiler/) ですが、OpenTelemetry が出てきています。Datadog では、プロファイルを収集する方式が 2 つになりました。

1. アプリケーションにプロファイラーを入れる方式
2. ホスト全体に展開する方式（eBPF）

![](/images/2026-advent-calendar-datadog-full-host-profiler/docs-profiler.png =600x)
*ドキュメント上でも方式が 2 つに分かれている（2026/12/15 時点での見え方）*

1 つ目は従来からある方式で、Datadog のトレーサーライブラリ（`dd-trace-go` など）にプロファイラーが内包されていることが多いです。環境変数やコードで有効化すると、アプリケーションのプロセス内からプロファイルが収集されます。2 つ目が今回のメイントピックで、比較的新しい eBPF を活用してプロファイルを収集する方式です。

なお、2 つ目は執筆時点ではまだプレビューの扱いです[^1]。使える環境も限られているので、その点はご留意ください。

[^1]: 製品ページでは Product Preview、[ドキュメント](https://docs.datadoghq.com/profiler/enabling/full_host/)では Limited Availability と書かれています（2026 年 12 月時点）。無料トライアルが 14 日間用意されていて、その後も使う場合は担当チームへの相談が必要です。

## Datadog Full-Host Profiler とは
Full-Host Profiler は Datadog が開発をしている OTel の [eBPF Profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) ディストリビューションで、収集したプロファイルを OTLP で送ります。

OTel のプロファイルは、2022 年ごろに SIG が立ち上がり、仕様策定や実装が進められてきました。2024 年に Elastic が eBPF ベースのプロファイリングエージェントを OTel に寄贈し、これがいまの eBPF Profiler の原形となりました。Datadog も共同メンテナとして参画しています。

記憶に新しいかもしれませんが、2026 年 3 月に OTLP のプロファイル仕様が Public Alpha となりました。
https://opentelemetry.io/blog/2026/profiles-alpha/
ほかのプライマリーシグナルに比べるとまだ OTel では成熟し始めたシグナルですが、それを取り込む形で Datadog では Full-Host Profiler を提供しています。[これは eBPF Profiler のディストリビューションとして本番利用をサポートする位置付け](https://docs.datadoghq.com/profiler/enabling/full_host/?tab=datadogagent#:~:text=%E3%81%93%E3%82%8C%E3%82%89%E3%81%AE%E4%B8%8A%E6%B5%81%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E3%82%92%E5%9F%BA%E7%9B%A4%E3%81%A8%E3%81%97%E3%81%A6%E6%A7%8B%E7%AF%89%E3%81%95%E3%82%8C%E3%81%9FDatadog%E3%83%87%E3%82%A3%E3%82%B9%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AF%E3%80%81Datadog%E3%81%AB%E3%82%88%E3%81%A3%E3%81%A6%E6%9C%AC%E7%95%AA%E7%92%B0%E5%A2%83%E3%81%A7%E3%81%AE%E4%BD%BF%E7%94%A8%E3%81%8C%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88) です。OTel プロファイルがこのようにリアルワールドで活用され始めるのを見ることができて、オブザーバビリティ / OTel ファンとして大変喜ばしい限りです。

### 対応環境と、取れるプロファイル
現在は Kubernetes がサポートされています。EKS on Fargate や GKE Autopilot のように、ホストレベルの DaemonSet が使えない環境は対象外です。また、eBPF を使っているため収集できるプロファイルタイプは限られていて、現在は **CPU プロファイルのみ** が対象です。

とはいえ、うまみもあります。

- 各アプリケーションにプロファイラー（Datadog の場合はトレーサーライブラリ）を仕込むことなく、**横断的に CPU プロファイルを収集**できる
- アプリケーションに手を入れる余地がない、あるいは入れるのが手間なサードパーティ製品や OSS コンポーネントのプロファイルも、継続的に収集できる
- C / C++ / Rust / Go に加えて、JVM、Python、Ruby、PHP、Node.js、.NET など多くのランタイムが対象で、カーネルやシステムライブラリの中まで追える

## 実際に見てみよう
やってみます。デプロイ方法は、Datadog Agent と一緒に動かすパターンと、Agent なしで OTel のツールだけで動かすパターンがあり、それぞれ Helm と Operator の手順が公開されています。今回は GKE 上に Full-Host Profiler をデプロイしました。

デプロイすると、すぐにプロファイルが収集され始めて、サンプルの Go アプリのプロファイルも可視化されました。簡単です。

![](/images/2026-advent-calendar-datadog-full-host-profiler/full-host-profile.png =750x)
*Full-Host Profiler で収集した Go アプリ（`app`）の CPU プロファイル*

Go アプリはもちろん、同じノードで動いている `kubelet` や `containerd` のようなシステムコンポーネントまで、プロファイルが見えているのも面白いところです。

## アプリケーションのプロファイラーも見てみる
とはいえ、アプリケーションのランタイムで収集できるプロファイルも見たいところです。

同じ Go アプリには、Datadog のプロファイラーライブラリも計装しています。こちらで収集したプロファイルは、CPU に加えて次のようなタイプが選べます。

- ヒープ（Heap Live Size / Heap Live Objects）
- アロケーション（Allocated Memory / Allocations）
- Goroutine（goroutine / leaked goroutines）
- Mutex の競合時間
- Block（ブロックされた時間）

Goroutine や Mutex は、Go のランタイムの中の情報なので、外側からスタックを取る eBPF では突っつきにくいと考えられます。実際に画面でも、Goroutines は「GO PROFILER」の下にだけ並んでいました。手厚いです。

![](/images/2026-advent-calendar-datadog-full-host-profiler/go-profiler-types.png =750x)
*CPU Time の選択肢。Goroutines は Go のプロファイラー側にだけある*

さらに、トレースとの関連付けも違います。Datadog のブログでは、Full-Host Profiler では「どのリクエストがこのサンプルを生んだか」がまだ分からず、リクエスト単位の紐付けは優先度の高い機能と書かれていました[^2]。アプリケーションの文脈、つまりエンドポイントやトレースとの関連付けは、今のところプロファイラーライブラリのほうが得意です。

[^2]: [Datadog のブログ](https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context)によると、ホスト全体を見る方式は「カバレッジと一貫性」に強みがあり、代わりにアプリケーションの文脈が見えづらい、というトレードオフがあります。

## 共存させる
ここまでをまとめると、Full-Host Profiler は計装なしでノード上の全プロセスの CPU プロファイルが見られる一方、ヒープや Goroutine、トレースとの関連付けはアプリケーションのプロファイラーの出番、という棲み分けになりそうです。

なので、アプリケーションにライブラリを入れる余地と価値があるサービスでは、従来どおりプロファイラーを入れて、アプリケーションレイヤーのプロファイルも収集する。そして、痒いところ、手の届かないところ（サードパーティなど）には、猫の手として Full-Host Profiler を共存させる。これが良さそうだと思いました。

## まとめ
Full-Host Profiler を使うと、アプリケーションのチームが意識しなくても、トレーサーを差し込まずにホスト上のプロファイルを収集できます。しかも OTel ベースで、OTLP のプロファイルを扱えるのも今後が楽しみなポイントです。アルファやプレビューなので本番導入は慎重に、ですが、先に触っておく価値はあると思いました。2026 年も終わりますが、2027 年もプロファイラーを使って、AI へのフィードをしていきましょう！

明日は Komoken さんです！