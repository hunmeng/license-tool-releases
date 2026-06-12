# license-tool 使用文档

**厂商离线许可证签发工具** —— 单文件、跨平台、命令行，无需安装 Python。
用于生成 RSA 密钥、签发**租户授权码**、生成机构 **license.xml**，并支持 CSV 批量签发。
签发出的令牌格式与签名算法与 Java 客户端完全一致，可被客户端直接验签通过。

> 本仓库仅发布可执行程序（源码不公开）。最新版本见 **[Releases](https://github.com/hunmeng/license-tool-releases/releases/latest)**。

---

## 一、下载

到 **[Releases 页面](https://github.com/hunmeng/license-tool-releases/releases/latest)** 按你的系统选择对应文件：

| 平台 | 下载文件 | 说明 |
|---|---|---|
| Windows 10/11 (x64) | `license-tool-windows-amd64.exe` | 双击或控制台运行 |
| macOS（Intel + Apple Silicon） | `license-tool-macos-universal2` | universal2 通用二进制，一份兼容两种芯片 |
| Linux x64（含 CentOS 7+） | `license-tool-linux-amd64` | 兼容较老的 glibc 发行版 |

下载后即可直接运行，无需安装任何依赖。

---

## 二、运行

### 1. 交互菜单（最简单）

不带任何参数运行，进入中文菜单，按提示选 `0-6`：

```
license-tool-windows-amd64.exe          # Windows
./license-tool-macos-universal2         # macOS
./license-tool-linux-amd64              # Linux
```

```
================ 许可证签发工具 license-tool v1.0.4 ================
  1) 生成 RSA 密钥对      (一次性，厂商初始化用)
  2) 签发租户授权码        (写入 sys_tenant.authorization)
  3) 生成 license.xml     (机构 JAR 许可证)
  4) 批量签发租户授权码     (从 CSV)
  5) 批量生成 license.xml  (从 CSV)
  6) 自测(密钥→签发→验签，确认与 Java 端互通)
  0) 退出
=====================================================================
请选择 [0-6]：
```

> 下文为统一书写方便，命令一律写作 `license-tool`，请替换为你下载的实际文件名。

### 2. macOS / Linux 首次运行准备

下载的二进制需要先加执行权限：

```bash
chmod +x license-tool-linux-amd64
./license-tool-linux-amd64
```

macOS 若被 Gatekeeper 拦截（提示“无法打开/来自身份不明的开发者”）：

```bash
xattr -d com.apple.quarantine license-tool-macos-universal2
```

---

## 三、命令参考（便于脚本化）

查看版本与帮助：

```bash
license-tool --version
license-tool --help
license-tool <子命令> --help
```

### 1) `keygen` —— 生成 RSA 密钥对（一次性）

```bash
license-tool keygen
license-tool keygen --key-size 2048      # RSA 位数，默认 2048
```

输出一对**公钥 / 私钥**（Base64）。公钥写入客户端，私钥由厂商离线保管。

### 2) `sign-tenant` —— 签发租户授权码

写入数据库 `sys_tenant.authorization` 字段。

```bash
# 交互逐条签发
license-tool sign-tenant

# 单次签发（指定 --tid 即进入非交互模式）
license-tool sign-tenant --tid 1001 --exp "2027-12-31 23:59:59" --oid hospital-beijing

# 永久授权
license-tool sign-tenant --tid 1002 --unlimited --oid hospital-beijing

# 从 license.xml 读取机构 orgId 作为 oid
license-tool sign-tenant --tid 1003 --exp "2027-12-31 23:59:59" --from-license ./license.xml
```

| 参数 | 含义 |
|---|---|
| `--tid` | 租户 ID（给出则非交互单次签发） |
| `--exp` | 到期时间，格式 `"yyyy-MM-dd HH:mm:ss"` |
| `--unlimited` | 永久授权（与 `--exp` 二选一） |
| `--oid` | 机构标识 orgId，**须与该部署的 license.xml 一致** |
| `--from-license` | 从 license.xml 读取 orgId 作为 oid（与 `--oid` 二选一） |

### 3) `gen-license` —— 生成机构 license.xml

```bash
# 交互
license-tool gen-license

# 位置参数：orgId  validUntil(yyyy-MM-dd)  输出路径  [机构名称]
license-tool gen-license hospital-beijing 2027-12-31 ./license.xml "北京某医院"
```

### 4) `batch-tenant` —— 从 CSV 批量签发租户授权码

```bash
# 用 license.xml 锚定整批 oid（推荐）
license-tool batch-tenant tenants.csv --from-license ./license.xml --out tokens.csv

# 或手动统一指定 oid
license-tool batch-tenant tenants.csv --oid hospital-beijing --out tokens.csv
```

- 输入 CSV 列：`tid,exp`（`exp` 为 `yyyy-MM-dd HH:mm:ss` 或 `unlimited`）；可选第三列 `oid`。
- `--out` 输出 `tid,oid,token` 的 CSV，便于导库。

### 5) `batch-license` —— 从 CSV 批量生成 license.xml

```bash
license-tool batch-license orgs.csv --outdir ./licenses
```

- 输入 CSV 列：`orgId,validUntil,orgName,outputPath`（后两列可空）。
- 行内未给 `outputPath` 时，按 `--outdir/license-<orgId>.xml` 命名。
- 表头大小写不敏感，兼容 Excel 导出的 BOM。

### 6) `selftest` —— 自测

```bash
license-tool selftest
```

端到端验证：生成密钥 → 签发 → 验签，并检测篡改、错误公钥等，全部通过即说明与 Java 端格式互通。首次拿到程序时建议先跑一次。

---

## 四、私钥来源（优先级）

`sign-tenant`、`gen-license`、`batch-tenant`、`batch-license` 都需要厂商私钥，按以下优先级取用：

1. 环境变量 `TL_PRIVATE_KEY`（**推荐**）
2. 命令行 `--private-key <PKCS8Base64>`
3. 命令行 `--private-key-file <路径>`
4. 以上都没有时，运行中在控制台粘贴

```powershell
# Windows PowerShell
$env:TL_PRIVATE_KEY = "MIIEv...（keygen 输出的私钥）"
license-tool gen-license hospital-beijing 2027-12-31 ./license.xml
```

```bash
# macOS / Linux
export TL_PRIVATE_KEY="MIIEv..."
license-tool sign-tenant --tid 1001 --exp "2027-12-31 23:59:59" --oid hospital-beijing
```

> ⚠️ **私钥仅厂商离线持有**，切勿放到客户服务器、配置文件，或提交到任何仓库。

---

## 五、关键规则：oid 必须等于 orgId

租户授权码里的 `oid` **必须等于该部署 license.xml 的 orgId**，Java 后端才会判为有效（机构 ↔ 租户交叉绑定）。因此：

- **推荐 `--from-license ./license.xml`**：工具会先用签发私钥的公钥验签该 license.xml（确认是同一密钥对、未被篡改），再从签名载荷读取权威 orgId，整批统一绑定，杜绝填错或用错部署的 license。
- 或用 `--oid <orgId>` 手动指定；两者都给且不一致会直接报错。
- 不指定 oid 则告警，生成的码仅在未启用机构绑定的老部署上有效。

### 每个部署的标准签发流程

```bash
# ① 为该机构签发 license.xml
license-tool gen-license hospital-beijing 2027-12-31 ./license.xml "北京某医院"

# ② 批量签发该部署下的租户授权码，oid 直接锚定上面的 license.xml
license-tool batch-tenant tenants.csv --from-license ./license.xml --out tokens.csv
```

---

## 六、首次部署：初始化密钥

1. 运行 `license-tool keygen`，得到一对公钥 / 私钥。
2. 把**公钥**配置到 Java 客户端（与客户端约定的公钥常量保持同值）。
3. 把**私钥**离线保管，设为厂商签发机器的环境变量 `TL_PRIVATE_KEY`。
4. 之后用 `sign-tenant` / `gen-license`（或批量命令）签发，客户端用内置公钥验签。

---

## 七、常见问题

**Q：Windows 运行时中文乱码？**
程序已自动将控制台切到 UTF-8，正常不会乱码。若仍异常，可在新版 Windows Terminal 中运行。

**Q：macOS 提示“无法验证开发者”？**
执行 `xattr -d com.apple.quarantine license-tool-macos-universal2` 后再运行（见第二节）。

**Q：Linux 提示 Permission denied？**
先 `chmod +x license-tool-linux-amd64` 加执行权限。

**Q：怎么确认产出的码能被 Java 端识别？**
先跑 `license-tool selftest`，全部 ✅ 即说明本机产出与客户端验签格式互通。

**Q：CentOS / 老 Linux 能用吗？**
Linux 版基于 manylinux2014 构建，兼容 CentOS 7+ 及更新的发行版。

---

## 版本

- 版本号与发布 tag 联动，`license-tool --version` 显示的版本即对应 Releases 的标签。
- 各版本变更见 [Releases](https://github.com/hunmeng/license-tool-releases/releases) 的发布说明。
