# TGEEK Answer Login V1.3.10

手机端智能自适应主题版（Adaptive Mobile Theme）。以 V1.3.9 为基础，电脑端布局保持不变。适用于已安装 Apache Answer 的 OpenWrt Docker + 外部 Nginx 环境。

## 功能

- 手机端先识别未叠加遮罩的原始壁纸，结合中央区域近似采样，统一 Logo、标题、表单、签名及手机标语配色。亮图采用轻微浅色遮罩，暗图保留原遮罩。
- 亮背景使用原品牌 Logo 与深灰文字；暗背景使用反白 Logo 与浅色文字。
- 自动、固定深色、固定浅色、原始 V1.3.7 风格四种模式；可设置两种文字颜色、自动反白、阴影、中央区域辅助识别。
- 默认自动；图片读取失败回退浅色主题（默认白色）。反白保留透明 PNG/WebP 的 alpha；不透明 JPG/PNG 会产生实色矩形，建议使用透明 Logo。
- 保留现有欢迎标题、主副标语、背景图库、随机背景、Logo、布局、密码；不修改 Answer 认证或 Nginx。

## 从 V1.3.8 / V1.3.9 覆盖升级

上传发行包到 `/tmp`，在 OpenWrt 执行：

```sh
cd /tmp
tar -xzf TGEEK-Answer-Login-V1.3.10.tar.gz
cd tgeek-answer-login-v1.3.10
sh upgrade.sh upgrade
sh upgrade.sh verify
```

支持 V1.3.8 和 V1.3.9 直接升级；重复执行 V1.3.10 升级会验证当前版本，不重建。升级复用现有管理镜像，不下载 Python 基础镜像，但需要通过 pip 安装 Pillow 12.3.0 二进制包（需要 PyPI 网络连接与匹配架构的 wheel）。构建或依赖检查失败时旧容器继续运行。原容器和 settings.json 保留在 `tgeek-login-manager-v1310-backup` 与 `/opt/tgeek-answer-login/backup-v1.3.10/`。

## 全新安装

需已部署 Answer、Docker、curl。首次构建需要取得 `python:3.12-alpine`，如已有镜像可复用。另需下载 Pillow 二进制包。全新安装不会覆盖旧容器或已有 settings.json。

```sh
cd /tmp
tar -xzf TGEEK-Answer-Login-V1.3.10.tar.gz
cd tgeek-answer-login-v1.3.10
LAN_IP=192.168.2.1 sh install.sh
sh upgrade.sh verify
```

管理后台：`http://192.168.2.1:9082`，用户名 admin；首次生成随机密码，请在私密终端查看 `cat /opt/tgeek-answer-login/admin.env`。不要公开此文件。数据目录 `/opt/tgeek-answer-login/data`。管理端口仅向可信局域网开放。

## Answer 后台（升级和全新安装都需要）

先备份原有头部与 CSS。Answer 后台 → 外观 → 自定义，将 `custom.css` 内容完整复制至自定义 CSS，将 `header.html` 内容完整复制至头部，保存。不能保留旧版本头部脚本。升级前端脚本是必要步骤，Docker 升级不会自动写入 Answer 数据库。

```sh
cat /tmp/tgeek-answer-login-v1.3.10/header.html
```

## 外部 Nginx

已有 V1.3.7 转发无需调整。全新部署在 Answer 的 HTTPS server 内加入以下 location（按实际 IP 修改）：

```nginx
location = /_tgeek-login/style.css {
    proxy_pass http://192.168.2.1:9082;
    proxy_set_header Authorization "";
    proxy_cache off;
    limit_except GET { deny all; }
}
location ~ "^/_tgeek-login/images/[a-f0-9]{32}\\.(jpg|png|webp)$" {
    proxy_pass http://192.168.2.1:9082;
    proxy_set_header Authorization "";
    limit_except GET { deny all; }
}
location /_tgeek-login/ { return 404; }
```

保留原有 Answer 业务转发，执行 `nginx -t && nginx -s reload`。不要把管理端口映射公网。

## 验收

1. 管理后台 → 手机端智能主题 → 智能自动，保存；默认无需上传第二套 Logo。
2. 无痕窗口访问正式登录页，检查白天、夜景壁纸及随机切换；横竖屏各检查一次。
3. 电脑端确认 Logo、标题、标语、布局与 V1.3.7 一致。
4. 如手机 Logo 是不透明图片，请换成透明 PNG；白色反白不改变透明区域。
5. `sh upgrade.sh verify` 只验证服务端 CSS，不代表实际浏览器渲染通过。

## 回滚

```sh
cd /tmp/tgeek-answer-login-v1.3.10
sh upgrade.sh rollback
```

同时恢复升级前的 Answer 头部和 CSS。回滚恢复升级前 settings.json，升级后上传的文件仍保留在磁盘，但不一定在旧图库列表中。先备份新设置。全新安装无旧容器可回滚。

## 维护

```sh
docker ps --filter name=tgeek-login-manager
docker logs --tail 50 tgeek-login-manager
umask 077; tar -czf /tmp/TGEEK-Answer-Login-backup.tar.gz -C /opt tgeek-answer-login
```

备份包含密码。卸载前恢复 Answer 原生外观、移除 TGEEK Nginx 转发，再 `docker rm -f tgeek-login-manager`；数据目录保留。

## 限制

亮度识别为近似计算：复杂高反差壁纸可能仍需固定模式或调整阴影。桌面与移动端分界沿用 1000px；管理后台预览仍为桌面预览。实际部署须在真实 Answer 与手机浏览器验收。品牌：TGEEK · 智生活 · 高效率。

## 诊断

新版在服务端对当前选中的原始壁纸进行亮度分析，并在同一个 CSS 响应中下发手机主题，避免随机图片与主题不一致。手机端不再依赖浏览器 Canvas 或 JS 进行亮度判断；原有登录页识别脚本仍需保留。

```sh
curl -fsS http://192.168.2.1:9082/_tgeek-login/style.css | grep -oE -- '--tg-mobile-(resolved|source|luma):[^;]+'
```

亮图应显示 `resolved:day`，暗图应显示 `resolved:night`；`source:image` 为图片分析成功，`fixed` 为固定模式，`fallback` 为识别失败。`luma` 为原图亮度估值。自动阈值：平均亮度至少 105，或平均亮度至少 90 且亮像素比例至少 32%。可选中央区域按约 65:100 宽高比近似采样。原图像素数超过 3200 万或解码失败回退白色。缓存最多 96 条亮度结果，以文件路径、修改时间、大小及辅助识别开关为键。

测试：Python、Shell、JavaScript 语法；PNG/JPEG/WebP 分类、固定模式、随机背景与 CSS 配色一致性；本地 Chromium 模拟登录页的 Logo、标题、表单标签、签名与桌面样式计算测试通过。实际 Answer 页面及 OpenWrt Docker 构建、升级和回滚仍待实机验证。
