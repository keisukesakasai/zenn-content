---
title: "OpenTelemetry eBPF Profiler を触ってみる（仮）"
emoji: "🔥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [OpenTelemetry,eBPF,Profiling,Observability,Kubernetes]
published: false
---

こんにちは 👋 逆井（さかさい）です。

<!-- TODO: 書き出し。なぜ今 eBPF Profiler なのか、一言で -->

このブログでは、OpenTelemetry の [eBPF Profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) について書きます。

<!-- 関連記事: Datadog Full-Host Profiler の記事（2026-advent-calendar-datadog-full-host-profiler）から、リンクを張る -->

## OTel のプロファイルシグナルの現在地
<!-- TODO: プロファイルシグナルの仕様状況（Public Alpha など）。事実関係は公式ブログで要確認 -->
<!-- https://opentelemetry.io/blog/2026/profiles-alpha/ -->

## eBPF Profiler とは
<!-- TODO: 由来（Elastic の寄贈）、何ができるか、仕組みの概要 -->
<!-- - 計装なしでホスト全体のプロファイルを取れる -->
<!-- - 対応ランタイム（C/C++/Rust/Go/JVM/Python/Ruby/PHP/Node.js/.NET など） -->
<!-- - 取れるプロファイルタイプ（現状は CPU） -->

## 動かしてみる
<!-- TODO: 環境（k8s など）、デプロイ方法、Collector 設定 -->
<!-- TODO: スクリーンショットは images/otel-ebpf-profiler/ に置いて ![](/images/otel-ebpf-profiler/xxx.png =750x) で貼る -->

## 見えたもの
<!-- TODO: フレームグラフ、システムコンポーネントまで見える点など -->

## 制約と、向いているケース
<!-- TODO: アプリケーションの文脈（トレースとの関連付け）、取れないプロファイルタイプ、権限（privileged）など -->

## まとめ
<!-- TODO -->
