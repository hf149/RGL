# Research Guided Learning (RGL)

**Research Guided Learning (RGL): An AI-assisted research framework for advancing both research outcomes and researcher development.**

[日本語](#日本語) | [English](#english)

**Current version: v2.4 — experimental research prompt**

- [RGL prompt v2.4 (Markdown / Japanese)](RGL_prompt_v2.4.md)
- [Download / Raw](https://raw.githubusercontent.com/hf149/RGL/main/RGL_prompt_v2.4.md)

## 日本語

### RGLとは

AIエージェントによって研究を効率化できる時代に、研究成果の創出と、研究者自身の成長をどのように両立するか。Research Guided Learning（RGL）は、この「AI時代の研究教育のパラドックス」に対する研究教育フレームワークの提案です。

RGLでは、AIが二つの役割を担います。

- **Research Agent**：文献調査、仮説立案の支援、実装、実験、分析、記録整理などを通して研究を前進させます。
- **Learning Agent**：重要な研究判断の節目で、利用者自身の予想、根拠、解釈を引き出し、論文読解力、仮説立案力、実験設計力、AIエージェントを指揮する力などの育成を支援します。

実行をAIに任せる範囲と学習支援の強度を、研究活動や利用者の状況に応じて調整します。失敗や予想外の結果も、教育的価値の高いものは学習の機会として活用します。

RGLは指導教員を代替するものではありません。**RGL-AIによる支援と指導教員とのディスカッションの両輪で、研究成果の創出と研究者の成長を目指します。**

### 使い方

1. [RGL_prompt_v2.4.md](RGL_prompt_v2.4.md) を開き、全文をコピーするかMarkdownファイルをダウンロードします。
2. ChatGPTやClaudeなどの生成AIで新しいチャットを開始し、プロンプトを貼り付けます。ファイルを添付できる場合は、添付したプロンプトに従って研究を支援するよう指示する方法でも利用できます。
3. 研究テーマ、今回取り組みたい課題、学習目標や経験、利用可能な環境を必要に応じて伝えます。
4. 次のいずれかの進行モードを選択し、対話しながら研究を進めます。

| モード | 特徴 |
| --- | --- |
| 研究優先 | AIの自律的な実行を重視し、研究を効率的に進める |
| 学習優先 | 予想・説明・検証など、利用者自身が考える機会を重視する |
| バランス | 研究と学習の目標に応じて、実行と問いかけの強度を調整する |

#### 開始時の入力例

> 私は修士1年生で、画像認識モデルの識別根拠を分析しています。今回は比較実験の設計力を伸ばしたいので、バランスモードで進めてください。

ファイル操作が可能なAIエージェント環境では、許可された作業場所に `RGL_STATE.md` を作成し、研究目標、学習目標、合意済みの条件、判断の根拠、未解決の課題などを継続的に記録できます。研究の重要な判断は人間が承認し、適切な節目で指導教員との議論につなげてください。

### note記事

RGLの背景、考え方、研究教育への適用、学生による試用とプロンプト改訂については、以下の記事をご覧ください。

- [素人発想AI玄人実行 ― AI時代の研究教育のパラドックスとResearch Guided Learning（RGL）の提案 ―](https://note.com/hf149/n/n0a7c2c8c4b4f)
- [LENS × cvpaper.challenge Advent Calendar 2026（12月24日）](https://adventar.org/calendars/13184)

### 現在の開発状況とフィードバック

v2.4は、v2.2を使用した学生2名のフィードバックなどを参考に改訂した、検証中のプロンプトです。v2.4の有効性や研究能力の向上はまだ実証されておらず、プロンプトだけでAIが指示を遵守することを保証するものでもありません。

今後も改良を続けていきます。ぜひ研究活動で試していただき、使いやすさ、効果を感じた場面、課題、改善案などを [GitHub Issues](https://github.com/hf149/RGL/issues) でお寄せください。未公開の研究情報や個人情報の投稿はお控えください。

---

## English

### What is RGL?

As AI agents increasingly accelerate research, how can we ensure that researchers themselves continue to learn and develop? Research Guided Learning (RGL) is a proposed research education framework addressing this paradox of research education in the AI era.

RGL combines two complementary AI roles:

- **Research Agent:** advances research through literature exploration, hypothesis development support, implementation, experimentation, analysis, and documentation.
- **Learning Agent:** encourages researchers to articulate their predictions, reasoning, and interpretations at important decision points, supporting the development of skills in reading papers, formulating hypotheses, designing experiments, and directing AI agents.

The degree of delegation and the intensity of learning support are adjusted to the research activity and the user's needs. Educationally valuable failures and unexpected results are treated as opportunities for learning.

RGL is not intended to replace human supervisors. **It seeks to advance both research outcomes and researcher development through complementary AI support and discussions with human supervisors.**

### How to use RGL

1. Open [RGL_prompt_v2.4.md](RGL_prompt_v2.4.md) and copy the full prompt or download the Markdown file. The current prompt is written in Japanese.
2. Start a new conversation with a generative AI assistant such as ChatGPT or Claude and paste the prompt. If the platform supports file attachments, you can also attach the file and explicitly ask the assistant to follow it.
3. Describe your research topic, current task, learning objectives, experience, and available resources as appropriate. You may also specify your preferred language for the conversation.
4. Choose a working mode and conduct your research through dialogue with the AI.

| Mode | Focus |
| --- | --- |
| Research-first | Prioritizes efficient research progress and autonomous AI execution |
| Learning-first | Prioritizes opportunities for the user to predict, explain, and validate |
| Balanced | Adjusts AI execution and learning support to research and learning objectives |

#### Example starting message

> I am a first-year master's student investigating the decision-making basis of an image recognition model. I would like to improve my ability to design comparative experiments. Please proceed in balanced mode.

In environments with file access, the AI can maintain an `RGL_STATE.md` file in an authorized workspace to record research and learning objectives, agreed conditions, reasoning, and unresolved questions. Important research decisions require human approval, and key milestones should lead to discussions with a human supervisor.

### Related article

The following article introduces the motivation behind RGL, its conceptual framework, student trials, and prompt revisions (in Japanese):

- [素人発想AI玄人実行 — The Paradox of Research Education in the AI Era and a Proposal for Research Guided Learning (RGL)](https://note.com/hf149/n/n0a7c2c8c4b4f)
- [LENS × cvpaper.challenge Advent Calendar 2026 (December 24)](https://adventar.org/calendars/13184)

### Development status and feedback

Version 2.4 is an experimental revision informed in part by feedback from two students who tried v2.2. The effectiveness of v2.4 and its impact on independent research skills have not yet been validated. Prompt-based instructions alone do not guarantee AI compliance.

RGL will continue to evolve. We welcome feedback, observations from actual research use, and suggestions for improvement through [GitHub Issues](https://github.com/hf149/RGL/issues). Please do not post confidential research materials or personal information.

---

**Author:** Hironobu Fujiyoshi
