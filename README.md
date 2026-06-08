# Bioinformatics Final Project

本專案以 Protein-Protein Interaction (PPI) 資料集為基礎，使用 ESM-2 產生蛋白質序列 embedding，並以 GraphSAGE 進行蛋白質交互作用的 link prediction。Notebook 後段也加入簡易自迴歸 Transformer generator，用於產生新的蛋白質候選序列，再透過已訓練的 GNN 評分與初步篩選。

## Dataset

資料來源：Kaggle PPI Dataset  
https://www.kaggle.com/datasets/spandansureja/ppi-dataset/data

Notebook 透過 `kagglehub` 自動下載資料，並讀取：

- `positive_protein_sequences.csv`
- `negative_protein_sequences.csv`

## Method

主要流程如下：

1. 使用 `facebook/esm2_t12_35M_UR50D` 將蛋白質序列轉為 480 維節點特徵。
2. 將正負樣本轉成 PPI graph 與 link prediction label。
3. 以自訂資料切分避免 training link leakage。
4. 使用 GraphSAGE encoder 與 MLP edge decoder 預測蛋白質配對是否互動。
5. 訓練 Mini-GPT 風格的蛋白質序列 generator。
6. 生成 de novo candidate binder，使用 ESM-2 embedding + GNN 進行評分與排名。
7. 使用 t-SNE / UMAP、amino-acid composition、ESMFold pLDDT 做初步視覺化與 sanity check。

## Environment

建議使用具備 GPU 的環境，例如 NVIDIA PyTorch Docker image：

```bash
docker run --gpus all -itd --shm-size 128gb \
  --name container_name \
  -v /your/local/path:/code \
  nvcr.io/nvidia/pytorch:25.03-py3
```

安裝必要套件：

```bash
pip install transformers umap-learn torch_geometric kagglehub
```

## Usage

開啟並依序執行：

```bash
jupyter notebook baseline_v3.ipynb
```

Notebook 會自動下載資料集、建立 embedding、訓練 GNN 與 generator，並輸出模型與候選序列。

## Results

在 notebook 的既有執行結果中：

- 蛋白質節點數：約 10,344
- 標註邊數：約 73,110
- GraphSAGE link prediction final test AUC：約 0.9840
- Generator 可輸出候選序列，並由 GNN 對指定 target node 進行 interaction probability ranking

## Outputs

執行後可能產生：

- `best_model.pth`：最佳 GNN 權重
- `best_generator.pth`：最佳 generator 權重
- `designed_binders.fasta`：排名前段的候選 binder 序列
- `folded_pdb/`：ESMFold 產生的候選序列 PDB 結構

## Notes

GNN 分數僅代表模型預測，不等同於真實生物交互作用證據。高分候選仍需要進一步透過 ESMFold / AlphaFold-Multimer、BLAST、STRING / BioGRID 查詢，以及實驗驗證確認。
