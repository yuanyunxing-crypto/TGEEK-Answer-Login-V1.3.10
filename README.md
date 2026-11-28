# TGEEK Answer Login V1.3.7 — 完整覆盖升级

## 适用环境
基于 V1.3.6 源码。支持已部署 V1.3、1.3.3、1.3.4、1.3.5、1.3.6；1.3.7 再次执行 upgrade 时只验证，不重复覆盖备份。需要本地基础镜像 tgeek-answer-login:1.3，现有容器名 tgeek-login-manager，绑定 192.168.2.1:9082，网络 tgeek-answer-login，原有 /opt/tgeek-answer-login/admin.env 和 data/settings.json。外部 Nginx 192.168.2.4 保持现状；不创建本地 Nginx，不触碰 Answer/Emby 或 9079。

## 升级步骤
1. 先备份 Answer 后台 外观→自定义 的头部、CSS；保留已登录管理员窗口。升级期间不要同时上传或删除图片。
2. 将 TGEEK-Answer-Login-V1.3.7-Upgrade.tar.gz 上传到 /tmp 后执行：
```
cd /tmp
tar -xzf TGEEK-Answer-Login-V1.3.7-Upgrade.tar.gz
cd tgeek-answer-login-v1.3.7
sh upgrade.sh upgrade
sh upgrade.sh verify
```
3. Answer 自定义 CSS 完整替换为 custom.css，头部完整替换为 header.html（不是追加）。无需修改 Nginx。
4. 保存后使用无痕窗口打开正式登录页。管理后台 http://192.168.2.1:9082 保存新标题和标语后刷新正式登录页。检查电脑和手机，以及离开登录页后的原生页面。

## 改进
- 直接用 CSS 变量及 Answer 登录容器内原生 h3 标题的伪元素显示自定义标题，不再匹配原文字或修改 React 文本节点。
- 桌面主副标语分别通过 #root 的两个伪元素显示，不需要创建 #tg-login-hero。新增位置、对齐、颜色、字号及手机标语开关。手机标语默认关闭，开启时在登录区域上方显示两行文字。手机保留全屏背景。
- Logo 桌面及手机尺寸可独立调整，图片和默认文字互斥、独立图库、随机背景及底部签名保持原逻辑。
- 新增配置项带默认值，旧配置保留；已有密码继续使用。同版本 upgrade 只执行 verify，避免 Unsupported source image。
- 头部脚本仍负责限定 /users/login 路由及标记密码框所属 .container；当前实际 Answer 版本未确认。若标题不显示，请在浏览器检查 .tg-login-content 内是否存在直接 h3；若原生结构不同需要适配。

## 验证
```
sh upgrade.sh verify
curl -fsS --resolve nas.tgeektech.com:9081:192.168.2.4 https://nas.tgeektech.com:9081/_tgeek-login/style.css | head -n 1
```
预期出现 --tg-version:1.3.7;、--tg-welcome:、--tg-hero-anchor:。此检查验证服务端输出，不代表真实浏览器渲染已验证。

## 回滚
```
sh upgrade.sh rollback
```
恢复升级前容器及 settings.json，并恢复 Answer 原头部/CSS。备份目录 /opt/tgeek-answer-login/backup-v1.3.7，旧容器 tgeek-login-manager-v137-backup。图片目录共享：升级后新文件保留，但若删除旧文件，回滚不会自动恢复被删图片；建议验收之前不要删除旧图。不要对公网映射 9082；管理认证为原有 HTTP Basic。

## 测试边界
已执行 Python、JavaScript、Shell 语法检查；使用临时数据目录与模拟 Chromium DOM 验证配置生成、嵌套原生 h3 的 CSS 标题、主副标语、移动端显示及移除登录类后的隔离。浏览器网络导航受环境限制，因此使用 set_content 测试，未实测 Answer 动态路由或真实 Docker/OpenWrt 部署。
