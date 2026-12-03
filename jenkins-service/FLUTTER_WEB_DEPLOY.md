# Flutter Web 部署到 CCSL 主应用服务器（Jenkins 工作流）

把 Bitbucket 上的 Flutter 工程构建成 Web，经 Jenkins 部署到 CCSL 主应用服务器 `8.212.48.176`，由 Nginx 提供，`/api/` 反代到后端。
首次用于 CCSL 工作台 APP（2026-12-03），以后新增同类站点照此执行。

## 当前实例：CCSL 工作台 APP

| 项 | UAT | 生产 |
|---|---|---|
| 域名 | `uat-workbench-app.ceccsl.com` | `ccsl-workbench-app.ceccsl.com` |
| Jenkins 任务 | `ccsl/uat/ccsl-workbench-app-uat` | `ccsl/prod/ccsl-workbench-app-prod` |
| 分支 | `*/qa` | `*/master` |
| 服务器目录 | `/home/engineer/uat/workbench/dist` | `/home/engineer/prod/workbench/dist` |
| 接口 | `/api/` → `127.0.0.1:8081` | `/api/` → `127.0.0.1:8080` |
| Nginx 配置 | `/etc/nginx/conf.d/uat-workbench-app.ceccsl.com.conf` | `/etc/nginx/conf.d/ccsl-workbench-app.ceccsl.com.conf` |

仓库 `FLUT/ccsl_workbench_app`（`https://jenkins@code.cambodianexpress.com/scm/flut/ccsl_workbench_app.git`，凭据 `jenkins (Bitbucket)`）。

状态（2026-12-04）：
- 两个 Jenkins 任务已建好并读回核对，尚未构建。
- 仓库原只有 `master`，12-04 从 `master`（`beb3cd0`）拉出 `qa`。
- Nginx 两个站点 12-04 03:45 已启用：新域名返回 404（部署目录尚未创建，正常），80→301，`/api/` 转 8081 正常，现有站点不受影响。
- UAT 12-04 #2 部署成功（#1 因 Flutter 版本不符失败，见下「Flutter 版本」）；登录页可用。下一步：业务登录验收后部署生产。

## 流程

### 1. 前置确认（只读）

- DNS：问权威 DNS（`dig @f1g1ns2.dnspod.net <域名>`）是否为 `8.212.48.176`。`*.ceccsl.com` 有泛解析指向阿里云 CDN，新子域名必须单独加 A 记录；本机解析可能有缓存。
- 证书：`*.ceccsl.com` 通配证书在 `/etc/nginx/ssl/ceccsl.com/{ecc,rsa}/`，`ceccsl.com` 子域名不用另申请。其他主域名要先解决证书。
- 仓库：`git ls-remote` 确认存在和分支；Jenkins 里填 Repository URL 后离开输入框，没有报错即凭据可访问。
- 包名：Flutter 工程的 Android 包名 / iOS Bundle ID 要与 Firebase 注册的一致（工作台：`com.cambodian.ccsl_workbench` / `com.cambodian.ccslWorkbench`）。

### 2. 建 Jenkins 任务（Chrome，需用户授权）

1. 在目标文件夹（`ccsl/uat`、`ccsl/prod`）点 New Item，名称填 `<应用>-uat|prod`，Copy from 选 `ccsl-webapp-uat|prod`（自由风格，带 `DEPLOY` 布尔参数，默认不部署，无推送自动触发）。
2. 修改：Description 写域名、分支、目录；Repository URL 换成新仓库；分支 UAT `*/qa`、生产 `*/master`；**取消勾选** Provide Node & npm bin/ folder to PATH。
3. Execute shell 换成下面的脚本（UAT 把 `prod` 换成 `uat`、`ENV=PROD` 换成 `ENV=UAT`），保存后重新打开配置页核对。

```bash
#!/bin/bash
set -euo pipefail
cd "$WORKSPACE"
export PATH="/var/jenkins_home/opt/flutter-3.47.9/bin:$PATH"   # 项目专用 Flutter，版本跟随仓库 .fvmrc
flutter --version
flutter pub get
flutter build web --release -t lib/main_prod.dart              # 环境由入口文件决定（UAT 用 lib/main_uat.dart）
if [[ "$DEPLOY" == "true" ]]; then
  rm -f workbench.zip
  (cd build/web && zip -qr ../../workbench.zip .)
  ssh engineer@8.212.48.176 'mkdir -p ~/prod/workbench'
  scp workbench.zip engineer@8.212.48.176:~/prod/workbench/dist.zip
  ssh engineer@8.212.48.176 'set -e; cd ~/prod/workbench; rm -rf dist.new; mkdir dist.new; unzip -q dist.zip -d dist.new; test -f dist.new/index.html; rm -rf dist.prev; if [ -d dist ]; then mv dist dist.prev; fi; mv dist.new dist'
fi
```

- **Flutter 版本**：每个项目用自己的 Flutter，版本按仓库 `.fvmrc`（或 `pubspec.lock` 的 `sdks.flutter`）。装在 Jenkins 容器 `/var/jenkins_home/opt/flutter-<版本>`（容器以 root 运行），任务脚本里 `export PATH` 指向它，不改全局 PATH、不升级共用的 Flutter（Jenkins 默认 Flutter 为 3.13.9，另有 `opt/flutter` 3.3.10，被其他任务使用）。安装：下载官方 `flutter_linux_<版本>-stable.tar.xz`（约 1.5GB，wms-db 下载约 80 秒），按 `releases_linux.json` 的 sha256 校验后解压到新目录。工作台 3.47.9 于 2026-12-04 安装，首次构建约 4 分钟。
- **入口文件**：工作台用 `lib/main_uat.dart` / `lib/main_prod.dart` 区分环境，`lib/main.dart` 默认 UAT；`--dart-define=ENV` 不生效。新项目先看仓库的 Makefile/README 确认入口。
- 目录由 Jenkins 以 engineer 身份创建，不需要 sudo，也不需要预先放 `deploy.sh`。
- 上一版保留为 `dist.prev`。回滚：`ssh engineer@… 'cd ~/prod/workbench && mv dist dist.bad && mv dist.prev dist'`。
- 任务是全新的：只检出 `ccsl_workbench_app`，与其他 APP 仓库无关；Copy from 只复制 Jenkins 配置骨架（参数、SSH 部署方式），复制后仓库、分支、脚本都已替换。
- Jenkins 机器上装有 Flutter（快递员 APP 打包任务 `APP/prod/CCSL-Courier`（原名 `CE-CCSL`，仓库 `ccsl_courier_app`；工作台上线后弃用移除，届时这里改为以工作台自身构建为准）也在用，仅说明工具已存在），版本以首次构建日志的 `flutter --version` 为准；工程的 Dart SDK 约束要与之匹配。

### 3. Nginx 站点（需 sudo，影响全站，23:00 后）

- 以 `m-uat.ceccsl.com.conf` 为模板：`root` 指向部署目录，`try_files $uri $uri/ /index.html`，`/api/` 反代，通配证书，80 跳 443。
- **缓存与 Vue 前端不同**：Flutter Web 的 `main.dart.js`、`flutter_bootstrap.js`、`assets/`、`canvaskit/` 文件名不带哈希，不能长缓存；全站 `Cache-Control: no-cache`（ETag 校验，未变返回 304），`index.html` 和 `flutter_service_worker.js` 用 `no-store`。
- `gzip_types` 在 server 内重写时要带上全局列表，并加 `application/wasm`。
- 先放到 `~sens/nginx-staging/<应用>/`，用独立测试主配置做 `nginx -t -c`（非 root 只会报日志目录无权限）。
- **重载用 `nginx -s reload`，不是 `systemctl reload`**：主应用服务器的 nginx 主进程自 2026-08-20 起手动启动，不归 systemd 管，`systemctl reload` 会报 not active。sens 对 `nginx -t`、`nginx -s reload` 有免密 sudo（`/etc/sudoers.d/sens-nginx-maintenance`），复制 conf 文件仍需 sudo 密码。`apply.sh` 已于 12-04 改为自动判断。
- 启用：`sudo bash ~/nginx-staging/workbench/apply.sh`。脚本不覆盖已有文件，先 `nginx -t`，失败自动撤回，成功才 `reload`，并检查新旧站点状态码。撤销：`sudo bash … apply.sh rollback`。

### 4. 首次部署与验收

1. 开发推代码到 `qa` 后，在 Jenkins 用 Build with Parameters 勾选 `DEPLOY` 构建 UAT。
2. 只读核对：`jenkins_builds.py list/log --job ccsl/uat/<任务>` 看结果、检出提交和 `flutter --version`；服务器 `ls ~engineer/uat/<应用>/dist`。
3. 浏览器打开域名：页面加载、`/api/` 请求走 8081、刷新深层路由不 404；再按同样方式部署生产。
4. 留意首次加载体积（`canvaskit` 数 MB）；服务器公网出口 10 Mbps，集中访问时见 `m.ceccsl.com` 出口事件。

## 边界

- 改 Jenkins 配置、触发构建需用户授权；改 Nginx 需用户输入 sudo 密码，影响运行中业务的操作在 23:00 后。
- 不读取或复制 Jenkins 凭据、`credentials.xml`；签名文件、APNs `.p8`、服务账号 JSON 不进仓库。
