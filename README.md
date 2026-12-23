# my_ai_learning_log

# AI (LLM) 専門家への52週ロードマップ — 週次計画

- **開始**: Week 1 = 2026/12/21（月）の週
- **前提**: 週 7〜10 時間。すべて無料リソース（PC と Google アカウントのみ必要）
- **運用ルール**:
  1. 毎週の「ターゲット」は成果物ベース（見れば達成が判定できるもの）
  2. 作ったものは GitHub の公開リポジトリに置く（= ポートフォリオ兼学習ログ）
  3. 2週連続で未達なら、先に進まず翌週をキャッチアップ週にする
- **参考文献はすべて末尾の References に番号付きで記載**（本文中は [n] で引用）

---

## フェーズ1: 使い手として極める（Week 1–8 / 2026/12/21–2027/2/14）

| 週 | 期間 | テーマ | 主教材 | 週末ターゲット |
|---|---|---|---|---|
| 1 | 12/21–12/27 | 環境構築と「AI 業務日誌」開始 | Claude.ai / ChatGPT / Gemini 無料枠に登録。GitHub アカウント作成 [1][2][3][17] | 3サービスで同じ業務タスク5件を実行し、出力差を記録した比較メモ（GitHub に公開） |
| 2 | 12/28–1/3 | プロンプトの基本構造 | Anthropic Prompt Engineering ドキュメント（Overview〜Be clear and direct）[4] | 自分の定型業務3つを「再利用可能なプロンプトテンプレート」化してリポジトリに保存 |
| 3 | 1/4–1/10 | 実例・ロール・XML構造化 | 同ドキュメント（Multishot / System prompts / XML tags）[4] + Learn Prompting 基礎編 [5] | テンプレートを few-shot + 構造化で改良し、改良前後の出力を並べた before/after 記録 |
| 4 | 1/11–1/17 | 思考の連鎖と長文処理 | 同ドキュメント（Chain of thought / Long context tips）[4] | 10ページ超の文書（契約書・仕様書等）を要約→Q&A させる手順書を完成 |
| 5 | 1/18–1/24 | Anthropic 公式演習コース前半 | anthropics/courses「Prompt Engineering Interactive Tutorial」Ch.1–5 [6] | 各章の演習を解いた Notebook を保存 |
| 6 | 1/25–1/31 | 同・後半 | 同 Ch.6–9 + Appendix [6] | 全章完了。学んだテクニック一覧を自分の言葉で1ページに整理 |
| 7 | 2/1–2/7 | AI の限界を知る | ハルシネーション・計算・最新情報の弱点を意図的に突くテスト設計。Microsoft「Generative AI for Beginners」Lesson 1–3 で概念整理 [7] | 「LLM が失敗するパターン集」10例（原因の仮説付き） |
| 8 | 2/8–2/14 | フェーズ1総仕上げ | — | 自分の業務1つを AI で半自動化した実例を文書化（手順＋プロンプト＋効果測定）。これがポートフォリオ第1号 |

**フェーズ1出口基準**: AI が得意/不得意なことを具体例付きで説明でき、業務プロンプト集が10本以上ある。

---

## フェーズ2: 作り手になる — Python と API（Week 9–20 / 2/15–5/9）

| 週 | 期間 | テーマ | 主教材 | 週末ターゲット |
|---|---|---|---|---|
| 9 | 2/15–2/21 | Python 入門①（関数・条件分岐） | Harvard CS50P Lecture 0–1 [8] | 講義2本視聴＋Problem Set 0–1 提出 |
| 10 | 2/22–2/28 | Python②（ループ・例外） | CS50P Lecture 2–3 [8] | Problem Set 2–3 完了 |
| 11 | 3/1–3/7 | Python③（ライブラリ・ユニットテスト） | CS50P Lecture 4–5 [8] | Problem Set 4–5 完了 |
| 12 | 3/8–3/14 | Python④（ファイルIO・正規表現） | CS50P Lecture 6–7 [8] | Problem Set 6–7 完了 |
| 13 | 3/15–3/21 | Python⑤（OOP・総仕上げ） | CS50P Lecture 8–9 + Final Project [8] | CS50P Final Project 提出（修了証取得） |
| 14 | 3/22–3/28 | はじめての LLM API 呼び出し | Google AI Studio で API キー取得、Gemini API クイックスタート [9][10] | コマンドラインから Gemini にテキストを送り応答を得る Python スクリプト |
| 15 | 3/29–4/4 | API 実用ツール第1号 | Gemini API docs（system instructions / chat）[10] | 「メール下書き生成 CLI ツール」完成・GitHub 公開 |
| 16 | 4/5–4/11 | 構造化出力と関数呼び出し | Gemini API（JSON mode / Function calling）[10] + DeepLearning.AI「Functions, Tools and Agents」[11] | 自由文から予定情報を JSON 抽出するツール完成 |
| 17 | 4/12–4/18 | ローカル LLM | Ollama インストール、Llama / Gemma 系モデル実行 [12] | ローカルモデルと API モデルの品質・速度比較レポート |
| 18 | 4/19–4/25 | 複数プロバイダ対応 | Groq 無料枠 [13] | 同一プロンプトを Gemini / Groq / Ollama に投げて比較する小ツール |
| 19 | 4/26–5/2 | Web UI を付ける | Streamlit 公式チュートリアル（無料）[14] | 週15のツールをブラウザ UI 化（ローカル動作で可） |
| 20 | 5/3–5/9 | フェーズ2総合プロジェクト | — | 「自分の業務課題を解く LLM アプリ」を1本完成（UI＋構造化出力）。README に設計説明を書く |

**フェーズ2出口基準**: API ドキュメントを読んで動くツールを自力で作れる。公開リポジトリ5本以上。

---

## フェーズ3: 中身を理解する（Week 21–34 / 5/10–8/15）

| 週 | 期間 | テーマ | 主教材 | 週末ターゲット |
|---|---|---|---|---|
| 21 | 5/10–5/16 | LLM 全体像 | Karpathy「Deep Dive into LLMs like ChatGPT」(3.5h) [15] | 動画完走＋「LLM ができるまで」を図解1枚に自分でまとめる |
| 22 | 5/17–5/23 | NN の直感 | 3Blue1Brown Neural networks シリーズ（Transformer/Attention 回含む）[16] | Attention の仕組みを人に説明する3分メモ |
| 23 | 5/24–5/30 | 逆伝播をコードで① | Karpathy「Zero to Hero」#1 micrograd [17] | micrograd を写経でなく自分で再実装 |
| 24 | 5/31–6/6 | 言語モデル最小版 | Zero to Hero #2 makemore Part 1 [17] | bigram モデルを動かし loss の意味を説明できる |
| 25 | 6/7–6/13 | MLP 言語モデル | Zero to Hero #3 [17] | makemore MLP 版を Colab [18] で再現 |
| 26 | 6/14–6/20 | 学習の安定化 | Zero to Hero #4 (BatchNorm) [17] | 演習完了＋学習曲線のスクリーンショット記録 |
| 27 | 6/21–6/27 | 逆伝播を手で追う | Zero to Hero #5 (Backprop Ninja) [17] | 手計算課題を完了 |
| 28 | 6/28–7/4 | WaveNet 的構造 | Zero to Hero #6 [17] | 演習完了 |
| 29–30 | 7/5–7/18 | **GPT をゼロから作る** | Zero to Hero #7「Let's build GPT」[17] | nanoGPT 相当を自分の手で完成させ、シェイクスピア風テキスト生成に成功 |
| 31 | 7/19–7/25 | トークナイザ | Zero to Hero #8「Let's build the GPT Tokenizer」[17] | BPE トークナイザを実装。日本語トークン化の非効率を実験で確認 |
| 32 | 7/26–8/1 | HF エコシステム | Hugging Face LLM (NLP) Course Ch.1–3 [19] | pipeline / transformers ライブラリで推論できる |
| 33 | 8/2–8/8 | ファインチューニング体験 | HF Course Ch.3 + Unsloth 公式ノートブック [19][20] | Colab 無料 GPU で小型モデルを LoRA ファインチューニングし、before/after を記録 |
| 34 | 8/9–8/15 | フェーズ3総仕上げ | — | 技術ブログ記事「GPT をゼロから作って理解したこと」を公開（Zenn/Qiita 等、無料） |

**フェーズ3出口基準**: Transformer・学習・トークナイザを「作ったことがある」状態で説明できる。

---

## フェーズ4: 専門家の実務スキル（Week 35–46 / 8/16–11/7）

| 週 | 期間 | テーマ | 主教材 | 週末ターゲット |
|---|---|---|---|---|
| 35 | 8/16–8/22 | 埋め込みとベクトル検索 | DeepLearning.AI「Embeddings」系 short course [11] | 手元文書を埋め込み→類似検索するスクリプト |
| 36 | 8/23–8/29 | RAG 基礎 | DeepLearning.AI RAG 系 short course [11] | 自分の文書群に答える最小 RAG 完成 |
| 37 | 9/6週前 8/30–9/5 | RAG 品質改善 | チャンク設計・検索評価の実験 | チャンクサイズ3条件×質問20問の精度比較表 |
| 38 | 9/6–9/12 | RAG 完成版 | — | ドメイン文書 QA ボット公開（ポートフォリオ主力候補） |
| 39 | 9/13–9/19 | エージェント設計原則 | Anthropic「Building Effective Agents」[21] + HF Agents Course Unit 1 [22] | workflow と agent の使い分け基準を1ページに整理 |
| 40 | 9/20–9/26 | エージェント実装① | HF Agents Course Unit 1–2 [22] | ツール（検索・計算）を呼ぶエージェント完成 |
| 41 | 9/27–10/3 | MCP | Model Context Protocol 公式ドキュメント＋チュートリアル [23] | 自作 MCP サーバー1本（例: 社内文書検索やローカルファイル操作） |
| 42 | 10/4–10/10 | エージェント実装② | HF Agents Course 残り＋最終課題 [22] | コース修了証取得 |
| 43 | 10/11–10/17 | 評価 (Evals) ① | Hamel Husain「Your AI Product Needs Evals」[24] | 週38の RAG ボットにテストケース30問の評価セット作成 |
| 44 | 10/18–10/24 | 評価② LLM-as-judge | 同記事の judge 設計部分 [24] | 自動評価パイプライン（スコア付きレポート出力）完成 |
| 45 | 10/25–10/31 | 改善サイクル | — | 評価スコアを根拠に RAG ボットを改善し、スコア向上を数値で示す |
| 46 | 11/1–11/7 | フェーズ4総仕上げ | — | 「評価付き RAG エージェント」一式を README 完備で公開＋解説記事 |

**フェーズ4出口基準**: RAG・エージェント・評価を「数値で品質を語れる」レベルで一式持っている。

---

## フェーズ5: ビジネス化（Week 47–52 / 11/8–12/19）

| 週 | 期間 | テーマ | 主教材 | 週末ターゲット |
|---|---|---|---|---|
| 47 | 11/8–11/14 | 課題発見 | YC Startup School（無料動画）[25] | 自分のドメイン知識×AI で解ける課題を10個リスト化し3個に絞る |
| 48 | 11/15–11/21 | 顧客ヒアリング | 同（How to Talk to Users 回）[25] | 想定顧客5人に課題ヒアリング実施、記録作成 |
| 49 | 11/22–11/28 | MVP 構築① | これまでの全スキル＋コーディングエージェント活用 | MVP のコア機能が動く |
| 50 | 11/29–12/5 | MVP 構築② | — | 2〜3人に実際に使ってもらいフィードバック取得 |
| 51 | 12/6–12/12 | 改善と提供形態の決定 | — | フィードバック反映。受託/ツール販売/コンサルのどれで行くか決定 |
| 52 | 12/13–12/19 | 1年の総括と営業開始 | — | ポートフォリオサイト整理＋最初の見込み客への提案書1本送付 |

---

## References（すべて無料）

1. Claude (Anthropic) — https://claude.ai
2. ChatGPT (OpenAI) — https://chatgpt.com
3. Gemini (Google) — https://gemini.google.com
4. Anthropic, "Prompt Engineering Overview" (公式ドキュメント) — https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
5. Learn Prompting (無料オンライン教材) — https://learnprompting.org
6. Anthropic, "anthropics/courses" (GitHub, 公式演習コース) — https://github.com/anthropics/courses
7. Microsoft, "Generative AI for Beginners" (GitHub) — https://github.com/microsoft/generative-ai-for-beginners
8. Harvard University, "CS50's Introduction to Programming with Python" — https://cs50.harvard.edu/python/
9. Google AI Studio — https://aistudio.google.com
10. Google, Gemini API Documentation — https://ai.google.dev/gemini-api/docs
11. DeepLearning.AI, Short Courses (無料) — https://www.deeplearning.ai/short-courses/
12. Ollama — https://ollama.com
13. Groq Cloud (無料枠) — https://console.groq.com
14. Streamlit Documentation — https://docs.streamlit.io
15. Andrej Karpathy, "Deep Dive into LLMs like ChatGPT" (YouTube) — https://www.youtube.com/watch?v=7xTGNNLPyMI
16. 3Blue1Brown, "Neural networks" シリーズ — https://www.3blue1brown.com/topics/neural-networks
17. Andrej Karpathy, "Neural Networks: Zero to Hero" — https://karpathy.ai/zero-to-hero.html
18. Google Colab (無料 GPU) — https://colab.research.google.com
19. Hugging Face, "LLM Course" — https://huggingface.co/learn/nlp-course
20. Unsloth (無料ファインチューニングノートブック) — https://docs.unsloth.ai
21. Anthropic, "Building Effective Agents" — https://www.anthropic.com/research/building-effective-agents
22. Hugging Face, "AI Agents Course" — https://huggingface.co/learn/agents-course
23. Model Context Protocol 公式ドキュメント — https://modelcontextprotocol.io
24. Hamel Husain, "Your AI Product Needs Evals" — https://hamel.dev/blog/posts/evals/
25. Y Combinator, Startup School (無料) — https://www.startupschool.org

---

## 進捗管理のしかた

- この計画ファイルの各週に `✅ / ⏳ / ❌` を追記して運用する
- 毎週日曜に「今週のターゲット達成したか」を1行で記録
- 未達2週連続 → 次週はキャッチアップ週（新規教材に進まない）
- 3ヶ月ごと（Week 13 / 26 / 39）に計画自体を見直す。LLM 界隈は変化が速いため、教材の鮮度を Claude に確認させること
