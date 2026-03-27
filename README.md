# ConicPose

ConicPose 是一个面向椭圆环多视图几何的 Python 理论实现仓库。项目目标是把 [reference/pose.md](reference/pose.md) 中整理出的理论闭环，逐步落地为可复现、可测试的代码实现，覆盖相对位姿、错配剔除与 track 构建。

## 当前状态

当前仓库仅完成首次初始化：

- 保留理论输入文档 `reference/pose.md`
- 建立 Python 实验型项目骨架
- 复制仓库协作规范 `AGENTS.md`
- 提供后续实现所需的基础配置与文档

本次提交**不包含**算法实现，也不声称已经完成 `pose.md` 中的理论验证或工程复现。

## 项目目标

后续实现将围绕以下主线推进：

1. 单视图椭圆环合法性检查
2. 真实圆心投影恢复
3. 公共平面 / 单环局部平面两条几何分支
4. 相对位姿候选生成与物理可见性筛选
5. 错配剔除与多视图 track 构建

## 理论来源

- 主参考文档：`reference/pose.md`
- 参考文档内已汇总核心公式、边界条件与文献索引 `[R1]` 到 `[R10]`

后续实现会先把这些理论整理为更细的实现规格，再进入模块开发与测试。

## 目录结构

```text
conicpose/
├── AGENTS.md
├── README.md
├── configs/
├── docs/
│   └── superpowers/
│       ├── plans/
│       └── specs/
├── pyproject.toml
├── pyrightconfig.json
├── reference/
│   └── pose.md
├── scripts/
├── src/
│   └── conicpose/
└── tests/
```

目录职责约定：

- `src/conicpose/`：可复用的核心算法与几何模块
- `tests/`：单元测试、集成测试与最小 smoke checks
- `scripts/`：可复现实验入口
- `configs/`：参数与实验配置
- `reference/`：理论输入与参考材料
- `docs/`：设计、计划与后续实现记录

## 环境建议

项目按 Python 3.11+ 初始化，默认建议使用 `uv` 管理环境。

```bash
uv venv
uv sync --group dev
```

当前 `pyproject.toml` 仅提供最小开发基线：

- `pytest`：后续测试
- `ruff`：代码风格与基础静态检查

## 后续开发建议

推荐按以下顺序推进下一阶段：

1. 将 `reference/pose.md` 细化为 implementation-facing spec
2. 明确第一批可实现的基础模块边界
3. 以测试驱动方式实现 `src/conicpose/` 中的核心几何逻辑
4. 为每个理论子模块补齐最小验证数据与测试

## 许可与发布

当前仓库尚未添加许可证与发布流程配置；如需公开分发，可在后续提交中补充。

