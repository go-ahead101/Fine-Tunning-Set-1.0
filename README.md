# 大语言模型 Fine-Tuning 实验集

本仓库收集多组基于 **Unsloth** 与 **Qwen 系列** 的微调实验脚本与配套数据/依赖，各子目录相互独立，可按场景分别运行。

## 技术栈（共性）

- **框架**：[Unsloth](https://github.com/unslothai/unsloth)（`FastLanguageModel` / `FastVisionModel`）
- **基座模型**：以 **Qwen2.5-7B-Instruct** 为主；视觉任务使用 **Qwen2.5-VL-3B-Instruct**
- **微调方式**：以 **LoRA** 为主，部分任务结合 **4bit 量化**、**梯度检查点** 以节省显存
- **依赖**：各子目录均提供 `requirements.txt`（含 `torch`、`transformers`、`trl`、`vllm`、`wandb` 等；PyTorch 为 CUDA 12.1 构建，请按本机环境调整）

运行前请在本机将脚本中的**模型本地路径**（如 `/root/autodl-tmp/models/...`）改为你自己的权重目录，并确认显存与 CUDA 版本匹配。

---

## 子项目一览

| 目录 | 说明 | 主脚本 | 数据/说明 |
|------|------|--------|-----------|
| [Alpaca tunning](./Alpaca%20tunning/) | 通用 **Alpaca** 格式指令跟随微调（instruction / input / output） | `Qwen2_5_(7B)_Alpaca-2.py` | `【数据集】alpaca-cleaned/alpaca_data_cleaned.json` |
| [Medical diagnosis](./Medical%20diagnosis/) | **中文医疗对话** 场景微调 | `Qwen2_5_(7B)_医疗微调.py` | `【数据集】中文医疗数据/` 下多科室 CSV |
| [car insurance](./car%20insurance/) | **汽车保险承保** 多模态：图文理解与回答 | `qwen_vl_car_insurance_train.py` | 脚本内为 Excel 图片路径+问答流程，需自备业务 Excel 与图片 |
| [math teacher](./math%20teacher/) | **数学推理** 方向：与 GSM8K 等格式配合的 GRPO 类训练流程 | `Qwen2_5_(7B)_R1.py` | `【数据集】gsm8k/`，见该目录 `README.md` |

---

## 快速开始

1. 进入对应子目录，安装依赖（若本地无 CUDA 12.1，请按 [PyTorch 官网](https://pytorch.org/) 选择合适 wheel 后再装其余包）：

   ```bash
   pip install -r requirements.txt
   ```

2. 修改脚本中的 `model_name` / 数据路径，使其指向本机资源。

3. 按子项目说明运行主脚本（多为 Python 直跑，部分源自 Jupyter 导出，保留 `# In[1]:` 等单元格标记不影响执行）。

4. 若使用 W&B 等，请在脚本或环境中配置 API 与项目名。

---

## 目录结构（简）

```
.
├── Alpaca tunning/          # Alpaca 指令微调
├── Medical diagnosis/       # 医疗领域微调
├── car insurance/           # 车险多模态（Qwen2.5-VL）微调
├── math teacher/            # 数学/GRPO 相关微调
└── README.md
```

---

## 说明

- 本仓库为学习与实验代码集合，**生产使用前请自行评估安全、合规与模型输出**；医疗、保险等场景尤需注意监管与责任边界。
- 各子项目 `requirements.txt` 版本为记录时的环境快照，升级框架时请留意 Unsloth / Qwen 与 `transformers` 的兼容性。

如有新增子项目，建议在本 `README` 的表格中补一行，便于后续检索。
