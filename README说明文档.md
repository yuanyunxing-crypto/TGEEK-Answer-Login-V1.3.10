# TGEEK Answer Login V1.3.7

> 智生活 · 高效率 | Apache Answer 登录外观管理系统

TGEEK Answer Login 是独立运行的登录页面定制服务，适用于 OpenWrt Docker 与外部 Nginx 部署环境。无需修改 Apache Answer 原始镜像、登录认证或业务数据库。

## 1. 功能介绍

- 电脑端左右分栏，手机端全屏背景及透明登录区域。
- 背景图片、品牌 Logo 独立上传管理；Logo 不参与背景随机切换。
- 自定义欢迎标题、主标语、副标语、标语位置、对齐、颜色与字号。
- 手机端标语独立开关；电脑和手机 Logo 尺寸独立设置。
- 背景比例、亮度、遮罩、填充方式调整。
- 自定义底部品牌签名、版权及官方网站。
- 配置导出、持久化存储、Docker 自动启动。

## 2. 环境与端口

| 项目 | 要求或示例 |
| --- | --- |
| 系统 | OpenWrt，已安装 Docker |
| 架构 | x86_64 / ARM64（取决于基础镜像支持情况） |
| Python | 容器内 Python 3.12 Alpine |
| Apache Answer | 已安装并正常运行 |
| OpenWrt LAN IP | `192.168.2.1` |
| Answer 服务 | `192.168.2.1:9079` |
| TGEEK 管理及资源 | `192.168.2.1:9082` |
| 外部 Nginx | `192.168.2.4` |
| HTTPS 入口 | `https://nas.tgeektech.com:9081` |
| 数据目录 | `/opt/tgeek-answer-login` |

其他部署环境请替换示例地址。9083 不使用，无需本地 Nginx 容器。

```mermaid
flowchart TD
    U[浏览器 HTTPS 9081] --> N[Nginx 192.168.2.4]
    N -->|原有业务| A[Answer 192.168.2.1:9079]
    N -->|CSS / 图片| T[TGEEK Login 192.168.2.1:9082]
    M[可信内网管理员] --> T
    T --> D[独立持久化数据]
```

## 3. 下载与准备

从本仓库的 **Releases** 下载 `TGEEK-Answer-Login-V1.3.7-Upgrade.tar.gz`（仓库维护者需先上传该附件），通过 SCP 或 SFTP 上传到 OpenWrt 的 `/tmp`。

> **注意：** V1.3.7 原始压缩包是覆盖升级包，其 Dockerfile 依赖已有的 `tgeek-answer-login:1.3` 镜像。全新安装请使用本文的 `install.sh`，不要直接执行 `upgrade.sh upgrade`。本文假定 Answer 本身已经安装。

```sh
docker version
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
cd /tmp
tar -xzf TGEEK-Answer-Login-V1.3.7-Upgrade.tar.gz
cd tgeek-answer-login-v1.3.7
```

## 4. 全新安装

在解压目录中执行以下命令创建安装脚本。该脚本不依赖 `od`、`stty`，不会删除原有 Answer 容器。

```sh
cat > install.sh <<'INSTALL'
#!/bin/sh
set -eu
umask 077
cd "$(dirname "$0")"
VERSION=1.3.7
BASE=/opt/tgeek-answer-login
NAME=tgeek-login-manager
NET=tgeek-answer-login
IMAGE=tgeek-answer-login:$VERSION
PORT=9082
LAN_IP="${LAN_IP:-$(uci -q get network.lan.ipaddr)}"
[ "$(id -u)" = 0 ] || { echo 'Run as root'; exit 1; }
[ -n "$LAN_IP" ] || { echo 'LAN IP required'; exit 1; }
if docker inspect "$NAME" >/dev/null 2>&1; then
    echo 'Container already exists; use maintenance/upgrade instructions.'
    exit 1
fi
if [ -e "$BASE/data/settings.json" ]; then
    echo 'Existing settings detected; back up and use upgrade/recovery instead.'
    exit 1
fi
mkdir -p "$BASE/data/images" "$BASE/data/backgrounds" "$BASE/data/logos"
chown -R 10001:10001 "$BASE/data"
chmod 700 "$BASE" "$BASE/data" "$BASE/data/images" "$BASE/data/backgrounds" "$BASE/data/logos"
if [ ! -s "$BASE/admin.env" ]; then
    PASS=$(cat /proc/sys/kernel/random/uuid /proc/sys/kernel/random/uuid | tr -d '\n-')
    [ "${#PASS}" -ge 32 ]
    printf 'ADMIN_USER=admin\nADMIN_PASSWORD=%s\n' "$PASS" > "$BASE/admin.env"
    unset PASS
fi
chmod 600 "$BASE/admin.env"
cat > Dockerfile.install <<'DOCKER'
FROM python:3.12-alpine
WORKDIR /app
COPY server.py admin.html login.css /app/
ENV PYTHONUNBUFFERED=1
USER 10001:10001
EXPOSE 8080
CMD ["python","/app/server.py"]
DOCKER
docker build -f Dockerfile.install -t "$IMAGE" .
docker run --rm --entrypoint python "$IMAGE" \
    -c 'compile(open("/app/server.py").read(),"server.py","exec")'
docker network inspect "$NET" >/dev/null 2>&1 || docker network create "$NET"
docker run -d --name "$NAME" --network "$NET" \
    --restart unless-stopped --env-file "$BASE/admin.env" \
    -v "$BASE/data:/data" -p "$LAN_IP:$PORT:8080" "$IMAGE"
OK=0
for i in 1 2 3 4 5 6 7 8 9 10; do
    if CSS=$(curl -fsS --max-time 3 "http://$LAN_IP:$PORT/_tgeek-login/style.css") &&
        printf '%s\n' "$CSS" | grep -q -- '--tg-version:1.3.7;'; then
        OK=1
        break
    fi
    sleep 2
done
if [ "$OK" != 1 ]; then
    echo 'Health check failed; inspect logs before retrying.'
    docker logs --tail 30 "$NAME"
    exit 1
fi
docker port "$NAME"
echo "PASS V$VERSION"
echo "Admin: http://$LAN_IP:$PORT"
echo "Credentials: cat $BASE/admin.env"
INSTALL
sh -n install.sh && sh install.sh
```

若 LAN IP 不能自动获取，使用 `LAN_IP=192.168.2.1 sh install.sh`。首次构建需要能够取得 `python:3.12-alpine` 镜像。安装验证失败时脚本保留现场供排查，不自动删除数据或容器。

## 5. 验证与登录管理后台

```sh
docker ps --filter name=tgeek-login-manager
docker port tgeek-login-manager
docker logs --tail 30 tgeek-login-manager
curl -fsS http://192.168.2.1:9082/_tgeek-login/style.css | head -n 1
```

预期端口为 `192.168.2.1:9082`，CSS 包含 `--tg-version:1.3.7;`。

- 管理地址：`http://192.168.2.1:9082`
- 用户名：`admin`
- 初始密码：安装时自动生成，在私密 SSH 终端查看：

```sh
cat /opt/tgeek-answer-login/admin.env
```

不要公开密码文件或截图。修改环境变量密码需要重新创建管理容器，单纯重启不会重新加载 env 文件。

## 6. 外部 Nginx 配置

在 Nginx 服务器 `192.168.2.4` 上备份现有配置，在 Answer 对应 HTTPS `server` 块内新增以下规则。保留原 SSL 证书、监听端口及 9079 业务代理配置。

```nginx
location = /_tgeek-login/style.css {
    proxy_pass http://192.168.2.1:9082;
    proxy_set_header Authorization "";
    proxy_cache off;
    limit_except GET { deny all; }
}

location ~ "^/_tgeek-login/images/[a-f0-9]{32}\.(jpg|png|webp)$" {
    proxy_pass http://192.168.2.1:9082;
    proxy_set_header Authorization "";
    limit_except GET { deny all; }
}

location /_tgeek-login/ {
    return 404;
}
```

原有 `location /` 继续代理 Answer 的 9079 端口，不要重复创建同名 location。验证并加载：

```sh
nginx -t && nginx -s reload
curl -fsS http://192.168.2.1:9082/_tgeek-login/style.css | head -n 1
curl -fsS --resolve nas.tgeektech.com:9081:192.168.2.4 \
  https://nas.tgeektech.com:9081/_tgeek-login/style.css | head -n 1
```

两次均应成功输出 V1.3.7 CSS。`--resolve` 可绕开公网 DNS / NAT 回流问题，同时保留 TLS 域名校验。

## 7. Apache Answer 后台接入

进入 **后台管理 → 外观 → 自定义**，先备份原 CSS 和头部 HTML，并保留已登录管理员窗口。

### 自定义 CSS

完整替换为：

```css
@import url('/_tgeek-login/style.css');

#root footer,
#root footer * {
    display: none !important;
}
```

上面的 footer 规则会隐藏其他页面的原生页脚；如果希望保留非登录页面页脚，将选择器限定到 `html.tgeek-login`。

### 头部 HTML

```sh
cat /tmp/tgeek-answer-login-v1.3.7/header.html
```

复制输出的全部内容，完整替换 Answer 的「头部」配置，保存并强制刷新。也可以直接使用压缩包内的 `custom.css` 和 `header.html`。不要叠加旧版本补丁。

正式登录页面：`https://nas.tgeektech.com:9081/users/login`。

## 8. 推荐外观参数

| 项目 | 推荐值 |
| --- | --- |
| 桌面布局 | 左 60% / 右 40% |
| 手机端 | 全屏背景、透明登录区域 |
| 背景尺寸 | 1920 × 1600 px（6:5） |
| 格式 | JPG / PNG / WebP |
| 填充方式 | Cover |
| 亮度 | 100% |
| 遮罩 | 0%–15%（依文字对比度调整） |
| 随机背景 | 开启 |
| 电脑 / 手机 Logo | 100px / 80px |
| 主 / 副标语字号 | 44px / 20px |
| 标语位置 / 对齐 | 居中 / 左对齐 |
| 标语颜色 | `#FFFFFF` |
| 手机标语 | 默认关闭 |
| 欢迎标题 | 欢迎来到你的知识库 |
| 主标语 | 让知识创造价值 |
| 副标语 | 连接经验 · 分享知识 · 高效协作 |
| 品牌签名 | 智生活 · 高效率 |
| 版权 | © 2026 TGEEK |
| 网站 | www.tgeektech.com |

日常通过 9082 管理后台保存设置后，重新打开或刷新正式登录页即可读取新配置。随机背景仅在重新请求 CSS 时选择，不是定时轮播。

## 9. 数据与备份

```text
/opt/tgeek-answer-login/
├── admin.env
└── data/
    ├── settings.json
    ├── backgrounds/
    ├── logos/
    └── images/          # 旧版本兼容目录
```

在不上传、删除图片或保存配置期间执行备份：

```sh
umask 077
tar -czf /tmp/TGEEK-Answer-Login-backup.tar.gz -C /opt tgeek-answer-login
```

备份含认证密码，务必安全存储。不要将其提交到 GitHub。

## 10. 已有版本升级

已安装兼容旧版（1.3、1.3.3–1.3.6）且保留本地 `tgeek-answer-login:1.3` 基础镜像的用户，可使用包内 `upgrade.sh`：

```sh
cd /tmp/tgeek-answer-login-v1.3.7
sh upgrade.sh upgrade
sh upgrade.sh verify
```

原升级脚本针对 `192.168.2.1:9082` 部署编写。不同 IP 或全新安装（没有旧版基础镜像）不能假定可直接使用。升级后同步新版头部与 CSS；相同版本再次执行 upgrade 只验证。

有升级前备份时可执行：

```sh
sh upgrade.sh rollback
```

同时恢复 Answer 原头部及 CSS。升级回滚恢复旧容器及设置，但共享图库中已经删除的文件不会自动恢复，因此建议先完整备份图片。

## 11. 日常维护与卸载

```sh
docker ps --filter name=tgeek-login-manager
docker logs --tail 50 tgeek-login-manager
docker restart tgeek-login-manager
```

卸载前恢复 Answer 原生外观设置，删除 Nginx 中新增的 TGEEK 路由并验证 `nginx -t` 后 reload。然后仅移除管理容器：

```sh
docker rm -f tgeek-login-manager
```

默认保留数据、镜像及网络，避免影响其他容器。若以后恢复，请先备份数据并使用原镜像与原挂载配置重新创建管理容器；不要将已有数据当作全新安装覆盖。

## 12. 安装验收

- [ ] 管理容器正常运行，9082 可访问且匿名访问管理页要求认证。
- [ ] 内网、HTTPS CSS 正常输出 `--tg-version:1.3.7;`。
- [ ] 背景、Logo 独立上传，图片经 HTTPS 正常访问。
- [ ] Logo 不参与随机背景，删除 Logo 恢复默认文字。
- [ ] 欢迎标题、主副标语保存后实际前端显示。
- [ ] 电脑左右布局及手机全屏背景正常。
- [ ] 登录认证、注册及找回密码等原有功能正常。
- [ ] 离开登录页面后，定制登录样式不影响其他页面。
- [ ] 9082 没有 WAN 端口映射，公网只转发允许的 CSS 和图片路径。

## 13. 安全与测试说明

管理后台使用 HTTP Basic 认证，仅限可信内网使用。绑定 LAN IP 不等于完成防火墙隔离，应结合实际网络限制 9082 来源；不要直接开放到公网。Docker 发布端口的访问控制需实测，避免仅依赖未经验证的防火墙规则。

V1.3.7 原包说明记录了 Python、JavaScript、Shell 语法检查与模拟 Chromium DOM 测试。欢迎标题依赖 Answer 登录容器中的原生 h3 结构，头部脚本仍负责登录路由识别与容器标记。真实 Answer 版本差异可能需要适配。

本文全新安装脚本根据 V1.3.7 程序文件和原版基础 Dockerfile 整理，尚未在真实 OpenWrt Docker 环境执行全新安装验证。不要将服务端 CSS 检测通过等同于实际浏览器验收通过。

---

**TGEEK · 智生活 · 高效率**  
官方网站：https://www.tgeektech.com
