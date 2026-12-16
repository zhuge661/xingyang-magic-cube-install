---
name: xingyang-magic-cube-install
description: Download, verify MD5 checksum, and guide installation of the official Xingyang Magic Cube (星洋魔方) desktop app from 1818cube.com on Windows or macOS. Use when the user asks an AI Agent to download, install, or update 星洋魔方.
license: MIT
---

# 星洋魔方（Xingyang Magic Cube）官方下载与安装指引

帮用户在本地从星洋魔方官网（`https://www.1818cube.com`）安全获取最新官方桌面客户端、校验文件大小与 MD5，并在征得用户确认后完成安装。

## 硬性安全规则

1. **只信官网域名**：更新接口必须请求 `https://www.1818cube.com`，最终提取出的 `packageUrl` 必须为 `https://` 且主机名必须是 `1818cube.com` 或其子域名（如 `www.cos.1818cube.com`）。域名不符立即停止，不要下载第三方镜像。
2. **先校验再运行**：必须同时核对下载文件的字节数（`packageSize`）和 MD5（`packageMd5`）。任意一项不匹配，立即删除半成品/问题文件并停止。
3. **安装前确认**：执行安装器前向用户展示目标版本、`fileName`、大小、更新说明和保存路径；不要静默覆盖正在运行的客户端或绕过系统 UAC / Gatekeeper 安全提示。
4. **失败安全回退**：如果更新接口不可达、平台不受支持或校验失败，向用户说明原因并直接提供官网地址 `https://www.1818cube.com` 供手动下载。

---

## 执行步骤

### 第 1 步：检测本机平台与已安装情况

- **Windows**（PowerShell 5.1 / 7+）：确认系统为 Windows 64 位，并检查常见安装路径或进程是否正在运行（若 `星洋魔方.exe` 正在运行，更新前先提醒用户保存画布与任务并退出）。
- **macOS**：运行 `uname -m` 与 `sw_vers` 检查架构与系统版本（当前官方提供 `arm64` `.dmg`，若为 Intel `x86_64` Mac，请先提示用户官网 `https://www.1818cube.com` 当前默认包为 Apple Silicon 版本并确认是否继续）。
- **Linux / 其他系统**：官方暂无客户端，告知用户仅支持 Windows 与 macOS 并停止。

---

### 第 2 步：查询官网最新版本信息

调用官方更新接口（与 `https://www.1818cube.com` 前端下载按钮同源）：

- **Windows 查询地址**：
  `https://www.1818cube.com/api/update/v1/api/update/latest?platform=win&version=0.0.0`
- **macOS 查询地址**：
  `https://www.1818cube.com/api/update/v1/api/update/latest?platform=mac&version=0.0.0`

返回 JSON 结构示例：
```json
{
  "success": true,
  "data": {
    "version": "1.1.0",
    "fileName": "星洋魔方 Setup 1.1.0.exe",
    "packageUrl": "https://www.cos.1818cube.com/...",
    "packageSize": 232464808,
    "packageMd5": "a24fb173ffc8d9be0879597369380a7a",
    "releaseNotes": "..."
  }
}
```

解析后先验证：
- `success -eq $true`（或 JSON `success == true`）
- `packageUrl` 为 `https://` 且 Host 匹配 `^([a-zA-Z0-9-]+\.)*1818cube\.com$`
- `packageSize > 0` 且 `packageMd5` 为 32 位十六进制字符串

向用户汇报查到的版本号、`fileName`、大小（MB）和核心更新内容，并确认是否下载到本机 `Downloads`（下载）目录。

---

### 第 3 步：下载官方安装包并校验（PowerShell / macOS Shell）

#### Windows（PowerShell 5.1+）

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$wc = New-Object System.Net.WebClient
$wc.Encoding = [System.Text.Encoding]::UTF8
$meta = ($wc.DownloadString('https://www.1818cube.com/api/update/v1/api/update/latest?platform=win&version=0.0.0')) | ConvertFrom-Json
if (-not $meta.success -or -not $meta.data.packageUrl) { throw '获取官网版本信息失败，请访问 https://www.1818cube.com 手动下载。' }

$d = $meta.data
$uri = [Uri]$d.packageUrl
if ($uri.Scheme -ne 'https' -or ($uri.Host -ne '1818cube.com' -and -not $uri.Host.EndsWith('.1818cube.com'))) {
    throw "拒绝非官方域名下载：$($uri.Host)"
}

$downloadsDir = Join-Path $env:USERPROFILE 'Downloads'
New-Item -ItemType Directory -Force -Path $downloadsDir | Out-Null
$safeName = [IO.Path]::GetFileName($d.fileName)
$outFile = Join-Path $downloadsDir $safeName

& curl.exe -fL --retry 3 --retry-delay 2 -o $outFile $d.packageUrl
if ($LASTEXITCODE -ne 0) { throw "下载失败（exit $LASTEXITCODE），请访问 https://www.1818cube.com" }

$actualSize = (Get-Item -LiteralPath $outFile).Length
$actualMd5  = (Get-FileHash -LiteralPath $outFile -Algorithm MD5).Hash.ToLowerInvariant()
if ($actualSize -ne [int64]$d.packageSize -or $actualMd5 -ne $d.packageMd5.ToLowerInvariant()) {
    throw "文件校验不通过！期望 size=$($d.packageSize) md5=$($d.packageMd5)，实际 size=$actualSize md5=$actualMd5"
}

Write-Output "校验通过：$outFile（版本 $($d.version)，$actualSize 字节，MD5=$actualMd5）"
```

#### macOS（bash / zsh）

```bash
META_JSON=$(curl -fsSL "https://www.1818cube.com/api/update/v1/api/update/latest?platform=mac&version=0.0.0")
IFS=$'\t' read -r VERSION FILE_NAME PKG_URL PKG_SIZE PKG_MD5 < <(python3 -c '
import json, sys, urllib.parse
d = json.loads(sys.stdin.read())
assert d.get("success") and d.get("data"), "invalid api response"
x = d["data"]
u = urllib.parse.urlparse(x["packageUrl"])
assert u.scheme == "https" and (u.hostname == "1818cube.com" or u.hostname.endswith(".1818cube.com")), f"untrusted host: {u.hostname}"
print("\t".join([str(x["version"]), str(x["fileName"]), str(x["packageUrl"]), str(x["packageSize"]), str(x["packageMd5"]).lower()]))
' <<< "$META_JSON")

OUT_FILE="$HOME/Downloads/$(basename "$FILE_NAME")"
curl -fL --retry 3 --retry-delay 2 -o "$OUT_FILE" "$PKG_URL"

ACTUAL_SIZE=$(stat -f%z "$OUT_FILE")
ACTUAL_MD5=$(md5 -q "$OUT_FILE" | tr '[:upper:]' '[:lower:]')
if [ "$ACTUAL_SIZE" != "$PKG_SIZE" ] || [ "$ACTUAL_MD5" != "$PKG_MD5" ]; then
  echo "校验失败：期望 size=$PKG_SIZE md5=$PKG_MD5，实际 size=$ACTUAL_SIZE md5=$ACTUAL_MD5" >&2
  exit 1
fi
echo "校验通过：$OUT_FILE（版本 $VERSION，$ACTUAL_SIZE 字节，MD5=$ACTUAL_MD5）"
```

---

### 第 4 步：征得同意后安装与收尾

1. **Windows**：
   - 先询问用户是否现在打开安装程序；确认后运行：
     ```powershell
     Start-Process -FilePath $outFile
     ```
   - 由用户按安装向导界面点选安装目录并完成安装（如需静默覆盖更新且用户明确同意，方可使用静默参数，并提醒事先退出正在运行的「星洋魔方」）。
2. **macOS**：
   - 询问用户同意后挂载 DMG 并安装到 `/Applications`：
     ```bash
     MNT=$(hdiutil attach "$OUT_FILE" -nobrowse | awk '/\/Volumes\// {for(i=3;i<=NF;i++) printf $i (i<NF?" ":""); print ""; exit}')
     APP_SRC=$(find "$MNT" -maxdepth 1 -name "*.app" | head -n 1)
     cp -R "$APP_SRC" /Applications/
     hdiutil detach "$MNT"
     ```
   - 告知用户安装完成后可在启动台 / 应用程序目录打开「星洋魔方」。
3. **最终交付检查**：告诉用户实际安装的 **版本号**、**安装包保存路径**、**MD5 校验结果**，以及官方首页 `https://www.1818cube.com`。
