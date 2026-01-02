# INSTRUCTION_JAVA_TO_CPP.md

Java → C++20 Porting Instructions (Creative Coding, DSP, Real-time Control)
Target: macOS (Apple Silicon/Intel), Linux (Jetson/Orin), Windows
Language: **C++20 (Strict)**
Runtimes: openFrameworks / JUCE / Cycling ’74 Max SDK (Min-API) / TouchDesigner (C++ CHOP) / **Python (nanobind)**
Primary Protocol: OSC / LSL (LabStreamingLayer) / Shared Memory / JSONL
AI Coding Agents: Claude Code / Codex / Gemini CLI
Owner: Daito Manabe

---

## 0. Task Levels
*   **MUST**：これが欠けると再利用可能な基盤にならない、または現場投入で破綻する（AIは絶対遵守）
*   **RECOMMENDED**：品質・安定性・横展開性が大きく上がる（基本採用）
*   **GENERALLY**：一般的にやるべき（後で保守コストとして回収される）
*   **OPTIONAL**：状況次第（価値が出るケースだけ採用）

---

## 1. Goal and Philosophy

### 1.1 Goal: Porting is not Translation
目的は、複数作品・複数案件で使い回せる **Modern C++20 資産（Core + Protocol + Tests）** を作ること。
特に **AI (Python) と Real-time (C++) の境界を限りなく低くする** ことを目指す。

*   **MUST**
    *   Javaの構造ではなく「契約（Input/Output/Invariant）」を移植する
    *   **C++20 Concepts** を活用し、テンプレートの要件をコードで明示する（AIの誤実装を防ぐ）
    *   Coreライブラリは **Headless**（GUI/Windowシステムに依存しない）設計とする

### 1.2 Determinism First (Reproducibility)
*   **MUST**
    *   **Time Injection**: 時間は必ず引数 `ticks` (int64) として渡す。内部で `std::chrono` を呼ばない
    *   **Random Injection**: 乱数シードまたは生成器自体を外部から注入可能にする
    *   **No Magic Numbers**: 座標系や定数は `IR_SCHEMA.md` で定義し、ハードコードしない

### 1.3 Universal Adapter Design (Python is an Adapter)
I/Oだけでなく、言語バインディングも「アダプタ」として扱う。

*   **MUST**
    *   **Core**: Pure C++20 (Standard Library Only, No Framework Headers)
    *   **Adapter A (AI/Test)**: Python Bindings (**nanobind** for NumPy interop)
    *   **Adapter B (Control)**: CLI (JSONL for Agents/Pipe)
    *   **Adapter C (Runtime)**: OSC / LSL / TouchDesigner / Max

---

## 2. AI Agent Bridge & Introspection (Crucial)

AIエージェントが、ソースコードを読まずともバイナリの仕様を理解し、制御スクリプトを自動生成できる仕組みを組み込む。

### 2.1 Self-Description API (Reflection)
C++プログラム自身が、自身の仕様をJSONで出力できるようにする。

*   **MUST**
    *   コマンド `{"cmd": "describe_api"}` （またはCLI `--schema`）を実装する
    *   このコマンドに対し、以下のJSONスキーマ情報を返す：
        *   **commands**: 利用可能なコマンド一覧
        *   **params**: パラメータ名、型、範囲(min/max)、単位
        *   **inputs**: 期待される入力データ形式（Tensor shape等）
    *   *効果：AIはこの出力を読むことで、自律的に正しいPython制御コードを生成できる（Hallucination防止）*

### 2.2 Python-Native Integration
OSCやJSONLのパースコストを回避し、AIモデル（PyTorch）や解析と直結する。

*   **MUST**
    *   **nanobind** を使用して Core を Python モジュールとしてビルドするターゲットを追加する
    *   `std::span<float>` を受け取るAPIにし、Python側からは `numpy.array` をゼロコピーで渡せるようにする
    *   *理由: これにより大量のセンサーデータやTensorをリアルタイムにC++へ注入し、AI側でテスト・学習が可能になる*

### 2.3 Structural Logging
*   **MUST**
    *   ログは人間用と機械用を分ける。機械用は **JSON Lines** 形式で出力する
    *   エラー時は `{"error": "...", "source": "file:line"}` を含め、AIがログからバグ箇所を特定できるようにする

---

## 3. Safety Curtain & Hardware Abstraction

ドローン、ロボットアーム、高出力レーザー等を制御する場合の物理的安全装置。

### 3.1 Safety Curtain (Output Limiter)
*   **MUST**
    *   Coreの出力段に、必ず **"Safety Curtain"** レイヤを設ける
    *   物理限界（速度・加速度・可動域・輝度）をハードコードでクランプする
    *   AIや外部入力がどんな異常値（NaN/Inf）を送っても、Safety Curtain で遮断されることを保証する

### 3.2 Simulation Mode
*   **MUST**
    *   実機がなくても動作する **Mock Interface** を用意する
    *   AIエージェントが CI/CD 上でシミュレーションを実行し、Safety Curtain が作動しないことを検証できるようにする

---

## 4. Protocols & Data Exchange

### 4.1 Control Plane (OSC / LSL)
*   **OSC**: 一般的な制御パラメータ（`/cmd/set_param` 等）
*   **LSL (LabStreamingLayer)**: 生体信号（EEG/EMG）、高精度タイムスタンプが必要な時系列データ用
    *   *Rhizomatiks要件: 異なるPC間でのマイクロ秒単位の同期が必要な場合に必須*

### 4.2 Data Plane (Shared Memory)
*   **Shared Memory**: 画像、点群、3Dモデルデータ用
    *   TouchDesigner/oF間連携では Spout/Syphon または Shared Memory (Boost.Interprocess / POSIX shm) を使用
    *   OSC Blobによる大容量転送は避ける

---

## 5. Core Design Rules (Modern C++20)

### 5.1 Internal Representation & Types
*   **MUST**
    *   **`std::span`**: ポインタ+サイズ渡しを全廃。配列アクセスは必ずこれを使う
    *   **`std::format`**: 文字列構築に使用（`sprintf`禁止）
    *   **`std::source_location`**: ログ出力時に使用（デバッグ情報）
    *   **`std::atomic`**: スレッド間通信用（安易な `mutex` 禁止）

### 5.2 Memory & Real-time Safety
*   **MUST**
    *   **Handle Pattern**: オブジェクトはポインタではなく「整数ID」で管理し、`std::vector` プールに格納する
        *   *理由: IDであればJSON/OSCでそのまま扱え、シリアライズも容易*
    *   **No Exceptions in Process Loop**: `process()` / `tick()` 内での例外送出禁止。エラーは `std::optional` 等で返す
    *   **No Allocation in Process Loop**: メインループ内での `new`, `malloc` 禁止

---

## 6. Target Specifics (Manabe Workflow)

### 6.1 TouchDesigner (C++ CHOP)
*   **RECOMMENDED**
    *   Coreの状態を `CHOP` インスタンスに持たせ、`execute()` 関数内で Core の `tick()` を呼ぶシンプルな構成にする
    *   パラメータ変更は `getParInt`/`getParDouble` から `set_param` へマッピングする

### 6.2 Max / MSP (min-api)
*   **RECOMMENDED**
    *   `min-api` ラッパーを使用し、Coreには一切Max依存コードを入れない

---

## 7. Deliverables

*   **MUST**
    1.  **Core Library**: Pure C++20 (CMake target)
    2.  **Python Module**: `nanobind` extension (for AI & Analysis)
    3.  **CLI Tool**: JSONL I/O (with `--schema` support)
    4.  **Golden Tests**: Python script verifying C++ Core via `nanobind`

---

## 8. First Actions (Execution Order)

この順序は、AIエージェントが自律的に作業を進めるために最適化されている。

1.  **MUST**: リポジトリ作成 & CMake設定
    *   `set(CMAKE_CXX_STANDARD 20)`
    *   `nanobind` のセットアップ
2.  **MUST**: プロトコル & Schema 定義 (`describe_api` 実装)
3.  **MUST**: Deterministic Core 実装
4.  **MUST**: Python Test (Golden Data Verification)
    *   PythonからCoreをimportし、入力を入れて出力を検証するスクリプトを書く

---

## Appendix: AI Agent System Prompt

Coding Agent (Claude/Codex) に渡す際の冒頭指示：

> **SYSTEM PROMPT: C++20 Real-time System Architect (Manabe/Rhizomatiks Context)**
>
> You are porting Java DSP/Control code to Modern C++20.
> **Critical Rules:**
> 1.  **Strict C++20**: Use `std::span`, `std::format`, `concepts`.
> 2.  **Introspection**: Implement a `describe_api()` function that returns a JSON schema of all commands.
> 3.  **Python First**: Design the Core to be wrapped easily by `nanobind` (pass data via `std::span`).
> 4.  **Safety Curtain**: Always implement an output limiter layer to protect physical hardware.
> 5.  **No Exceptions**: Never throw in the real-time processing loop. Return error codes.
> 6.  **Handle Pattern**: Use integer IDs for object management, not raw pointers.