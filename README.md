# Protein-Protein Interaction Prediction and De Novo Binder Design

本專案以 Kaggle 的 Protein-Protein Interaction (PPI) dataset 為基礎，建立一條「蛋白質交互作用預測 + de novo 候選序列生成 + 初步結構驗證」的 bioinformatics / generative AI pipeline。主要流程寫在 [`baseline_v3.ipynb`](baseline_v3.ipynb)。

核心想法是先用 ESM-2 將蛋白質序列轉成 embedding，再訓練 GraphSAGE-based GNN 判斷兩個蛋白質是否存在交互作用。接著訓練一個 autoregressive Transformer generator 生成新蛋白質序列，最後把生成序列轉成 ESM embedding，交給 GNN 對指定 target protein 進行 binder score 排名，並用 ESMFold 的 pLDDT 做初步可折疊性檢查。

## Dataset

資料來源：

- Kaggle: <https://www.kaggle.com/datasets/spandansureja/ppi-dataset/data>

Notebook 目前使用 `kagglehub` 自動下載資料集，不需要手動上傳 CSV。程式會自動搜尋：

- `positive_protein_sequences.csv`
- `negative_protein_sequences.csv`

本次 notebook 執行中讀到的資料規模：

- 獨立蛋白質節點數：`10,344`
- 正負樣本總 edge 數：`73,110`

## Project Structure

```text
.
├── baseline_v3.ipynb              # 主要實驗 notebook
├── baseline_v3_local_rerun.ipynb  # 本地重跑版本
├── best_model.pth                 # Step 1 GNN link predictor 最佳權重
├── best_generator.pth             # Step 2 protein sequence generator 最佳權重
├── designed_binders.fasta         # Step 3 產生並排名後的候選 binder FASTA
├── folded_pdb/                    # ESMFold 輸出的候選結構 PDB
└── figures/
    └── method_architecture_ppi_design.png
```

## Environment

建議使用 GPU 執行，尤其是 ESM-2 embedding、GNN training、generator training 和 ESMFold folding 階段。

Notebook 內的 Docker 範例：

```bash
docker run --gpus all -itd --shm-size 128gb --name container_name \
  -v D:/docker/your_path:/code nvcr.io/nvidia/pytorch:25.03-py3
```

主要 Python 套件：

```bash
pip install transformers umap-learn torch_geometric kagglehub
```

其他 notebook 中使用的套件包含：

- `torch`
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `networkx`
- `tqdm`

注意：原本筆記中提到的 `pip install transformer` 是錯誤套件名，正確應為 `transformers`。

## Pipeline

### Step 1: PPI Graph Construction and Link Prediction

1. 使用 `kagglehub` 下載 PPI dataset。
2. 讀取正樣本與負樣本 CSV。
3. 收集所有不重複蛋白質序列，建立 `sequence -> node_id` 對應。
4. 使用 `facebook/esm2_t12_35M_UR50D` 將每條蛋白質序列轉成 480 維 ESM-2 embedding。
5. 建立 PyTorch Geometric graph data。
6. 使用客製化 train / validation / test split，避免 training link leakage。
7. 訓練 GraphSAGE encoder + MLP edge decoder 作為 link predictor。

GNN 模型設定：

- Encoder: 2-layer GraphSAGE
- Decoder: MLP
- Edge feature: `[src * dst, |src - dst|]`
- Loss: `BCEWithLogitsLoss`
- Optimizer: Adam, learning rate `5e-4`
- Epochs: `500`

本次 notebook 結果：

- Best validation AUC 約 `0.9859`
- Final test AUC 約 `0.9840`
- 最佳 GNN 權重輸出到 `best_model.pth`

### Step 2: Protein Sequence Generator

Step 2 訓練一個小型 autoregressive Transformer，學習 dataset 中蛋白質序列的胺基酸組成與局部模式，並生成新的 protein-like sequence。

Generator 設定：

- Vocabulary: 20 種標準胺基酸 + `_` padding + `<bos>` + `<eos>`
- Model: `ProteinMiniGPT`
- Embedding dimension: `128`
- Attention heads: `4`
- Transformer layers: `3`
- Dropout: `0.3`
- Max sequence length: `128`
- Batch size: `64`
- Epochs: `50`
- Optimizer: AdamW, learning rate `5e-4`
- Loss: Cross entropy with padding ignored

最佳 generator 權重輸出到：

```text
best_generator.pth
```

### Step 3: De Novo Interactor Design

Step 3 將 Step 1 的 GNN 當作 evaluator / discriminator，將 Step 2 的 generator 當作 candidate sequence generator。

流程：

1. 用 PPI graph degree 選出高連結度 target protein。
2. Generator 產生多條候選 protein sequence。
3. 過濾太短與重複序列，並標記是否為訓練集中沒有出現過的新序列。
4. 使用 ESM-2 將候選序列轉成 embedding。
5. 將候選當作孤立新節點插入 graph。
6. 用 GNN 評分候選序列與 target protein 的交互作用機率。
7. 依 score 排名並輸出 top candidates 到 FASTA。

本次 notebook 選出的 target：

```text
target node_id = 3445
degree = 265
```

設計參數：

- `n_candidates = 200`
- `top_k = 15`
- `gen_max_len = 160`
- `keep_top = 10`
- Output: `designed_binders.fasta`

本次結果摘要：

- 生成候選數：`200`
- 通過過濾：`200`
- 全新序列：`200`
- Top 10 GNN score 約 `0.995-1.000`
- Top 10 已輸出到 `designed_binders.fasta`

## Validation and Interpretation

Notebook 另外加入兩層 sanity check。

### 1. Sequence-level sanity check

檢查候選序列是否看起來像真蛋白質，而不是 generator 退化後產生的低複雜度序列。

本次結果：

- 生成序列平均長度：`126.0`
- 真實蛋白平均長度：`613.4`
- 生成序列長度相異值：`1` 種
- 疑似退化序列：`9 / 200`
- GNN score vs. degeneracy correlation: `+0.251`

這代表 generator 幾乎都在固定長度停止，且部分序列有低複雜度傾向。GNN score 可能受到序列組成或長度捷徑影響，因此不能只看 GNN score。

### 2. ESMFold pLDDT folding check

Notebook 使用 `facebook/esmfold_v1` 對 top candidates 做 3D folding，並以 mean pLDDT 作為可折疊性信心分數。

一般解讀：

- `pLDDT > 70`: 結構較可信
- `50-70`: 中等信心
- `< 50`: 低信心，可能不易形成穩定結構

本次 top candidates 的 pLDDT 顯示很低，輸出檔位於：

```text
folded_pdb/
```

目前已有：

```text
folded_pdb/cand1_plddt0.3.pdb
folded_pdb/cand2_plddt0.4.pdb
folded_pdb/cand3_plddt0.5.pdb
folded_pdb/cand4_plddt0.5.pdb
folded_pdb/cand5_plddt0.5.pdb
folded_pdb/REAL_control.pdb
```

因此目前結果應解讀為：

> GNN 認為這些候選與 target 可能互動，但 ESMFold folding confidence 很低；這些候選還不能視為可靠 binder，需要改進 generator 或加入更嚴格的結構/序列品質篩選。

## How to Run

1. 開啟 `baseline_v3.ipynb`。
2. 先執行套件安裝 cell。
3. 執行 Kaggle dataset download cell。
4. 依序執行 Step 1，建立 ESM-2 embeddings、PPI graph，並訓練 GNN。
5. 執行 Step 2，訓練 protein sequence generator。
6. 執行 Step 3，產生候選 binder、GNN 評分、輸出 FASTA。
7. 視 GPU 記憶體與時間決定是否執行 ESMFold folding validation。

若已經有權重檔：

- `best_model.pth`
- `best_generator.pth`

可以跳過重新訓練，直接從 Step 3 的 design-and-screen 階段開始。

## Outputs

### `best_model.pth`

GNN link predictor 的最佳權重，由 validation AUC 最高時儲存。

### `best_generator.pth`

Protein sequence generator 的最佳權重，由 validation loss 最低時儲存。

### `designed_binders.fasta`

GNN 評分排名最高的候選 binder 序列。FASTA header 內包含：

- candidate rank
- target node id
- GNN score
- novelty tag
- sequence length

範例：

```text
>cand1_target3445_score0.999_novel_len126
MGSGGGNAKSVSGGG...
```

### `folded_pdb/`

ESMFold 產生的 PDB 結構檔，可用 PyMOL、ChimeraX 或 Mol* Viewer 檢視。

## Limitations

- GNN score 是模型假設，不是生物學證明。
- Generator 目前有固定長度輸出與低複雜度序列風險。
- 高 GNN score 不代表候選能穩定折疊。
- ESMFold pLDDT 結果顯示目前 top candidates 的結構信心偏低。
- 若要做更完整驗證，建議加入 BLAST novelty check、AlphaFold-Multimer / docking、STRING / BioGRID 對照，以及最終濕實驗 binding assay。

## Future Work

- 改善 generator，讓 `<eos>` 學得更穩定，避免所有序列固定長度。
- 加入 sequence complexity、amino-acid composition、length distribution 等 pre-filter。
- 將 pLDDT 或其他 folding score 納入 candidate ranking。
- 嘗試 conditional generation，直接以 target embedding 作為條件生成 binder。
- 用 AlphaFold-Multimer 或 docking 檢查候選與 target 的 interface。
- 加入 BLAST / UniProt / STRING / BioGRID 查詢，評估 novelty 與 biological plausibility。
