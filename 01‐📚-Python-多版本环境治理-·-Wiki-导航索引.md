
---

# 📚 Python 多版本环境治理 · Wiki 导航索引

> 本 Wiki 系列围绕仓库 [[python-env-governance](https://github.com/love530love/python-env-governance)](https://github.com/love530love/python-env-governance) 所提出的 “三维治理 / 四级隔离 / 五项自治” 原则，详解如何在 Windows 本地构建一套稳定、可迁移、可教学的 Python 多版本开发环境。

---

## 🧠 理念篇：三维治理框架

* [[治理总览：理念与原则](https://chatgpt.com/c/%E7%90%86%E5%BF%B5%E7%AF%87-%E4%B8%89%E7%BB%B4%E6%B2%BB%E7%90%86%E6%A1%86%E6%9E%B6)](./理念篇-三维治理框架)

  * 三维治理：版本 / 工具 / 项目 三场景解耦
  * 四级隔离：Base / Conda / 工具链 / 项目 `.venv`
  * 五项自治原则：路径最短 / 权限最小 / 工具解耦 / 项目自含 / 零依赖迁移

---

## 📁 路径篇：构建统一目录结构

* [[路径结构规范](https://chatgpt.com/c/%E8%B7%AF%E5%BE%84%E7%AF%87-%E7%BB%9F%E4%B8%80%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84%E8%A7%84%E8%8C%83)](./路径篇-统一目录结构规范)

  * 为什么要路径治理
  * Conda 主路径、环境路径、项目路径的推荐规范
  * `envs/` 目录 vs 自定义路径的对比
  * `.venv` 的位置和依赖结构
  * 推荐路径树状图与激活方式区别

---

## 🧩 版本篇：多版本 Conda 管理实战

* [[Anaconda 多版本策略](https://chatgpt.com/c/%E7%89%88%E6%9C%AC%E7%AF%87-Conda%E5%A4%9A%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86%E5%AE%9E%E6%88%98)](./版本篇-Conda多版本管理实战)

  * Conda 安装路径精简方案（D:\Conda）
  * Conda Base 精简与隔离建议
  * 使用 `-p` 创建版本环境（D:\PyEnv\py310 等）
  * 多版本切换与激活技巧
  * Conda vs MSYS2 的兼容路径对照

---

## 🛠 工具链篇：构建环境与运行环境隔离

* [[构建工具链隔离实践](https://chatgpt.com/c/%E5%B7%A5%E5%85%B7%E9%93%BE%E7%AF%87-%E6%9E%84%E5%BB%BA%E5%B7%A5%E5%85%B7%E9%9A%94%E7%A6%BB%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5)](./工具链篇-构建工具隔离最佳实践)

  * 构建工具链为什么要隔离？
  * Conda 环境安装 poetry / uv / hatch / pipenv
  * `.venv` 本地工具封装技巧
  * 工具链与 `.venv` 的构建解耦原则
  * 路径树状图 + PyCharm / 终端配套路径说明

---

## 🚀 项目篇：模板设计与迁移复现

* [[项目结构模板与环境复现](https://chatgpt.com/c/%E9%A1%B9%E7%9B%AE%E7%AF%87-%E6%A8%A1%E6%9D%BF%E4%B8%8E%E8%BF%81%E7%A7%BB%E5%A4%8D%E7%8E%B0)](./项目篇-模板与迁移复现)

  * 项目标准目录结构（含 `.venv`）
  * `.venv` + Conda + Docker + WSL 快照迁移对比
  * `.venv` 打包技巧、路径复原建议
  * PowerShell 快速创建 / 打包项目脚本示例
  * 教学场景下的分发复现指南

---

## 📜 附录：工具脚本参考

* [[PowerShell 脚本集锦](https://chatgpt.com/c/%E9%99%84%E5%BD%95-%E9%85%8D%E5%A5%97%E5%B7%A5%E5%85%B7%E8%84%9A%E6%9C%AC)](./附录-配套工具脚本)

  * `init_project.ps1`：创建项目结构 + .venv
  * `export_conda_envs.ps1`：导出 Conda 环境路径清单
  * `package_project.ps1`：将项目及其虚拟环境打包为 zip
  * `create_venv_template.ps1`：一键创建 `.venv` + 初始化构建文件

---

## 📎 推荐搭配阅读

* 💡 [[原理解读：CSDN 博文](https://aicity.blog.csdn.net/article/details/149055334)](https://aicity.blog.csdn.net/article/details/149055334)
* 🗂️ [[主项目仓库 README](https://github.com/love530love/python-env-governance)](https://github.com/love530love/python-env-governance)
* 📁 [[docs/ 完整章节](https://github.com/love530love/python-env-governance/tree/main/docs)](https://github.com/love530love/python-env-governance/tree/main/docs)

---

📬 **欢迎反馈建议与贡献内容！你可以在 Issue 中提出，也欢迎 PR 补充 Wiki 页面。**

---

