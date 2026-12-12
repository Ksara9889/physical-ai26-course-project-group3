# Chin 的 Group 3 專案進度

## 目前階段

| 階段 | 狀態 | 證據 |
|---|---|---|
| Stage A 環境建置 | 已完成 | GlowsAI 的 General、Simulator 環境均通過 Python、PyTorch 和 CUDA 基本檢查。見 [ENV_SETUP.md](ENV_SETUP.md)。 |
| Stage B Smoke Test | 已完成 | Default 和 Wide + Strict 各完成 10 次嘗試。Wide 已產出 Ingest、Verify、Findings 與 Coverage Figures。見 [SMOKE_TEST.md](SMOKE_TEST.md)。 |
| C1 Baseline 收集 | 已完成 | Default Task 完成 150 次嘗試，成功存檔 112 筆。 |
| C2 檢視與上傳 | 已完成 | 已整理雙相機 Visualizer 截圖，公開 HF 固定版本的 metadata 確認有 112 筆 episode。 |
| C3 Ingest 與 Verify | 已完成 | Store 匯入 112 筆，已整理驗證摘要和三張圖。兩份 Spec 均未達標。 |
| C4 Diffusion Policy Training | 下次起始點 | 完成訓練前檢查後，使用 Baseline `cup_stacking_iter1` 訓練。 |

## 使用紀錄

欄位沿用 [WORKFLOW §7](../WORKFLOW.md#7-每次收工前的檢查清單)。

| 日期 | 誰 | 開機 → Release 時間 | 做了什麼 | 產出（HF 連結 + commit hash / 成功率） |
|---|---|---|---|---|
| 2026-12-12 | Chin（HF `Olaf12321`） | 11:50 → 18:00（台北時間） | 手動透過 SSH 完成 GlowsAI 環境建置、Default 與 Wide + Strict Smoke Test、Wide Ingest / Verify，再以 PowerShell `scp` 備份。 | Default 9/10（90%），[cs_smoke_default](https://huggingface.co/datasets/Olaf12321/cs_smoke_default) `be845ca4156086f47dafb6de94d696c51ae05fac`。Wide + Strict 4/10（40%），[cs_smoke_wide](https://huggingface.co/datasets/Olaf12321/cs_smoke_wide) `cc2ba41ec9d560799bfd0bcc737ab129fc74c509`。Wide 另產出兩份 Findings、三張 Coverage Figures。 |
| 2026-12-12 | Chin（HF `Olaf12321`） | [同一使用時段](#glowsai-最終資源使用紀錄) | 完成 Baseline 的收集、檢視與上傳，以及 Ingest / Verify。 | 狀態機成功 112/150（74.67%），公開 [cup_stacking_iter1](https://huggingface.co/datasets/Olaf12321/cup_stacking_iter1/tree/5a45622ac80d8185df197bc1499776ea9dde9eca) `5a45622ac80d8185df197bc1499776ea9dde9eca`，另附三張 Coverage Figures 與一張雙相機 Visualizer 截圖。 |

### GlowsAI 最終資源使用紀錄

依操作者提供的 GlowsAI Billing 頁面資料補登。此使用時段完成 Stage A、Stage B 與 Baseline C1–C3。

| 項目 | 紀錄 |
|---|---|
| 日期 | 2026-12-12 |
| GPU | NVIDIA GeForce RTX 4090 |
| 開機時間（台北時間） | 11:50 |
| Release 時間（台北時間） | 18:00 |
| 實際經過時間 | 6 小時 10 分鐘 |
| 平台顯示時長 | 6 小時 |
| 每小時費率 | 0.490 Credit |
| 總費用 | 3.020 Credits |
| 計費方式 | Pay-as-you-go |
| Instance 狀態 | `Terminated` |

Release 前已確認 GPU 閒置、無資料收集或模型訓練程序，並核對重要實驗資料已備份到本機、Hugging Face 或 GitHub。

### 實測數據（第 0 輪後填）

| 項目 | 數值 |
|---|---|
| 每次收集嘗試秒數 | 未另行記錄 |
| Default Smoke Test 總耗時 | 未另行記錄 |
| Wide + Strict Smoke Test 總耗時 | 未另行記錄 |
| 預設設定成功率（狀態機） | 9/10（90%），存檔 9 筆 |
| Wide 設定成功率（嚴格存檔） | 4/10（40%），存檔 4 筆 |
| 訓練 1k steps 秒數 | 尚未量測 |
| rollout 50 回合總時間 | 尚未量測 |

## Baseline 實驗紀錄（C1–C3）

| 項目 | 已核對的值與來源 |
|---|---|
| 任務 | Default `HCIS-CupStacking-SingleArm-v0`，收集 Log 顯示 `CupStackingEnvCfg`。 |
| 收集參數 | 收集 Log 確認 150 次嘗試、1 個 simulator environment、CUDA `cuda:0`、RTX 4090、headless rendering。Hugging Face metadata 確認產出為 LeRobot v3，含 wrist 和 front 相機，60 fps。 |
| 狀態機收集成功率 | 150 次中成功 112 次、失敗 38 次，成功率 **74.67%**。`[Data Usage]` 的 1–150 次結果連續完整。 |
| 實際存檔 | **112 episodes、66,640 frames**。收集成功筆數、Ingest 筆數和 HF `total_episodes` 相符。 |
| C1 wall-clock 耗時 | `collection_iter1.log` 的 `real` 為 **115m38.517s**（1 小時 55 分 38.517 秒）。 |
| C1 Random Seed | 操作者確認當時未手動指定 `--seed`。程式自動產生的 Environment Seed 為 `1797056353`，由收集 Log 核對。 |
| C1 程式 Git Commit SHA | `1cb33baa06ff69e8c8d1340290069854a60bb185`。操作者於 **C1 收集結束後** 在 GlowsAI 執行 `git rev-parse HEAD` 取得。收集開始時的 HEAD 未獨立核對。 |
| HF Dataset Revision | `5a45622ac80d8185df197bc1499776ea9dde9eca`。匿名核對 repo 為公開且未 gated，並讀取固定版本的 [LeRobot `meta/info.json`](https://huggingface.co/datasets/Olaf12321/cup_stacking_iter1/resolve/5a45622ac80d8185df197bc1499776ea9dde9eca/meta/info.json)。 |

### 當時提供的 C1 啟動命令

以下為操作者補提供的原始 ChatGPT 建議命令。當時 `HF_USER=Olaf12321`。

```bash
mkdir -p logs
set -o pipefail

{ time python -u scripts/datagen/generate.py \
  --task HCIS-CupStacking-SingleArm-v0 \
  --num_demos 150 \
  --device cuda \
  --enable_cameras \
  --headless \
  --record \
  --use_lerobot_recorder \
  --lerobot_dataset_repo_id ${HF_USER}/cup_stacking_iter1; } \
  2>&1 | tee logs/collection_iter1.log
```

收集 Log 中的 `CupStackingEnvCfg`、150 次完成紀錄、`cuda:0` 和 headless rendering 與命令設定相符。雙相機欄位、LeRobot v3 存檔格式和 `Olaf12321/cup_stacking_iter1` 則有 Hugging Face 固定版本可佐證。Log 包含 `real` 耗時，完整的實際 argv 和 shell 包裝方式（含 `-u`、`pipefail`、重導向及 `tee`）無法由備份獨立確認。

### 驗證結果與圖檔

Ingest 與 Verify 均讀到 112 筆。兩份 Spec 的來源 SHA-256 與 repo 內的 `my_specs/cup_stacking/` 檔案相符。兩份 Spec 的 Verify 結果皆為 `coverage spec NOT met`，共 20 項未達每格 4 筆門檻的違規及 4 項超出範圍警告。

| 驗證對象 | 達標格數 | 網格違規 | 超出範圍警告 | Coverage Figure |
|---|---:|---:|---:|---|
| 藍杯初始位置 | 4/9 | 5 | 4 | [object_pose__blue_cup.png](baseline_results/object_pose__blue_cup.png) |
| 粉杯初始位置 | 1/9 | 8 | 0 | [object_pose__pink_cup.png](baseline_results/object_pose__pink_cup.png) |
| 矩形燈強度與色溫 | 2/9 | 7 | 0 | [image_augmentation__rect_light.png](baseline_results/image_augmentation__rect_light.png) |

Visualizer 截圖同時呈現 wrist 與 front 相機的第 564/595 幀。原始收集、Ingest、Verify Log、HF revision 紀錄及完整驗證 Store 保留在 Windows 的 `<backup-dir>/baseline/`。[雙相機 Visualizer 截圖](baseline_results/visualizer__wrist_and_front.png)

## 下次起始點（C4 — Diffusion Policy Training）

本次 GlowsAI Instance 已終止。下次先依 [ENV_SETUP.md](ENV_SETUP.md) 恢復 GPU 主機上的專案與 General 環境，再從 Hugging Face 下載上方記錄的固定 revision `Olaf12321/cup_stacking_iter1`，存放至 `datasets/Olaf12321/cup_stacking_iter1`。C4 沿用已備份的 112 筆示範。訓練於 tmux 內進行，開跑前確認下列項目。

- **GPU**　用 `nvidia-smi` 確認 GPU、可用 VRAM 與其他程序，並在 `.venv` 確認 PyTorch 可使用 CUDA。
- **磁碟空間**　用 `df -h` 檢查資料集、訓練輸出與快取所在檔案系統，確認有空間存放資料、Log 及四次預定 checkpoint。檢查 `outputs/train/dp_iter1` 可作為新 run 的輸出目錄。
- **資料集完整性**　以記錄的 HF revision 核對本機 `datasets/Olaf12321/cup_stacking_iter1`，確認 112 episodes、metadata、Parquet 與 wrist/front 影片能讀取，並抽查示範的起訖幀。
- **訓練紀錄**　W&B 目前不可用。下次訓練前確認採用本機或離線紀錄。使用本機方案時，採 `--wandb.enable=false`，在 tmux 中用 `tee` 留存終端輸出，保存 loss 訊息、參數、程式 Git SHA、資料集 revision 和 checkpoint 路徑。完整訓練 Log 備份到 `<backup-dir>`。

| 項目 | 固定設定 |
|---|---|
| C4 Policy | Diffusion Policy，`--policy.type=diffusion --policy.device=cuda` |
| C4 Batch size | `32` |
| C4 訓練步數 | `40000` |
| C4 Checkpoint 間隔 | 每 `10000` steps |
| C5 Rollout Evaluation | `eval/cup_stacking_eval.py`，固定 `--eval_rounds=50 --seed=42` |

訓練與 Rollout 的執行流程見 [WORKFLOW §4](../WORKFLOW.md#4-階段-c第-1-輪-baseline預設設定)。
