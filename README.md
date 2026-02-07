# AnalogCoder 專案導讀 + 程式執行路徑追蹤

---

## 一、一頁總覽 (TL;DR)

**AnalogCoder 是什麼？**  
用「自然語言描述電路」→ LLM 產生 **Python（PySpice）程式碼** → 自動跑模擬、做四層檢查 → 有錯就把錯誤訊息丟回 LLM 重生成，直到通過或超過重試次數。成功的基本電路可存成 **circuit tool library**，之後設計複合電路（振盪器、積分器、PLL 等）時先由 LLM 檢索要用哪些子電路，再組進 prompt 一起生成。

**你要怎麼跑？**  
在專案根目錄執行：
```bash
python gpt_run.py --task_id=1 --api_key="YOUR_OPENAI_API_KEY" --num_per_task=1
```
- 入口是 `gpt_run.py`，`main()` 讀 `problem_set.tsv`，對指定 `task_id` 呼叫 `work()`。
- `work()`：組 prompt（從 `prompt_template.md`）→ 呼叫 OpenAI → 從回覆抽出程式碼 → 寫成 `.py` → `run_code()` 跑模擬 → `check_netlist()` / `check_function()` 等檢查 → 失敗就組 `new_prompt`（用 `execution_error.md` / `simulation_error.md` 等）再呼叫 LLM，最多重試 `num_of_retry` 次（預設 3）。

**三個核心對應到哪？**  
1. **Feedback-enhanced flow**：`gpt_run.py` 的 `run_code()`、`check_netlist()`、DC sweep、`check_function()`，錯誤訊息用 `execution_error.md` / `simulation_error.md` 與程式內字串組好塞回 `messages`。  
2. **Circuit tool library**：成功電路由 `write_all_library.py` 轉成 `subcircuit_lib/p{N}_lib.py` + `lib_info.tsv`；複合電路用 `get_retrieval()`（LLM 選子電路 ID）→ `get_subcircuits_info` / `get_call_info` 塞進 `prompt_template_complex.md`。  
3. **Benchmark**：24 個 task 在 `problem_set.tsv`，testbench 在 `problem_check/*.py`，參考解答在 `sample_design/p1.py`～`p24.py`，評測 pass@k 靠多次跑 `gpt_run.py` 不同 `it` 統計。

---

## 二、A. 資料定位

### A1) Repo 是否存在與專案根目錄

- **Repo 已存在**於工作區：`c:\Users\paul7\AnalogCoder`
- **專案根目錄**即為該資料夾，特徵包括：
  - `README.md`：說明、安裝、Quick Start、Benchmark、Full Tutorial
  - `gpt_run.py`：主程式入口（argparse + `if __name__ == "__main__": main()`）
  - `problem_set.tsv`：24 個 task 描述
  - `environment.yml`：conda 環境
  - `prompt_template.md`、`problem_check/`、`sample_design/`、`subcircuit_lib/`

若日後要從頭 clone（README 註明此 repo 已停止更新，建議用新 repo）：
```bash
git clone https://github.com/laiyao1/AnalogCoder
cd AnalogCoder
```
專案根目錄就是 clone 後的 `AnalogCoder` 資料夾。

---

## 三、B. 專案總覽

### B1) 目錄結構（2～3 層）與用途

```
AnalogCoder/                          # 專案根目錄
├── gpt_run.py                        # 主入口：LLM 呼叫、產生碼、跑碼、檢查、feedback 迴圈
├── write_all_library.py              # 從已成功設計（gpt3p5/gpt4/gpt4o 下）建 subcircuit_lib + lib_info.tsv
├── problem_set.tsv                   # Benchmark：24 個 task（Id, Level, Circuit, Input, Output, Type, Submodule Name）
├── lib_info.tsv                      # Tool library 規格表：Id, Type, Av(dB), Com Av(dB), Vin Phase, Voltage Bias
├── prompt_template.md                # 基本電路用 prompt（[TASK]/[INPUT]/[OUTPUT]）
├── prompt_template_complex.md        # 複合電路用 prompt（含 [SUBCIRCUITS_INFO]/[NOTE_INFO]/[CALL_INFO]）
├── prompt_template_wo_*.md           # 消融：無 context / 無 chain-of-thought 等
├── prompt_template_ngspice.md        # 使用 ngspice 時之 prompt
├── retrieval_prompt.md               # 由 write_all_library 或手動填表生成，給 LLM 選子電路 ID
├── retrieval_prompt_template.md      # retrieval 的模板（[TABLE]、[TASK]）
├── execution_error.md                # 執行錯誤時塞回 LLM 的模板（[ERROR]）
├── simulation_error.md               # 浮接節點等模擬錯誤模板（[NODE]）
├── environment.yml                   # conda 環境（Python, PySpice 1.5, openai, 等）
├── README.md
├── problem_check/                    # 各類電路的「功能檢查」testbench
│   ├── Amplifier.py                  # 放大器：OP、AC 增益、相位
│   ├── Inverter.py                   # 反相器：Vin=0/5 時 Vout 是否反相且擺幅≥1V
│   ├── CurrentMirror.py              # 電流鏡
│   ├── Opamp.py                      # 運算放大器：差模/共模增益、相位
│   ├── Oscillator.py, PLL.py, VCO.py # 振盪器、PLL、VCO
│   ├── Integrator.py, Differentiator.py, Adder.py, Subtractor.py, Schmitt.py
│   └── ...
├── sample_design/                    # 24 個 task 的參考解答（可手動跑驗證環境）
│   ├── p1.py .. p24.py
│   ├── subcircuits/                  # 複合電路用到的子電路實作（opamp, diffop, ring_vco, ...）
│   └── test_all_sample_design.py     # 依序跑 p1..p24，全過印 "All tasks passed"
├── subcircuit_lib/                   # Circuit tool library：p1_lib.py .. p15_lib.py（SubCircuitFactory）
└── （執行時產生）gpt3p5/, gpt4o/, gpt4/ 等  # 依 model 存輸出：p{task_id}/{it}/ 下為 .py、_op.txt、_netlist.sp、_success.py 等
```

### B2) 整體流程 Mermaid 與白話

```mermaid
flowchart TB
    subgraph input["輸入"]
        T[Design Task 描述]
        T --> PS[problem_set.tsv]
    end

    subgraph basic["基本電路 1–15"]
        P[Design Prompt\nprompt_template.md]
        LLM1[LLM 產生 Python]
        GEN[寫出 circuit.py]
        SIM[run_code: 執行 + OP]
        NL[產 netlist]
        DC[DC sweep\n找最佳偏壓]
        REQ[check_netlist\n節點/偏壓/拓撲]
        FUNC[check_function\nproblem_check/*.py]
        FB[錯誤訊息組 new_prompt]
        LIB[成功 → Tool Library]
        P --> LLM1 --> GEN --> SIM
        SIM --> NL --> DC --> REQ --> FUNC
        REQ -->|fail| FB
        FUNC -->|fail| FB
        DC -->|fail| FB
        SIM -->|fail| FB
        FB --> LLM1
        FUNC -->|pass| LIB
    end

    subgraph composite["複合電路 16–24"]
        RET[Retrieval Prompt\nLLM 選子電路 ID]
        PC[prompt_template_complex.md\n+ SUBCIRCUITS_INFO + CALL_INFO]
        LLM2[LLM 產生含 subcircuit 的 Python]
        RET --> PC --> LLM2
        LIB --> RET
    end

    PS --> basic
    LIB --> composite
```

- **Design Prompt**：把 task / input / output 填進模板，給 LLM 一個設計範例與規則（PySpice、節點名、不要 subcircuit 等）。
- **LLM 產生 Python**：輸出 markdown 裡的 code block，被 `extract_code()` 抽出並補上 import、`simulator = circuit.simulator()`、寫 OP 的片段。
- **run_code / 模擬**：`subprocess.run(["python", "-u", code_path])`，抓 stdout/stderr 判斷 execution_error / simulation_error（如 "check node" 浮接節點）。
- **產 netlist**：執行「原碼 + output_netlist_template」的腳本，把 `str(circuit)` 打到 stdout 再寫成 `.sp`。
- **DC sweep**：對 Amp/Opamp 做輸入電壓掃描，`get_best_voltage()` 找最接近 2.5V 的偏壓，必要時 `replace_voltage()` 改碼再重跑 OP。
- **check_netlist**：確認 input/output 節點存在、Vinn/Vinp 相等、MOSFET Vgs/Vds 合理、電阻/Miller 電容等是否符合題型。
- **check_function**：把 `problem_check/Amplifier.py` 等接到電路碼後面，跑一次；非 0  exit 視為失敗，stdout 當錯誤訊息。
- **錯誤回饋**：任一檢查失敗就組 `new_prompt`（用 execution_error.md / simulation_error.md 或程式內字串），append 到 `messages` 再呼叫 LLM，最多 `num_of_retry` 次。
- **Tool library**：成功的基本電路經 `write_all_library.py` 轉成 `subcircuit_lib/p{N}_lib.py` 與 `lib_info.tsv`；複合電路先用 retrieval 讓 LLM 回傳子電路 ID 列表，再用 `get_subcircuits_info` / `get_call_info` 填進 complex prompt，並在執行前 `shutil.copy` 對應的 `p{N}_lib.py` 到該次輸出目錄。

### B3) 論文三貢獻對應程式碼

| 貢獻 | 相關檔案路徑 | 關鍵函式/類別 | 怎麼做 |
|------|-------------|----------------|--------|
| **Feedback-enhanced flow** | `gpt_run.py` | `run_code()`, `check_netlist()`, `check_function()`, `get_best_voltage()`, `replace_voltage()`, `work()` 內 while 迴圈 | 執行產生出的 `.py` → 抓 execution/simulation error；產 netlist 後做 DC sweep；`check_netlist()` 驗節點與 MOSFET 偏壓；`check_function()` 用 `problem_check/{Type}.py` 接在電路後跑；失敗時用 `execution_error.md` / `simulation_error.md` 或內建字串組 `new_prompt`，append 到 messages 再呼叫 LLM；重試由 `code_id < args.num_of_retry` 控制（預設 3）。 |
| **Circuit tool library** | `subcircuit_lib/p{N}_lib.py`, `lib_info.tsv`, `write_all_library.py`, `gpt_run.py` | `write_all_library.generate_lib()`, `output_retrieval_prompt()`, `get_retrieval()`, `get_subcircuits_info()`, `get_note_info()`, `get_call_info()` | 成功設計在 `{model}/p{task_id}/{it}/*_success.py`；`write_all_library` 掃這些檔、跑對應 problem_check、選最佳增益/相位，寫入 `subcircuit_lib/p{id}_lib.py`（SubCircuitFactory）並更新 `lib_info.tsv`；複合電路時 `get_retrieval()` 用 `retrieval_prompt.md` 讓 LLM 回傳子電路 ID list；`get_subcircuits_info`/`get_note_info`/`get_call_info` 從 `lib_info.tsv` 與 `problem_set.tsv` 組表與呼叫範例，填進 `prompt_template_complex.md`；執行前複製 `subcircuit_lib/p{subcircuit}_lib.py` 到該次輸出目錄。 |
| **Benchmark（24 tasks）** | `problem_set.tsv`, `problem_check/*.py`, `sample_design/p1.py`～`p24.py`, `lib_info.tsv` | `main()` 讀 problem_set.tsv 依 task_id 過濾；`work()` 用 row['Circuit'], row['Input'], row['Output'], row['Type'] | 任務描述、輸入/輸出節點、難度、類型在 `problem_set.tsv`；每類電路有對應 testbench 在 `problem_check/`（Amplifier, Inverter, Opamp, …）；參考解答在 `sample_design/p{N}.py`；pass@k 為對同一 task 跑 `num_per_task` 次（不同 it），任一次成功即該 task 通過，再統計通過數與 Pass@1/Pass@5。 |

---

## 四、C. 程式執行路徑追蹤

### C1) 入口點與指令

- **入口檔**：`gpt_run.py`
- **CLI**：`argparse` 在 `gpt_run.py` 第 21～33 行定義。
- **你要下的指令**（專案根目錄）：
```bash
python gpt_run.py --task_id=1 --api_key="YOUR_OPENAI_API_KEY" --num_per_task=1
```
- README 的 Quick Start 寫的是同一個檔名；Full Tutorial 裡寫成 `run_gpt.py` 是筆誤，實際檔名為 **`gpt_run.py`**。
- 可選常用參數：`--model=gpt-4o`、`--num_of_retry=3`、`--skill`（複合電路用 tool library）、`--retrieval`（用 LLM 檢索子電路）、`--ngspice` 等。

### C2) 從入口開始的執行順序（Execution trace）

| 步驟 | 檔案 | 函式/位置 | 輸入/輸出 |
|------|------|-----------|-----------|
| 1 | `gpt_run.py` | `main()` (約 1306) | 讀 `problem_set.tsv`，篩 `circuit_id == args.task_id` |
| 2 | `gpt_run.py` | `main()` 迴圈 | 對每個 `it` 若為複合電路呼叫 `get_retrieval(row['Circuit'], task_id)` → 得到 subcircuits ID list |
| 3 | `gpt_run.py` | `work(task, input, output, task_id, it, ...)` (約 707) | 輸入：task 描述、input/output 節點、task_id、it、task_type、flog、subcircuits |
| 4 | `gpt_run.py` | `work()` 開頭 | 依 task_type 選 `prompt_template.md` 或 `prompt_template_complex.md`，填 [TASK]/[INPUT]/[OUTPUT]；若 complex + skill 則填 [SUBCIRCUITS_INFO]、[NOTE_INFO]、[CALL_INFO] |
| 5 | `gpt_run.py` | `work()` | 讀 `execution_error.md`、`simulation_error.md` 備用 |
| 6 | `gpt_run.py` | `work()` | messages = [system, user: prompt] → `client.chat.completions.create(...)` 取得 answer |
| 7 | `gpt_run.py` | `extract_code(answer)` (約 111) | 從 markdown 取第一個 ``` 區塊，補 PySpice import 與 `simulator = circuit.simulator()` 前之內容 → raw_code |
| 8 | `gpt_run.py` | `work()` | 組完整 code（含 pyspice_template 寫 OP 到 operating_point_path），寫入 `{model_dir}/p{task_id}/{it}/p{task_id}_{it}_{code_id}.py` |
| 9 | `gpt_run.py` | `run_code(code_path)` (約 142) | `subprocess.run(["python", "-u", code_path])` → 得到 execution_error, simulation_error, execution_error_info, floating_node |
| 10 | `gpt_run.py` | `work()` | 若無執行/模擬錯誤：組「原碼 + output_netlist_template」腳本並執行 → 寫出 `*_netlist.sp`；若 Amp/Opamp 再做 DC sweep 腳本 → `*_dc.txt`，`get_best_voltage()`、必要時 `replace_voltage()` 並重跑 OP |
| 11 | `gpt_run.py` | `check_netlist(netlist_path, operating_point_path, input, output, task_id, task_type)` (約 226) | 檢查 input/output 節點在 OP 裡、Vinn/Vinp、各 MOSFET Vgs/Vds、電阻/Miller/二極體負載等 → warning, warning_message |
| 12 | `gpt_run.py` | `check_function(task_id, code_path, task_type)` (約 423) | 組 `*_check.py`（電路碼 + problem_check/{Type}.py），subprocess 執行 → func_error, return_message（stdout） |
| 13 | `gpt_run.py` | `work()` | 若全部通過：檔名改為 `*_success.py`，寫 log，break。否則依錯誤類型組 new_prompt（empty/simulation/execution/warning/function），append user message 與 assistant answer，再呼叫 LLM，code_id += 1，若 code_id >= num_of_retry 則結束 |
| 14 | `gpt_run.py` | `work()` | 將 messages 寫入 `*_messages.txt`，關閉輸入/輸出記錄檔 |

### C3) Feedback-enhanced flow 實作細節

- **哪些檢查在跑？**
  - **執行/模擬**：`run_code()` 跑產生的 `.py`；若 stdout/stderr 含 "check node" 則視為 simulation_error（浮接節點），否則為 execution_error；錯誤內容從 stdout/stderr 擷取 "ERROR"/"Error" 字樣。
  - **Netlist / 節點與偏壓**：`check_netlist()` 讀 operating_point 檔與 netlist，檢查 input/output 節點存在、Vinn=Vinp、各 MOSFET 的 Vgs/Vds 是否符合導通條件、是否有電阻/Miller 電容等（依 task_id/task_type）。
  - **DC sweep**：僅對 Amplifier/Opamp；在 `work()` 內組 dc_sweep 腳本（改 Vin 掃 0～5V），寫入 `*_dc.txt`；`get_best_voltage()` 讀該檔找輸出最接近 2.5V 的輸入電壓；若掃描無效則 dc_sweep_error=1 並回饋「改變輸入電壓不改變輸出」。
  - **功能檢查**：`check_function()` 把 `problem_check/Amplifier.py`、`Inverter.py`、`Opamp.py`、`CurrentMirror.py` 等接到電路碼後寫成 `*_check.py` 並執行；非零 exit 視為失敗，stdout 當作錯誤訊息（如增益不足、共模增益過大等）。

- **錯誤訊息怎麼組回 prompt？**
  - 空程式碼：固定字串 "There is no complete code in your reply..."
  - 模擬錯誤（浮接節點）：`prompt_sim_error.replace("[NODE]", floating_node)`，內容來自 `simulation_error.md`。
  - 執行錯誤：`prompt_exe_error.replace("[ERROR]", execution_error_info)`，內容來自 `execution_error.md`。
  - Netlist/偏壓 警告：`warning_message` 為 `check_netlist()` 回傳的字串（內含 Suggestion）。
  - 功能錯誤：`func_error_message`（即 problem_check 腳本之 stdout）加上 "Please rewrite the corrected complete code."
  - DC sweep 失敗：固定說明 + Reference operating point 內容。
  - 以上任一會組成 `new_prompt`，在 `work()` 中 `messages.append({"role": "user", "content": new_prompt})`，再呼叫 LLM，回覆 append 為 assistant，然後重新 `extract_code` 並進入下一輪 code_id。

- **Prompt template 位置**：
  - 初次設計：`prompt_template.md`（或 no_context / no_chain / ngspice 變體）。
  - 複合電路（含子電路）：`prompt_template_complex.md`；錯誤用 `execution_error.md`、`simulation_error.md`。

- **重試次數與停止條件**：
  - `args.num_of_retry`（預設 3），在 `work()` 的 while 迴圈用 `code_id < args.num_of_retry`；若 `args.skill` 則 `num_of_retry = min(2, args.num_of_retry)`（第 41 行）。
  - 成功條件：`execution_error==0 and simulation_error==0`，且 `check_netlist` 無 warning，且 `check_function` 通過（exit 0）。

### C4) Circuit tool library 資料格式與使用

- **存在哪？**
  - **程式碼**：`subcircuit_lib/p1_lib.py`～`p15_lib.py`（Python 檔，SubCircuitFactory 類別）。
  - **規格表**：`lib_info.tsv`（TSV：Id, Type, Av (dB), Com Av (dB), Vin(n) Phase, Voltage Bias）。

- **Key / value 長什麼樣？**
  - **Key**：查詢用為 task 描述 + 表格（由 `lib_info.tsv` + `problem_set.tsv` 組成），在 retrieval 時給 LLM 看；表格欄位含 Id, Type, Circuit, Gain, Common Mode Gain, # inputs/outputs, Input Phase。
  - **Value**：每個 Id 對應一個 `p{Id}_lib.py` 裡的類別（如 SingleStageAmp），以及「如何呼叫」的程式片段（由 `get_call_info()` 根據 problem_set 的 Input/Output 節點生成）。

- **怎麼 query？**
  - 複合電路時先呼叫 `get_retrieval(task, task_id)`：讀 `retrieval_prompt.md`（內含 [TABLE] 與 [TASK]），送給 LLM，從回覆中正則取出 ```...``` 內的 Python list（例如 `[11, 3]`）即為子電路 ID。
  - 若未開 retrieval 或非 GPT，預設用 `subcircuits = [11]`。

- **怎麼插進複合電路？**
  - `get_subcircuits_info(subcircuits)` 從 lib_info + problem_set 組 TSV 字串 → 填進 prompt 的 [SUBCIRCUITS_INFO]。
  - `get_note_info(subcircuits)` 組輸入相位、偏壓說明 → [NOTE_INFO]。
  - `get_call_info(subcircuits)` 組每顆子電路的呼叫範例（`from p{N}_lib import *`、`circuit.subcircuit(SubModuleName())`、`circuit.X('1', 'SubModuleName', ...)`）→ [CALL_INFO]。
  - 執行前在 `work()` 裡對每個 subcircuit 做 `shutil.copy(f"subcircuit_lib/p{subcircuit}_lib.py", 該次輸出目錄)`，讓 import 找得到。

- **相關程式路徑**：
  - 建庫：`write_all_library.py`（`generate_lib()`, `output_retrieval_prompt()`）。
  - 使用：`gpt_run.py` 的 `get_retrieval()`, `get_subcircuits_info()`, `get_note_info()`, `get_call_info()`，以及寫入 code 前複製 `subcircuit_lib/p*_lib.py` 的區段。

---

## 五、D. 讓你能真的跑起來（可復現）

### D1) 環境需求

- **Python**：≥ 3.10（README）。
- **套件**：PySpice ≥ 1.5，openai ≥ 1.16.1；conda 可用 `environment.yml`（內含 matplotlib, pandas, numpy, scipy, ollama, openai, pyspice==1.5）。
- **安裝步驟**：
```bash
conda env create -f environment.yml
conda activate analog
```
- **Simulator**：PySpice 預設會用 Ngspice；需在系統安裝 Ngspice，且 PySpice 能呼叫到。
- **OS**：Windows/Linux 皆可；若用 Ollama 本地模型，README 有 tmux 相關指令（Linux 較常見）。
- **LLM API Key**：OpenAI 時用 `--api_key="YOUR_KEY"` 傳入；若用 DeepSeek 則在程式內設 `base_url`，key 同樣用 `--api_key`。

### D2) 最小可行範例

- **選最簡單 task**：task_id=1（single-stage common-source amplifier with resistive load R）。
- **資料在哪**：`problem_set.tsv` 第 1 行；輸入節點 Vin，輸出 Vout。
- **指令**（專案根目錄）：
```bash
python gpt_run.py --task_id=1 --api_key="YOUR_OPENAI_API_KEY" --num_per_task=1
```
- **預期會生成的檔案**（以 gpt-3.5-turbo 為例，model_dir 為 gpt3p5）：
  - `gpt3p5/p1/0/p1_0_0.py`（或後續重試 1、2 的 `p1_0_1.py`, `p1_0_2.py`）；
  - `p1_0_0_op.txt`（operating point）；
  - `p1_0_0_netlist.sp`；
  - 若為 Amp：`p1_0_0_dc.txt`、可能替換偏壓後重跑；
  - 成功時：`p1_0_0_success.py`。
- **怎麼判斷成功**：log 會寫 "CODE_PATH = ..." 且檔名變為 `*_success.py`；功能上由 `check_function()` 跑 `problem_check/Amplifier.py`（OP、AC 增益 > 1e-5）判定。

### D3) 常見錯誤排除

| 錯誤症狀 | 可能根因 | 修法 | 在 repo 哪裡看/改 |
|----------|----------|------|-------------------|
| 找不到 simulator / Ngspice | PySpice 找不到 ngspice 執行檔或版本不相容 | 安裝 Ngspice 並確認在 PATH；或改用 `--ngspice` 時為直接出 .sp 再由別的工具跑 | PySpice 文件；run_code 的 subprocess 錯誤會進 execution_error |
| PySpice 安裝失敗 | 依賴或版本問題 | 用 conda 裝 pyspice==1.5；必要時指定 Python 3.10 | environment.yml |
| Netlist syntax error | 產生出的 PySpice 碼有語法錯或不合 SPICE 規則 | 看 execution_error_info 或 stderr；可對 `*_output.txt` 檢查 LLM 輸出 | run_code() 擷取的 execution_error_info；可手動跑該次 .py 重現 |
| 節點 Vin/Vout 不存在 | 電路用了不同節點名 | check_netlist 會回 "The given input node (Vin) is not found..."；此訊息會塞回 LLM | check_netlist()；prompt 中已要求 "Make sure the input and output node names appear in the circuit" |
| MOSFET 未導通 (Vgs&lt;Vth) | 偏壓設錯 | check_netlist 會加 "gate node voltage is lower than source node voltage plus threshold" 等；DC sweep 會嘗試找最佳偏壓 | check_netlist() 內 Vgs/Vds 判斷；replace_voltage()；lib_info 的 Voltage Bias |
| 浮接節點 (floating node) | 某節點未接任何元件或只接單端 | simulation_error，訊息來自 simulation_error.md，含 [NODE] | run_code() 中 "check node" 的解析；simulation_error.md |
| Unsupported Ngspice version | 版本 36/38 被標為不支援 | 程式會忽略該字串避免誤判；若仍影響行為可檢查 PySpice 與 Ngspice 版本 | gpt_run.py 內 replace("Unsupported Ngspice version 38", "") 等 |
| 複合電路 import 不到 p{N}_lib | 未 copy 到該次輸出目錄或未加 --skill | 確認有下 --skill（及必要時 --retrieval）；看 work() 中 shutil.copy 的目標路徑 | gpt_run.py 約 877～879 行 |

---

## 六、E. 論文內容處理

### E1) 逐段翻譯（繁中，關鍵術語保留英文並註解）

- **Abstract**  
類比電路設計是現代晶片技術中的重要任務，著重於選擇元件類型、連線與參數以確保電路功能正常。儘管大型語言模型（LLMs）在數位電路設計上已有進展，類比電路的**複雜度**與**資料匱乏**仍帶來很大挑戰。為此我們提出 **AnalogCoder**，第一個以**無需訓練**的 LLM agent 透過 **Python 程式碼生成**來設計類比電路。其一，AnalogCoder 具備以領域專用 prompt 強化的 **feedback-enhanced flow**，能自動、自修正地設計類比電路並達到較高成功率。其二，提出 **circuit tool library**，將成功設計存成可重用的模組化子電路，簡化複合電路的建構。其三，在涵蓋多種類比電路任務的 **benchmark** 上進行實驗，結果顯示 AnalogCoder 優於其他 LLM 方法，成功設計 20 個電路，比標準 GPT-4o 多 5 個。我們認為 AnalogCoder 能顯著改善耗時的晶片設計流程，讓非專家也能有效率地設計類比電路。程式與 benchmark 見 github.com/laiyao1/AnalogCoder。

- **1 Introduction**  
類比電路在處理溫度、壓力、聲音、光等真實世界訊號上不可或缺，廣泛用於感測、放大、濾波，並連結數位系統與實體環境。LLM 的發展為自動化晶片設計帶來新機會；現有研究多集中在 Verilog 生成/修正與設計腳本撰寫，且多為數位電路。類比電路設計比數位更難：複雜（元件多、連線與參數敏感）、抽象層次低（需直接描述實體元件）、語料更少（SPICE 比 Verilog 更少見）。因此類比設計通常耗時、易錯，高度依賴資深工程師。為減輕負擔並填補 LLM 在類比設計上的空白，我們提出 AnalogCoder：使用者用自然語言描述需求，系統自動產生對應的 Python 程式碼，並透過 domain-specific prompt、feedback-enhanced 流程與 circuit tool library 提高成功率。本文優先保證電路**功能正確**，不做大量參數優化（該部分已有其他方法）。實驗顯示 AnalogCoder 能自主解決 24 題中的 20 題，優於標準 GPT-4o（15 題）與 Llama-3（11 題）。貢獻為：(1) 首個以 LLM agent 做類比積體電路設計、並以 Python 生成電路碼的系統；(2) feedback-enhanced 流程與 circuit tool library；(3) 首個用於評估 LLM 類比電路設計能力的 benchmark（24 個電路，含任務描述、範例設計與 testbench）。

- **2 Preliminary**  
類比電路處理連續訊號，例如放大器 Vout=Av×Vin，運算放大器具差動輸入 Vinp/Vinn，可組成加法器、積分器等。測試時施加輸入、檢查輸出是否符合規格（增益、共模增益、相位等）。電路表示方面，SPICE 以 netlist 描述元件與節點；PySpice 將 SPICE 與 Python 結合，我們選擇 Python+PySpice 以利用 LLM 在 Python 上的強項。

- **3 Method**  
**方法概覽**：AnalogCoder 將任務描述轉成 prompt，產生 Python 碼表示電路，並結合 prompt engineering、feedback-enhanced flow 與 circuit tool library。**Prompt engineering**：選用 Python（因 LLM 在 Python 表現較佳、且 SPICE 語料少）；使用 in-context learning（提供範例）；使用 Chain-of-Thought（先產生設計計畫再產生碼）。**Feedback-enhanced flow**：分四階段——(1) requirement check（輸入/輸出節點、必要元件）；(2) simulation and operating point check（能否跑模擬、節點電壓是否合理）；(3) DC sweep check（掃描輸入電壓、確認訊號路徑、找最佳偏壓）；(4) function check（依電路類型做 DC/AC/transient 等驗證功能）。任一階段失敗即將錯誤訊息回傳 LLM 重新生成，最多 3 次生成（即最多 2 次重試）。**Circuit tool library**：成功的基本電路以子電路形式存入 library；複合電路設計時先以任務描述 query，由 LLM 檢索子電路 ID，再將規格與呼叫方式填入 prompt，讓 LLM 產生含 subcircuit 的程式碼。**Fine-tuning**：另用 GPT 等產生的成功樣本做 TF-IDF 分群、篩選後對 GPT-3.5 做 fine-tune，評估時與未 fine-tune 的測試集分開。

- **Experiments / Conclusion**  
實驗在 24 個任務上評測多種 LLM；AnalogCoder（含 feedback、tool library）達到 20 題解出，Pass@1/Pass@5 等指標優於 baseline。結論重申類比設計的難度、AnalogCoder 的三項貢獻以及 benchmark 與開源程式的重要性。

### E2) 超白話解釋

- **整體比喻**：LLM 像「畫電路圖的工程師」，你給他「做一個單級共源極放大器」的單子（prompt）。他交出一份 Python 設計圖（產生碼）。**檢查**像驗收員：先看能不能跑（執行/模擬）、節點有沒有接對、電晶體有沒有導通（OP check）、輸入一變輸出會不會跟著變（DC sweep）、最後接上標準測試（function check）。任一關沒過，就把**改錯單**（錯誤訊息）塞回給工程師，請他重畫，最多重畫幾次（feedback loop）。通過的設計可以存進**工具箱**（tool library），之後做「需要放大器的積分器」時，先問 LLM「你要用哪幾個現成模組？」（retrieval），再把這些模組的用法寫進新的單子，讓 LLM 畫出整張複合電路。
- **電路類型一句話**：**Amplifier**：把輸入電壓放大；**Opamp**：差動輸入、高增益，可接成加法/減法/積分/微分；**Inverter**：邏輯或 NMOS 反相；**Current mirror**：複製參考電流；**Oscillator**：產生週期波形；**Integrator/Differentiator**：對輸入做積分/微分；**Adder/Subtractor**：用 opamp 做 Vout=-(Vin1+Vin2) 或 Vin2-Vin1；**Schmitt**：帶遲滯的比較器；**VCO**：輸出頻率隨輸入電壓變；**PLL**：鎖相迴路，輸出時脈與參考同步。

---

以上內容皆依 repo 與論文原文整理，可直接對照檔案與行號使用。若你改用新版 repo（如 README 所提 github.com/laiyao1/analogcoder），目錄或介面可能略有差異，但流程概念一致。
