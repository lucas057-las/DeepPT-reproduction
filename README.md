# DeepPT 复现：病理图像 → 基因表达预测

> 论文复现项目 | 原文：Hoang et al., *A deep-learning framework to predict cancer treatment response from histopathology images through imputed transcriptomics*, **Nature Cancer 2024**

本项目是对 DeepPT（Deep Pathology for Transcriptomics）公开代码的复现与流程走通，完成了从全切片病理图像（WSI）预处理、特征提取、特征压缩到基因表达回归预测的完整四阶段流水线。

## 一、它解决什么问题

临床上要预测肿瘤患者对治疗的反应，往往需要转录组测序（基因表达），但测序贵、慢，很多样本没有留存。DeepPT 的思路是：**只给一张便宜的 H&E 病理切片，用深度学习"反推"出基因表达**，再用预测出的表达谱去评估治疗响应。它把问题拆成两段：先把图像压成低维向量（前处理），再学一个"向量 → 基因表达"的映射。

## 二、方法流程（对应四个目录）

```
11slide_processing → 12AE → 13DeepPT_train
```

| 阶段 | 作用 | 关键实现 |
|---|---|---|
| ① 采样与切块 | 把 WSI 切成 512×512 的 tile（20x 放大），用组织掩膜去掉空白背景块，Macenko 颜色归一化消除染色批次差异，再用预训练 ResNet50 提取每个 tile 的 2048 维特征 | `11slide_processing/1main_processing.py`、`utils_preprocessing.py`、`utils_color_norm.py` |
| ② 特征压缩 | 一个自编码器把 2048 维压缩到 512 维（编码器 Linear 2048→512 + ReLU，解码器对称），目标是去噪、防过拟合、降计算量；训练用 MSE，Adam lr=1e-4，最大 500 epoch | `12AE/1main_AE.py`、`model_AE.py` |
| ③ 表达预测 | 每个 tile 的 512 维特征先升到 512 隐层、再输出到基因维度，对所有 tile 取平均（mean pooling over tiles）得到该切片的基因表达；MLP 带 dropout=0.2，偏置用训练集均值初始化，按验证集相关系数做早停（patience=50） | `13DeepPT_train/1main_train.py`、`model_MLP.py` |
| ④ 评估 | 逐基因计算预测值与真实值的相关系数（coef）和回归斜率（slope），按验证集排序输出最可预测的基因 | `13DeepPT_train/model_MLP.py::analyze_result` |

## 三、运行环境

原仓库要求（来自官方 README）：

```
python 3.9.7   numpy 1.20.3   pandas 1.3.4   matplotlib 3.4.3
scikit-learn 1.1.1   openslide 1.1.2   opencv 4.5.4   torch 1.12.1
```

本机复现环境（按你实际跑通的版本填写）：

- 操作系统：Windows 10
- Python：`【待填，例如 3.10】`
- torch / torchvision：`【待填】`
- CUDA：`【待填，例如 11.8 / 12.1】`，显卡 RTX 3050 Ti Laptop（4GB 显存）
- openslide：`【待填】`

> 说明：本机默认的 Python 3.14 环境里没有 torch，复现是在另一个 conda 环境里完成的，这里写清楚以便别人一键还原。

## 四、数据准备（需要自己下载的部分）

官方数据没有随代码公开，需要按论文补充材料申请。仓库里只放了元数据 `10metadata/`（例：`CESC_slide_matched.csv`、`CESC_genes.txt`、`CESC_train_valid_test_idx.npz`）。

目录约定：

```
project/
├── 10metadata/          元数据：切片匹配表、基因名表、训练/验证/测试划分
├── <PROJECT>_slides_data/  原始 WSI 文件（.svs）
├── 11slide_processing/
├── 12AE/
└── 13DeepPT_train/
```

## 五、复现步骤

**第 1 步：切块 + 提特征**

```bash
python 11slide_processing/1main_processing.py <存储根目录> <PROJECT> <切片序号>
# 例：python 1main_processing.py ../data/ BRCA 0
```

产出：`<PROJECT>_mask/`、`<PROJECT>_features.npy`（每个切片是 [n_tiles, 2048] 的矩阵）。

**第 2 步：汇总掩膜与特征**

```bash
python 11slide_processing/collect_mask.py
python 11slide_processing/collect_features.py
```

**第 3 步：自编码器压缩特征 2048 → 512**

```bash
python 12AE/1main_AE.py BRCA
```

产出：`<PROJECT>_features_AE.npy`（[n_tiles, 512]）、`<PROJECT>_model_AE.pth`、`loss_<PROJECT>.pdf`。

**第 4 步：训练基因表达预测模型**

```bash
python 13DeepPT_train/1main_train.py <PROJECT> <ik_fold> <il_fold> <i_gene_min> <i_gene_step>
```

产出在 `results/result_*`：`loss.pdf`、`best_preds.pdf`、`coef_sorted_based_test.txt`、`model_trained.pth` 等。

## 六、复现结果

> 以下数字按你实际运行结果替换，没有跑完整数据集就写"在子集上验证流程"。

- 特征压缩：2048 → 512，压缩比 4×，自编码器训练损失从 `【待填】` 降到 `【待填】`
- 预测精度：测试集预测-真实基因表达相关系数（coef）均值 `【待填】`，中位数 `【待填】`
- 可预测基因数：相关系数 > 0.5 的基因 `【待填】` 个
- 附图：把 `12AE/loss_*.pdf` 和 `13DeepPT_train/results/` 里两张图转成 png 放进本仓库 `figures/` 目录

## 七、我遇到的问题和记录

> 复现能力是这份 JD 明确要考察的点，这部分比结果数字更值钱，按真实情况写。

- 显存：4GB 显存跑大 tile 数会 OOM，解决方式是 `【待填：减小 batch / 关梯度 / 分批处理】`
- openslide 在 Windows 下安装 `【待填：报错信息 + 最终解决方式】`
- 原始脚本对路径是硬编码相对路径，跑之前要 `【待填：怎么改的】`
- 其他：`【待填】`

## 八、和原始仓库的关系

代码来自论文作者公开仓库 https://github.com/Danh-Tai-Hoang/DeepPT ，并非本人原创。本仓库仅包含**我的复现记录、运行步骤与结果整理**，未修改任何原作者代码逻辑（或：仅修改了 `【具体文件】` 的路径配置）。原仓库 License 为**仅限非商业学术研究用途**，本仓库同样遵守此限制。

## 九、从这里延伸 / 可改进方向

- 把 ResNet50 换成 DINOv2 或 ViT 特征，对比下游预测相关系数（视觉基础模型表征能力）
- 自编码器的 2048→512 本质上是一次特征降维，可加消融：512 vs 256 vs 128 维的精度-计算量曲线（对应模型压缩与加速）
- 把特征提取部分导出 ONNX 做 INT8 量化，比较推理延迟（对应边缘部署）

## 十、参考

- 论文：https://doi.org/10.1038/s43018-024-00754-9 （Nature Cancer 2024）
- 原文代码：https://github.com/Danh-Tai-Hoang/DeepPT
