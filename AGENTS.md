# 仓库贡献指南

## 项目结构

`sentence_transformers/` 按模型系列组织代码，分为 `sentence_transformer/`、`cross_encoder/`、
`sparse_encoder/` 和 `multi_vector_encoder/`。每个系列都有自己的模型卡模板 `model_card_template.md`。
添加辅助函数前，先检查 `base/`、`backend/` 和 `util/` 中是否已有可复用的实现。

`tests/` 的目录结构与源码包一致。共享的 pytest 夹具（fixtures）定义在 `tests/conftest.py` 中。
`examples/` 提供可直接运行的应用示例和训练脚本。`docs/` 存放 Sphinx 文档源文件，
图片和其他静态资源分别位于 `docs/img/` 和 `docs/_static/`。

## 本地开发命令

激活 Python 3.10 或更高版本的虚拟环境后，在仓库根目录运行以下命令。

- `python -m pip install -e ".[dev]"` 以可编辑模式安装本项目及其开发依赖。
- `pre-commit install` 启用 Git 提交钩子。运行 `pre-commit run --all-files`，用 Ruff 检查代码、
  自动修复部分问题并格式化代码，同时用 typos 检查拼写。
- `python examples/sentence_transformer/applications/computing-embeddings/computing_embeddings.py`
  运行句向量示例并打印结果。首次运行时会自动下载预训练模型。
- `uv pip install --group docs` 安装文档依赖。运行 `make docs` 构建文档，再打开
  `docs/_build/index.html` 预览站点。

## 代码风格与命名规范

每级缩进使用 4 个空格。函数和变量采用 `snake_case`，类名采用 `PascalCase`。
Ruff 的目标行宽为 119 个字符。在源码包和测试模块中加入 `from __future__ import annotations`。
为公共 API 添加类型注解，并使用 Google 风格的文档字符串。

## 测试指南

测试文件按 `test_*.py` 命名，测试函数按 `test_*` 命名。每次修复缺陷时，都要通过项目支持的公共接口
编写回归测试。优先运行与改动相关的测试文件，例如 `pytest tests/sentence_transformer/test_compute_embeddings.py`。

`pytest` 默认跳过标记为 `slow` 或 `custom` 的测试。可分别运行 `pytest -m slow` 或 `pytest -m custom`
执行对应的测试组。运行 `make test-cov` 可在终端查看覆盖率并生成 HTML 报告。仓库未设最低覆盖率要求。

## 提交与拉取请求（PR）

提交标题使用简短的祈使句，例如 `Reject empty language pairs in multilingual MSE evaluation`。
近期部分提交使用了 `[fix]` 或 `[docs]` 前缀。

提交 PR 前，先查阅尚未关闭和近期已关闭的议题（Issue）与 PR。在 PR 描述中附上相关链接，说明改动动机、
问题根因和解决方案。修复缺陷时，提供可运行的复现示例、预期结果与实际结果、相关依赖版本及异常堆栈（如有）。
列出执行过的测试命令、运行结果和跳过的检查。涉及性能优化时，请提供改动前后的实测数据。

除修复缺陷外，保持现有模型的输出和公共 API 的行为不变。同步更新受影响的文档和示例。
有关待评审 PR 的数量限制和维护者编辑权限，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
