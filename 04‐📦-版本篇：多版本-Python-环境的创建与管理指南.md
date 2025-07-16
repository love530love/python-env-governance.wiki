<html>
<body>
<!--StartFragment--><html><head></head><body><p>以下是 <strong>Wiki 条目《版本篇》：多版本 Python 环境的创建与管理指南</strong> 的起草内容，聚焦如何通过 Anaconda 管理多个 Python 主版本，配合路径规范实现隔离治理。</p>
<hr>
<h2>📦 版本篇：多版本 Python 环境的创建与管理指南</h2>
<blockquote>
<p>本篇介绍如何在 Windows 系统中，通过 Anaconda 构建多版本 Python 环境，统一路径结构、规范命名规则，并实现版本隔离、快速切换与迁移复现。</p>
</blockquote>
<hr>
<h2>✅ 架构定位</h2>
<p><strong>三维治理：版本治理维度</strong></p>
<blockquote>
<p>Conda Base 环境（D:\Conda）不直接参与开发，仅用于构建多版本子环境。</p>
</blockquote>
<p><strong>四级隔离：第二级</strong></p>
<blockquote>
<p>每个主版本 Python（如 3.8 ~ 3.13）建立独立 Conda 环境，并隔离在 <code inline="">D:\Conda\envs\py310</code> 或 <code inline="">D:\PyEnv\py310</code>。</p>
</blockquote>
<hr>
<h2>📁 多版本路径方案对比</h2>

路径结构 | 示例路径 | 优点 | 缺点
-- | -- | -- | --
Conda 默认路径 | D:\Conda\envs\py310 | 简洁、自动管理 | 较难导出、迁移依赖 Conda
自定义路径 | D:\PyEnv\py310 | 路径更短、便于迁移 | 激活需显式指定路径


<hr>
<h2>📊 版本结构示意图</h2>
<pre><code class="language-text">D:\
├── Conda\
│   ├── python.exe               ← Base 环境解释器
│   └── envs\
│       ├── py38\
│       ├── py310\
│       └── py312\
└── PyEnv\
    ├── py38\
    ├── py310\
    └── py312\
</code></pre>
<hr>
<h2>🎯 实践建议</h2>
<ul>
<li>
<p>为每个主版本 Python 建立对应 Conda 环境，如 py38、py310、py312；</p>
</li>
<li>
<p>避免在 base 环境中直接开发项目；</p>
</li>
<li>
<p>不混用 <code inline="">pip install</code> 与 <code inline="">conda install</code>；</p>
</li>
<li>
<p>各版本环境中统一安装构建工具链（见工具篇）；</p>
</li>
<li>
<p>命名规范统一（建议：py310、py312 等）有助于管理。</p>
</li>
</ul>
<hr>
<h2>📚 延伸阅读</h2>
<ul>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/%E8%B7%AF%E5%BE%84%E7%AF%87">路径篇：统一磁盘与环境结构，消除路径混乱</a></p>
</li>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/%E5%B7%A5%E5%85%B7%E7%AF%87">工具篇：构建工具链隔离与本地化策略</a></p>
</li>
<li>
<p><a href="https://github.com/love530love/python-env-governance/wiki/%E7%90%86%E5%BF%B5%E7%AF%87">理念篇：三维治理、四级隔离、五项自治</a></p>
</li>
</ul>
<hr>
<p>请确认是否发布为 Wiki 内容，也可以让我接着撰写下一篇《工具篇》内容。</p></body></html><!--EndFragment-->
</body>
</html>以下是 **Wiki 条目《版本篇》：多版本 Python 环境的创建与管理指南** 的起草内容，聚焦如何通过 Anaconda 管理多个 Python 主版本，配合路径规范实现隔离治理。

---

## 📦 版本篇：多版本 Python 环境的创建与管理指南

> 本篇介绍如何在 Windows 系统中，通过 Anaconda 构建多版本 Python 环境，统一路径结构、规范命名规则，并实现版本隔离、快速切换与迁移复现。

---

## ✅ 架构定位

**三维治理：版本治理维度**

> Conda Base 环境（D:\Conda）不直接参与开发，仅用于构建多版本子环境。

**四级隔离：第二级**

> 每个主版本 Python（如 3.8 \~ 3.13）建立独立 Conda 环境，并隔离在 `D:\Conda\envs\py310` 或 `D:\PyEnv\py310`。

---

## 📁 多版本路径方案对比

| 路径结构       | 示例路径                  | 优点        | 缺点              |
| ---------- | --------------------- | --------- | --------------- |
| Conda 默认路径 | `D:\Conda\envs\py310` | 简洁、自动管理   | 较难导出、迁移依赖 Conda |
| 自定义路径      | `D:\PyEnv\py310`      | 路径更短、便于迁移 | 激活需显式指定路径       |

> 推荐初学者使用默认 `envs/` 结构，进阶用户可采用 `D:\PyEnv\` 手动控制路径。

---

## 🛠 环境创建命令参考

### ✅ Conda 默认路径方式

```bash
conda create -n py310 python=3.10 -y
conda activate py310
```

### ✅ 自定义路径方式

```bash
conda create -p D:\PyEnv\py310 python=3.10 -y
D:\Conda\Scripts\activate.bat D:\PyEnv\py310
```

> 注意：`-n` 是命名环境，自动存入 `envs`；`-p` 是手动指定路径，适合严格路径规划。

---

## 🔁 多版本管理实用命令

| 操作         | 命令示例                                              |
| ---------- | ------------------------------------------------- |
| 查看所有环境     | `conda env list`                                  |
| 激活默认环境     | `conda activate py310`                            |
| 激活指定路径环境   | `conda activate D:\PyEnv\py310`                   |
| 删除某个环境     | `conda env remove -n py310` / `-p D:\PyEnv\py310` |
| 导出环境依赖配置文件 | `conda env export -n py310 > py310.yml`           |
| 用 yml 复现环境 | `conda env create -f py310.yml`                   |

---

## 📊 版本结构示意图

```text
D:\
├── Conda\
│   ├── python.exe               ← Base 环境解释器
│   └── envs\
│       ├── py38\
│       ├── py310\
│       └── py312\
└── PyEnv\
    ├── py38\
    ├── py310\
    └── py312\
```

---

## 🎯 实践建议

* 为每个主版本 Python 建立对应 Conda 环境，如 py38、py310、py312；
* 避免在 base 环境中直接开发项目；
* 不混用 `pip install` 与 `conda install`；
* 各版本环境中统一安装构建工具链（见工具篇）；
* 命名规范统一（建议：py310、py312 等）有助于管理。

---

## 📚 延伸阅读

* [[路径篇：统一磁盘与环境结构，消除路径混乱](https://github.com/love530love/python-env-governance/wiki/%E8%B7%AF%E5%BE%84%E7%AF%87)](https://github.com/love530love/python-env-governance/wiki/路径篇)
* [[工具篇：构建工具链隔离与本地化策略](https://github.com/love530love/python-env-governance/wiki/%E5%B7%A5%E5%85%B7%E7%AF%87)](https://github.com/love530love/python-env-governance/wiki/工具篇)
* [[理念篇：三维治理、四级隔离、五项自治](https://github.com/love530love/python-env-governance/wiki/%E7%90%86%E5%BF%B5%E7%AF%87)](https://github.com/love530love/python-env-governance/wiki/理念篇)

---

