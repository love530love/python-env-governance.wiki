Welcome to the python-env-governance wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔰 Python 多版本环境治理理念篇</h1>
<blockquote>
<p>本页是 GitHub 仓库 <a href="https://github.com/love530love/python-env-governance">python-env-governance</a> 的 Wiki 页面之一，用于介绍该项目核心理念：<strong>三维治理 / 四级隔离 / 五项自治原则</strong>，是整套实用 Python 环境治理框架的基石。</p>
</blockquote>
<hr>
<h2>🔬 一、三维治理</h2>
<p><strong>通过对路径、构建、调度三个维度的分层治理，展开全链路可控的开发环境。</strong></p>

治理维度 | 目标 | 实现方案
-- | -- | --
路径治理 | 统一盘符、简短可读 | 推荐 Conda 安装于 D:\Conda，环境移至 D:\PyEnv
构建治理 | 工具错分、版本可控 | 在 Conda 环境中安装 poetry/uv/hatch，不直接加入 .venv
调度治理 | 多层分工，程序运行与构建解耦 | 通过 .venv 进行应用运行，构建调度分离


<hr>
<h2>🔰 三、五项自治原则</h2>
<p><strong>保证环境可维护、可跟踪、可复环、可分发。</strong></p>
<ol>
<li>
<p><strong>路径独立</strong>：环境和工具均安装在定义盘符，避免 C:系统盘污染</p>
</li>
<li>
<p><strong>版本封装</strong>：Conda 环境的 Python 版本和工具包指定版本</p>
</li>
<li>
<p><strong>工具随项目</strong>：在 <code inline="">.venv</code> 中重复安装 poetry/uv/hatch</p>
</li>
<li>
<p><strong>最小权限</strong>：无需系统级别安装，不修改 PATH</p>
</li>
<li>
<p><strong>可复环、可移植</strong>：<code inline="">.venv</code>、Docker 镜像、WSL 子系统均支持导出/导入</p>
</li>
</ol>
<hr>
<h2>🖊 推荐阅读</h2>
<ul>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/%E8%B7%AF%E5%BE%84%E7%BC%96">路径篇: 统一盘符和 Conda 安装策略</a></p>
</li>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/03-%E7%89%88%E6%9C%AC%E7%BC%96">版本篇: Conda 多版本环境创建和切换</a></p>
</li>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/04-%E5%B7%A5%E5%85%B7%E9%93%BE%E7%BC%96">工具链篇: Poetry / UV 隔离实践</a></p>
</li>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/05-%E9%A1%B9%E7%9B%AE%E5%A4%8D%E7%8E%AF%E7%BC%96">项目复环篇: 构建、移植、复环框架</a></p>
</li>
</ul>
<hr>
<p>🌟 如您喜欢本框架理念，请 Star 本仓库，或 Fork 自行扩展。</p></body></html><!--EndFragment-->
</body>
</html># Python 多版本环境治理理念篇

> 本页是 GitHub 仓库 [[python-env-governance](https://github.com/love530love/python-env-governance)](https://github.com/love530love/python-env-governance) 的 Wiki 页面之一，用于介绍该项目核心理念：**三维治理 / 四级隔离 / 五项自治原则**，是整套实用 Python 环境治理框架的基石。

---

## 🔬 一、三维治理

**通过对路径、构建、调度三个维度的分层治理，展开全链路可控的开发环境。**

| 治理维度 | 目标             | 实现方案                                      |
| ---- | -------------- | ----------------------------------------- |
| 路径治理 | 统一盘符、简短可读      | 推荐 Conda 安装于 `D:\Conda`，环境移至 `D:\PyEnv`   |
| 构建治理 | 工具错分、版本可控      | 在 Conda 环境中安装 poetry/uv/hatch，不直接加入 .venv |
| 调度治理 | 多层分工，程序运行与构建解耦 | 通过 `.venv` 进行应用运行，构建调度分离                  |

---

## 🔹 二、四级隔离

**将环境从系统、版本、构建工具、项目层层隔离，实现综合隔离效果。**

| 隔离层级 | 对象                | 操作方式                                         |
| ---- | ----------------- | -------------------------------------------- |
| 系统隔离 | Conda base 环境     | 只保留 Conda 核心功能，不装入任何第三方包                     |
| 版本隔离 | Conda 多 Python 环境 | `conda create -p D:\PyEnv\py310 python=3.10` |
| 工具隔离 | poetry/uv/hatch 等 | 安装于 Conda 环境中，不作为运行时环境                       |
| 项目隔离 | `.venv`           | `.venv` 所有依赖本地化，可移植、可复环                      |

---

## 🔰 三、五项自治原则

**保证环境可维护、可跟踪、可复环、可分发。**

1. **路径独立**：环境和工具均安装在定义盘符，避免 C:系统盘污染
2. **版本封装**：Conda 环境的 Python 版本和工具包指定版本
3. **工具随项目**：在 `.venv` 中重复安装 poetry/uv/hatch
4. **最小权限**：无需系统级别安装，不修改 PATH
5. **可复环、可移植**：`.venv`、Docker 镜像、WSL 子系统均支持导出/导入

---

## 🖊 推荐阅读

* [[路径篇: 统一盘符和 Conda 安装策略](https://github.com/love530love/python-env-governance/wiki/%E8%B7%AF%E5%BE%84%E7%BC%96)](https://github.com/love530love/python-env-governance/wiki/%E8%B7%AF%E5%BE%84%E7%BC%96)
* [[版本篇: Conda 多版本环境创建和切换](https://github.com/love530love/python-env-governance/wiki/03-%E7%89%88%E6%9C%AC%E7%BC%96)](https://github.com/love530love/python-env-governance/wiki/03-%E7%89%88%E6%9C%AC%E7%BC%96)
* [[工具链篇: Poetry / UV 隔离实践](https://github.com/love530love/python-env-governance/wiki/04-%E5%B7%A5%E5%85%B7%E9%93%BE%E7%BC%96)](https://github.com/love530love/python-env-governance/wiki/04-%E5%B7%A5%E5%85%B7%E9%93%BE%E7%BC%96)
* [[项目复环篇: 构建、移植、复环框架](https://github.com/love530love/python-env-governance/wiki/05-%E9%A1%B9%E7%9B%AE%E5%A4%8D%E7%8E%AF%E7%BC%96)](https://github.com/love530love/python-env-governance/wiki/05-%E9%A1%B9%E7%9B%AE%E5%A4%8D%E7%8E%AF%E7%BC%96)

---

🌟 如您喜欢本框架理念，请 Star 本仓库，或 Fork 自行扩展。