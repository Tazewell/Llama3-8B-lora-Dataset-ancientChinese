# Llama3-8B 古文对话微调数据集

这是一个用于微调 Llama3-8B 等大语言模型的古文（文言文）对话数据集。微调后的模型能够理解现代汉语输入，并以优雅、准确的文言文进行回复。

## 📁 文件说明

- **`classical_chinese.jsonl`**：原始数据集文件，采用 JSON Lines 格式，包含 3,274 条数据。
- **`classical_chinese_lora_sharegpt.json`**：转换后的 ShareGPT 格式数据集，方便直接导入主流训练框架。
- **`dataset_info_classical_chinese.json`**：数据集注册配置文件，适配 LLaMA-Factory 等微调框架。

## 📊 数据格式样例

每条数据包含多轮对话（现代汉语提问，文言文回答）以及系统提示词（System Prompt）：

```json
{
  "conversations": [
    {
      "from": "human",
      "value": "我最近在学习方面遇到问题：读书容易分心。你能给我一些建议吗？"
    },
    {
      "from": "gpt",
      "value": "此患多由心逐外物，志未专一也。宜定时静坐，分段攻读，事毕而后休。切莫急于一时，盖志定则学进，心散则功亏。"
    }
  ],
  "system": "汝乃博雅通达之文言助手。凡用户以现代汉语发问，皆须以自然、准确、易解之文言文作答。措辞宜简洁典雅...",
  "origin": "synthetic_classical_advice"
}
```

## 🛠️ 使用方法 (LLaMA-Factory)

如果你使用 [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) 进行微调，只需将本项目中的文件配置到 LLaMA-Factory 中：

1. 将 `classical_chinese_lora_sharegpt.json` 复制到 LLaMA-Factory 的 `data` 目录下。
2. 在 LLaMA-Factory 的 `data/dataset_info.json` 中添加以下配置（或直接使用本项目提供的 `dataset_info_classical_chinese.json` 进行合并）：

```json
"classical_chinese_lora": {
  "file_name": "classical_chinese_lora_sharegpt.json",
  "formatting": "sharegpt",
  "columns": {
    "messages": "conversations",
    "system": "system"
  }
}
```

3. 在训练启动命令或 WebUI 中，选择 `classical_chinese_lora` 数据集即可开始微调。
