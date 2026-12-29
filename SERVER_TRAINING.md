# 服务器训练说明

在仓库根目录安装项目后，运行 `python scripts/check_server_env.py --data <数据集YAML> --require-cuda` 检查环境。训练前用 `python scripts/train_obb.py --config <实验配置> --dry-run` 核对参数。

- 论文主实验看 `experiments/dior_official/` 和 `experiments/hrsid/`。
- 第四章历史筛选协议见 [实验索引](experiments/chapter4/README.md)。新服务器确定后再配置数据路径、设备和缓存。
- 复现论文表格时按 `paper/ippr2026/main.pdf`：DIOR-R official 使用 batch 32，HRSID-derived OBB 使用 batch 8。
- 所有模型从同一个官方参考 checkpoint 独立起训，不从 A/B 的 `best.pt` 拼接续训。
