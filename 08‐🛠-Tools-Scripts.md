以下是一些可能所需的 `.ps1` 脚本合集。

---

## 📁 `tools/init_project.ps1`

初始化一个标准项目目录，并基于指定 Conda 环境创建 `.venv`：

```powershell
param(
    [string]$ProjectPath = "I:\DevProjects\MyNewProject",
    [string]$PythonVersion = "3.10"
)

# Conda 环境路径
$CondaRoot = "D:\PyEnv"
$TargetEnv = "$CondaRoot\py$($PythonVersion -replace '\.','')"

# 初始化项目目录
New-Item -ItemType Directory -Force -Path $ProjectPath | Out-Null
New-Item -ItemType Directory -Force -Path "$ProjectPath\data", "$ProjectPath\models", "$ProjectPath\scripts" | Out-Null
New-Item -ItemType File -Path "$ProjectPath\README.md" | Out-Null

# 激活 Conda 环境
& "D:\Conda\Scripts\activate.bat" $TargetEnv

# 创建 .venv
cd $ProjectPath
python -m venv .venv

Write-Host "✅ 初始化完成：$ProjectPath"
```

---

## 📁 `tools/package_project.ps1`

将项目及其 `.venv` 打包成 `.zip` 文件：

```powershell
param(
    [string]$ProjectPath = "I:\DevProjects\MyNewProject",
    [string]$ZipOutPath = "I:\Exports\MyNewProject.zip"
)

Compress-Archive -Path "$ProjectPath\*" -DestinationPath $ZipOutPath -Force
Write-Host "✅ 打包完成：$ZipOutPath"
```

---

## 📁 `tools/export_conda_envs.ps1`

导出所有 Conda 环境的路径信息，便于记录和迁移：

```powershell
$envList = conda env list | Select-String "^\S"
$outputPath = "$PSScriptRoot\conda_envs_list.txt"

$envList | ForEach-Object {
    $line = ($_ -replace "\s+", ",").Trim(',')
    Add-Content -Path $outputPath -Value $line
}

Write-Host "✅ Conda 环境列表导出到 $outputPath"
```

---

## 📁 `tools/create_venv_template.ps1`

通过 Conda 指定版本构建 `.venv` 并初始化 `pyproject.toml`：

```powershell
param(
    [string]$ProjectPath = "I:\DevProjects\MyNewProject",
    [string]$PythonVersion = "3.10"
)

$CondaEnv = "D:\PyEnv\py$($PythonVersion -replace '\.','')"
& "D:\Conda\Scripts\activate.bat" $CondaEnv

cd $ProjectPath
python -m venv .venv

# 安装 poetry 进行初始化（可选）
.\.venv\Scripts\pip.exe install poetry
.\.venv\Scripts\poetry.exe init --no-interaction

Write-Host "✅ 项目模板构建完成"
```

---

<h3>✅ 目录结构与用途</h3>

脚本名称 | 功能说明
-- | --
init_project.ps1 | 初始化项目目录结构 + 激活指定 Conda 环境 + 创建 .venv
package_project.ps1 | 打包整个项目（含 .venv）为 ZIP 文件
export_conda_envs.ps1 | 导出所有 Conda 环境路径列表
create_venv_template.ps1 | 基于指定 Python 主版本，创建标准化项目 .venv 环境




