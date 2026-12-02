# Yuya Hirata

LLMの推論基盤からRAG・AIエージェントまで、LLMシステムを作り、評価で改善しています。

## LLM推論基盤・OSS

- **[toolcall-serving-bench](https://github.com/yuya0408/toolcall-serving-bench)** — NVIDIA GPUで推論エンジンを選ぶときに見るべき点を、同じ8BモデルをL4 1台の上で5つの推論エンジンと量子化の組み合わせで動かし、実測で特定した。<br>
  速さの差を決めたのは、エンジンの違いより量子化の方式だった。
- **[vllm-mlx](https://github.com/waybarrios/vllm-mlx)**(OSS) — 推論エンジンの不具合2件(生成失敗時に空の応答を返す、会話の続きでキャッシュが効かない)を修正した。<br>
  [PR #825](https://github.com/waybarrios/vllm-mlx/pull/825) / [PR #871](https://github.com/waybarrios/vllm-mlx/pull/871)(どちらもマージ済み)
- 記事: [vLLM・SGLang・TensorRT-LLMをクラウドGPUで動かしたら、それぞれの個性が見えてきた](https://zenn.dev/yuya0408/articles/llm-serving-engines-on-l4)

## AIエージェントの遅れ・失敗を切り分ける

- **[agent-latency-tracer](https://github.com/yuya0408/agent-latency-tracer)** — 自作のエージェント・MCPサーバ・RAGをBedrock AgentCoreに載せ、OpenTelemetryの1本のトレースで遅れと失敗を切り分けた。<br>
  基盤に固有の問題6件を見つけ、切り分けの手順書にまとめた。

## 評価で選ぶ

- **[vlm-vs-yolo](https://github.com/yuya0408/vlm-vs-yolo)** — 汎用VLMと専用検出器(YOLO)を同じ評価セットで比べた。<br>
  YOLOの閾値が既定のままだとVLMが上に見えるが、閾値を選び直すと差は見えなくなる。記事: [前編](https://zenn.dev/yuya0408/articles/yolo-vs-vlm-background) / [後編](https://zenn.dev/yuya0408/articles/yolo-vs-vlm-evaluation-pitfall)
- **[gbrain-embedding-eval](https://github.com/yuya0408/gbrain-embedding-eval)** — 個人用RAGの埋め込みモデル6候補を、品質で足切りしてから速さで選び直した。<br>
  検索の精度(MRR)がほぼ倍になった。記事: [Zenn](https://zenn.dev/yuya0408/articles/gbrain-embedding-eval)
- 記事: [LLM-as-a-Judgeを使うときはバイアスに注意する](https://zenn.dev/yuya0408/articles/llm-as-judge-cutoff-not-ranking)

## MLモデルを運用に乗せる

- **[secom-defect-prediction](https://github.com/yuya0408/secom-defect-prediction)** — 半導体製造データの不良予測を、FastAPI+Dockerでの推論API化とドリフト監視まで作った。<br>
  リークを除いた実力に合わせて、使える範囲を決めた。記事: [考察編](https://zenn.dev/yuya0408/articles/secom-defect-analysis) / [実装編](https://zenn.dev/yuya0408/articles/secom-defect-serving) / [運用編](https://zenn.dev/yuya0408/articles/secom-defect-operations) ・ デモ: [Hugging Face Spaces](https://huggingface.co/spaces/yuya-h/secom-defect-demo)

## Links

[Zenn](https://zenn.dev/yuya0408)
