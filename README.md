# ARCS SDK Documentation v1.2

这是 ARCS SDK v1.2 的文档源文件仓库，用于 Read the Docs 自动构建。

## 📖 在线文档

- **Read the Docs**: https://arcs-sdk.readthedocs.io
- **开发版本**: https://arcs-sdk.readthedocs.io/en/develop-v1.2/

## 🔨 本地构建

```bash
cd docs
pip install -r requirements.txt
make -C zh html
```

## 📦 包含内容

- ✅ 文档源文件（.rst, .md）
- ✅ Sphinx 配置（conf.py）
- ✅ Sphinx 扩展插件（_ext/）
- ✅ 预生成的 API 文档（_static/api_doc/）
- ❌ SDK 业务代码（不包含）

## 📅 更新信息

- **版本**: v1.2
- **分支**: develop/v1.2
- **用途**: Read the Docs 文档构建

---

**注意**: 此分支仅用于文档构建，不包含 SDK 源代码。

