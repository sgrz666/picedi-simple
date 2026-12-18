# picedi-simple — Picture Edit 核心代码精简镜像

这是 [`sgrz666/picture-edit`](https://github.com/sgrz666/picture-edit) 的**核心代码精简版**：只保留可复用的源码、脚本、测试、配置与文档，整个仓库（含单次提交历史）控制在 100 MB 以内，便于快速克隆、阅读和二次开发。

完整仓库（含实验产物、报告、生成图、数据集索引）请访问上面的链接。

## 包含什么

| 路径 | 内容 |
|---|---|
| `src/` | 核心源码：适配器、pipeline、条件构建、Qwen21 系列控制（native_v5/v6/v7/v9/v9.1、full、union、semantic_rl 等）、姿态评测 |
| `scripts/` | 跨实验可复用入口：`train/`、`eval/`、`run/`、`data/`、`audit/`、`reports/` |
| `tests/` | 契约与回归测试（语义 RL、native v9/v9.1、几何一致性、数据管道等） |
| `configs/` | 全局配置与 JSON/YAML 资产注册表 |
| `docs/` | 设计规范与审计记录（仅 Markdown，共 113 篇） |
| `workflow/` | 单人动作迁移流水线的代码/配置（不含 runs 产物与图片） |
| `third_party/`、`union-adapter/`、`.wfsrc/`、`patches/`、`task/` | 第三方组件、适配层、WF 工具源码、补丁与任务书 |

## 不包含什么

- `experiments/`、`datasets/`、`models/`、`results/`、`reports/`、`research/`、`output/`、`visualization/` 等实验与产物目录
- 所有图片、视频、PDF、被跟踪的大型 docx/zip/tar 以及模型权重（`.pt` / `.safetensors`）
- `.workbuddy-ai/` 工作日志与临时草稿
- 仓库根下的 `_probe_*.sh` 临时探针脚本

原始仓库的 8 个符号链接（指向服务器 `/home/shangguanrz/...` 路径）在这里被替换为同名的说明桩文件（内容以 `# slim repo` 开头），避免在脱离服务器环境时产生悬空链接。

## 环境

详见 [`AGENTS.md`](AGENTS.md) 与 [`system_environment_lock.md`](system_environment_lock.md)。关键环境：

- 本地开发：Python 3.11+，PyTorch，diffusers
- Qwen21 环境：`diffusers 0.41.0.dev0`（为 Qwen-Image-2.1 保留，勿随意升级）
- 骨架评测：统一使用 SDPose-Wholebody + YOLO11x，规范见 [`docs/SDPOSE_POSE_EVAL_SPEC.md`](docs/SDPOSE_POSE_EVAL_SPEC.md)

## 快速开始

```bash
pip install -r requirements_lock.txt        # 或 requirements_qwen21.txt
pytest -q                                    # 运行契约与回归测试
```

训练/推理入口见 [`scripts/README.md`](scripts/README.md)。

## 来源

从 `picture-edit` 的 `main` 分支导出核心代码后，以单个初始提交构建，保证 git 历史同样轻量。原始全仓说明见 [`README_PICTUREEDIT_ORIGINAL.md`](README_PICTUREEDIT_ORIGINAL.md)。
