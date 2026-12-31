# ksip9012

LLM とデータ基盤を組み合わせて、「LLM の出力をどこまで信じてよいか」を正解のデータで測る小さなプロダクトを作っています。

## 作ったもの

### LLM の出力との比較として構造化データを作る（Step 1）

- [json-schema-mapper](https://github.com/ksip9012/json-schema-mapper): LLM を使わず、ファイル名から JSON Schema に沿った構造化データを作るルールベースのマッパー
- [llm-structured-output-extractor](https://github.com/ksip9012/llm-structured-output-extractor): Gemini API の Structured Output で、ファイル名を固定スキーマの構造化データに変換するマッパー
- [llm-json-extractor](https://github.com/ksip9012/llm-json-extractor): 自由入力のメモに合う JSON Schema を LLM に設計させ、そのスキーマで構造化データを抽出するツール

### PDF の統計表を LLM で読む（Step 2）

- [llm-pdf-table-extractor](https://github.com/ksip9012/llm-pdf-table-extractor): PDF の統計表を LLM でテーブルデータにし、統計局の Excel を正解として精度を測った

### 統計モデルと LLM を比べる（Step 3）

- [football-xg-vs-llm](https://github.com/ksip9012/football-xg-vs-llm): サッカーのシュートのゴール期待値（xG）を統計モデルで作り、LLM の予測と比べる

### AI と暮らしを回す（Step 7）

- [gtd-ai-partner](https://github.com/ksip9012/gtd-ai-partner): GTD の Markdown ワークスペースを土台に、Claude Code に秘書・トレーナー・メンターの役割を担ってもらうスキルとルールの一式

## その他のリポジトリ

LLM の学習とは別に作ったものです。

- [jma-api-forecast](https://github.com/ksip9012/jma-api-forecast): 気象庁の JSON API から週間予報データを取得して CSV/JSON に保存するツール
- [jma-scraper-observed](https://github.com/ksip9012/jma-scraper-observed): 気象庁の日別観測データをスクレイピングしてBigQueryに取り込むツール
- [get-psi-data-from-api](https://github.com/ksip9012/get-psi-data-from-api): PageSpeed Insights の API からデータを取得するプロジェクトです
- [asciifall](https://github.com/ksip9012/asciifall): The Matrix 風の落下文字アニメーション。Rust + crossterm 製のターミナルバイナリ。
- [agent-skills](https://github.com/ksip9012/agent-skills): Claude Code 用の自作 skill 集（GitHub の Issue・ブランチ・PR の運用と、プロジェクトの初期化）
- [dotfiles](https://github.com/ksip9012/dotfiles): 自分の dotfile をまとめておく
