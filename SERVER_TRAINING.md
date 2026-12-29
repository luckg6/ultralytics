# 服务器训练说明

在仓库根目录安装项目后，运行 `python scripts/check_server_env.py --data <数据集YAML> --require-cuda` 检查环境。训练前用 `python scripts/train_obb.py --config <实验配置> --dry-run` 核对参数。

- 论文主实验看 `experiments/dior_official/` 和 `experiments/hrsid/`。
- 第四章历史筛选协议见 [实验索引](experiments/chapter4/README.md)。新服务器确定后再配置数据路径、设备和缓存。
- 复现论文表格时按 `paper/ippr2026/main.pdf`：DIOR-R official 使用 batch 32，HRSID-derived OBB 使用 batch 8。
- 所有模型从同一个官方参考 checkpoint 独立起训，不从 A/B 的 `best.pt` 拼接续训。

## AutoDL 第四章单卡实验

使用 PyTorch 2.5.1、Python 3.12、CUDA 12.4 基础镜像。无卡模式只准备代码、依赖和数据。训练配置使用 DIOR-R 官方划分，输出写入数据盘。

### 无卡模式准备

在服务器执行以下命令。若已克隆仓库，进入仓库执行 `git pull --ff-only` 即可。

```bash
cd /root
git clone --depth 1 https://gitee.com/luckgong/ultralytics.git
cd /root/ultralytics
python -m pip install -e .
mkdir -p /root/autodl-tmp/datasets /root/autodl-tmp/runs/obb
mkdir -p weights/checkpoints/chapter4/dior_official/seed42/baseline
```

用 SFTP 上传两个文件。

| Windows 本地文件 | 服务器目录 |
| --- | --- |
| `C:/E/datasets/YOLODIOR-R-official.tar` | `/root/autodl-tmp/datasets/` |
| `C:/E/github/ultralytics/weights/checkpoints/chapter4/dior_official/seed42/baseline/best.pt` | `/root/ultralytics/weights/checkpoints/chapter4/dior_official/seed42/baseline/` |

在服务器仓库根目录校验上传文件，校验通过后解压。压缩包自带 `YOLODIOR-R-official/` 顶层目录。

```bash
sha256sum -c <<'EOF'
3eff84b98df3b9038240b16c53b89f56fc6555be83ca92ea0623782357fae291  /root/autodl-tmp/datasets/YOLODIOR-R-official.tar
faf507d20122d1528870515dc85c8e497f40a38c2d6c1e40c1027fed59996302  weights/checkpoints/chapter4/dior_official/seed42/baseline/best.pt
EOF
```

```bash
tar -xf /root/autodl-tmp/datasets/YOLODIOR-R-official.tar -C /root/autodl-tmp/datasets
python scripts/check_server_env.py --env autodl_chapter4
python scripts/train_obb.py --config experiments/chapter4/lsknet_t_sgc_dior_official.yaml --env autodl_chapter4 --dry-run
```

检查 train、val、test 的原始图像数依次为 5862、5863、11738。无卡模式的 CUDA 状态应为 `False`。

### 有卡模式复评基线

关机后按单卡模式重新开机。确认 GPU 可用后，复评第四章 seed 42 基线。

```bash
cd /root/ultralytics
python scripts/check_server_env.py --env autodl_chapter4 --require-cuda
python scripts/evaluate_experiment_suite.py \
  --weights weights/checkpoints/chapter4/dior_official/seed42/baseline/best.pt \
  --variants Baseline --data ultralytics/cfg/datasets/DIOR-official-autodl.yaml \
  --device 0 --workers 8 --split test --imgsz 640 \
  --project /root/autodl-tmp/runs/obb/baseline_eval \
  --out /root/autodl-tmp/runs/obb/baseline_seed42
```

核对 `/root/autodl-tmp/runs/obb/baseline_seed42.md`。历史筛选记录的全目标 mAP50、mAP50:95 和小目标 mAP50、mAP50:95 依次为 73.68、56.87、27.69、18.14。若差异明显，先核对数据和评估设置。

### SGC 训练

基线复评通过后，在持久终端中运行需要的种子。先补 3407 和 2026，恢复单独 SGC 权重时再跑 42。每次使用独立运行名。

```bash
python scripts/train_obb.py --config experiments/chapter4/lsknet_t_sgc_dior_official.yaml \
  --env autodl_chapter4 --seed 3407 --name dior_official_lsknet_t_sgc_s3407
```

训练参数为 100 epochs、`imgsz=640`、`batch=16`、`cache=ram`。该次最佳权重位于 `/root/autodl-tmp/runs/obb/dior_official_lsknet_t_sgc_s3407/weights/best.pt`。
