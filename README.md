交给接手的 AI：squaremap 地图同步系统 部署与验收任务
你接手的是一个已定架构、待实施部署的任务。请完整执行下面的部署步骤，然后按第 9 节的格式输出报告。报告会交回原 AI 审查，审查通过后由原 AI 输出最终完成版，所以你输出的报告必须如实、完整、可核对，不能省略或美化。

1. 任务背景
环境：腾讯云。游戏服 = Windows（内网，无公网 IP，但能出网）；宝塔 = Linux（有公网 IP）。

目标：squaremap 的网页端和 Minecraft 游戏服分两台机器运行。游戏服渲染，宝塔对外提供静态网页。

已定架构：游戏服主动推送（不是宝塔拉取）。游戏服定时 SSH/SFTP 主动连宝塔公网 IP → 停站 → 上传差异瓦片 → 宝塔端校验 → 通过才启站 → 断开。

不用 frp（游戏服能出网即可主动连宝塔）；不用宝塔官方付费"文件同步工具"插件（≈0.66 元/月也不付，用 Python + paramiko 免费实现）。

不用常驻 Python 服务：用户要求每次都是新连接、重新扫描两端磁盘，确保传的是最新内容。

不做 Python 项目化：定时任务 + 单脚本 + 外置配置 + venv + 告警 + 看门狗是轻量工程化上限。

不用 service nginx stop（会误伤同服务器其他网站），必须用 bt site_stop <SITE_ID> 按站点控制。

校验失败时站点保持停止（不带病上线，需人工介入）。

不能误启人工停掉的站点（要记录原始状态 was_running）。

2. 游戏服端 squaremap 配置（已定，无需再改）
plugins/squaremap/config.yml 关键项：

yaml
settings:
    web-address: https://map.mcvcr.cn          # 最终访问地址（宝塔域名）
    internal-webserver:
        enabled: false                          # ★ 关闭内置 Web 服务器
    update-checker: false
    image-quality.compress-images.enabled: false

world-settings.default.map:
    render:
        full.workers: default
        full.max-active-regions: default        # 从 30 改回 default（新版管线自动调度更快）
        radius.*: default
        background.max-active-regions: default  # 从 5 改回 default
        background.enabled: true
        background.interval-seconds: 15
        background.max-chunks-per-interval: 2048
    image-saving:
        workers: 4                              # 从 2 提到 4
        max-pending-images: 200
    display-name: '主世界'                       # 别写 '{world}世界' 会显示成 "world世界"
    visibility-limits:
    -   type: world-border
        enabled: false                          # ★ 不能加引号，'false' 是字符串会当"真"
    player-tracker:
        enabled: false                          # ★ 静态模式关闭玩家追踪
渲染命令（游戏服控制台执行，控制台必须带世界 ID）：

首次全图：squaremap fullrender minecraft:overworld

半径渲染：squaremap radiusrender minecraft:overworld 500

暂停/恢复：squaremap pauserender <world>

取消：squaremap cancelrender <world>

清空瓦片：squaremap resetmap <world> 然后 squaremap confirm

已知坑：静态模式即使 player-tracker.enabled: false，web/tiles/players.json 可能残留旧玩家条目导致前端报 Invalid LatLng，遇到就手动清空该文件再同步。

3. 同步流程（必须严格按此实现）
text
游戏服 Windows 定时任务（每 2 分钟）触发 push_squaremap.py
  ① SSH 连接宝塔公网 IP，公钥认证
  ② exec 查站点原始状态（bt site_status），记录 was_running
  ③ 若 was_running 且非 DRY_RUN → 停站（sudo map_stop.sh）→ sleep 1s
  ④ SFTP 扫描宝塔端现有文件清单（size + mtime）
  ⑤ 扫描本地 C:\mc\plugins\squaremap\web 清单
  ⑥ 算差异：本地有远程无、size 或 mtime 不同 → 待上传；远程有本地无 → 待删除（DELETE_REMOTE=True 时）
  ⑦ 上传：先传 .uploading 临时文件，再 posix_rename 原子替换（防 Nginx 读到半个文件）
  ⑧ 删除宝塔端多余文件
  ⑨ exec 宝塔端 validate_map.py 校验，读 exit code
  ⑩ 校验通过且 was_running → 启站；否则保持停止 + 告警
  ⑪ 关闭 SFTP 和 SSH 连接
4. 需要创建的资产
4.1 游戏服端（Windows）
依赖：pip install paramiko

SSH 密钥：游戏服执行 ssh-keygen -t ed25519 -f C:\mc\keys\bt_key，把 bt_key.pub 内容放到宝塔 mapsync 用户 ~/.ssh/authorized_keys。

脚本 C:\mc\scripts\push_squaremap.py（完整代码）：

python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
squaremap 地图同步（游戏服 → 宝塔，SFTP 主动推送）
流程：握手 → 停站 → 同步 → 校验 → 通过才启站 → 断开
每次都是新连接 + 重新扫描两端，保证传的是磁盘最新内容。
"""

import os
import sys
import time
import stat
import logging
from pathlib import Path

import paramiko

# ═══════════════════════════════════════════════════════════════
# 配置区域 —— 只需修改这一块
# ═══════════════════════════════════════════════════════════════

# ── 1. 连接配置（宝塔 SSH/SFTP） ──────────────────────────────
BT_HOST = "1.2.3.4"          # 宝塔公网 IP 或域名（腾讯云控制台 → 宝塔实例 → 公网 IP）
BT_PORT = 22                 # SSH 端口（宝塔面板 → 安全 → SSH 端口）
BT_USER = "mapsync"          # 宝塔上接收文件的专用账号
BT_KEY = r"C:\mc\keys\bt_key" # 游戏服上的 SSH 私钥文件路径
BT_PASSWORD = None           # 密码认证时填这里；用密钥认证时保持 None
BT_TIMEOUT = 30              # 连接/认证超时（秒）

# ── 2. 路径配置 ───────────────────────────────────────────────
LOCAL_DIR = r"C:\mc\plugins\squaremap\web"   # 游戏服 squaremap 输出目录
REMOTE_DIR = "/www/wwwroot/squaremap_map"     # 宝塔站点根目录（专用目录）

# ── 3. 宝塔站点控制（启停 + 校验） ────────────────────────────
SITE_ID = 12                 # 地图站点 ID（宝塔 SSH 执行 bt site_list 查第一列）
STATUS_SCRIPT = "/usr/local/bin/map_status.sh"
STOP_SCRIPT   = "/usr/local/bin/map_stop.sh"
START_SCRIPT  = "/usr/local/bin/map_start.sh"
VALIDATE_SCRIPT = "/www/server/panel/script/validate_map.py"

# ── 4. 同步行为 ───────────────────────────────────────────────
DELETE_REMOTE = True         # 是否删除宝塔端本地已不存在的文件（清理过期瓦片）
DRY_RUN = False              # True = 只打印差异清单，不停站、不传文件
CONNECT_RETRY = 2            # 连接失败时重试次数

# ── 5. 校验阈值 ───────────────────────────────────────────────
MIN_INDEX_SIZE = 1024        # index.html 最小字节数
MIN_TILE_COUNT = 10          # tiles/ 目录下最少文件数

# ═══════════════════════════════════════════════════════════════
# 配置区域结束 —— 以下为逻辑代码，一般无需修改
# ═══════════════════════════════════════════════════════════════

LOG_FILE = Path(r"C:\mc\logs\squaremap_push.log")
LOG_FILE.parent.mkdir(parents=True, exist_ok=True)

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[
        logging.FileHandler(LOG_FILE, encoding="utf-8"),
        logging.StreamHandler(sys.stdout),
    ],
)
log = logging.getLogger("push")


def connect_bt():
    """建立 SSH 连接，带重试。返回 paramiko.SSHClient。"""
    last_err = None
    for attempt in range(CONNECT_RETRY + 1):
        try:
            client = paramiko.SSHClient()
            client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
            kwargs = dict(
                hostname=BT_HOST, port=BT_PORT, username=BT_USER,
                timeout=BT_TIMEOUT, banner_timeout=BT_TIMEOUT,
                auth_timeout=BT_TIMEOUT,
            )
            if BT_KEY:
                kwargs["key_filename"] = BT_KEY
            else:
                kwargs["password"] = BT_PASSWORD
            client.connect(**kwargs)
            log.info("SSH 连接成功 %s@%s:%s", BT_USER, BT_HOST, BT_PORT)
            return client
        except Exception as e:
            last_err = e
            log.warning("连接失败 (第 %d 次): %s", attempt + 1, e)
            if attempt < CONNECT_RETRY:
                time.sleep(3)
    raise RuntimeError(f"SSH 连接失败，已重试 {CONNECT_RETRY + 1} 次: {last_err}")


def run_remote(client, cmd, timeout=120):
    """执行宝塔端命令，返回 (exit_code, stdout, stderr)。"""
    stdin, stdout, stderr = client.exec_command(cmd, timeout=timeout)
    out = stdout.read().decode(errors="replace")
    err = stderr.read().decode(errors="replace")
    code = stdout.channel.recv_exit_status()
    return code, out.strip(), err.strip()


def scan_local(root):
    """扫描本地目录，返回 {相对路径(posix): (size, mtime)}。"""
    result = {}
    for dirpath, _, files in os.walk(root):
        for name in files:
            full = os.path.join(dirpath, name)
            rel = os.path.relpath(full, root).replace(os.sep, "/")
            try:
                st = os.stat(full)
                result[rel] = (st.st_size, int(st.st_mtime))
            except OSError:
                pass
    return result


def scan_remote(sftp, root):
    """递归扫描远程目录，返回 {相对路径(posix): (size, mtime)}。"""
    result = {}
    def walk(path, base):
        try:
            entries = sftp.listdir_attr(path)
        except IOError:
            return
        for e in entries:
            full = f"{path}/{e.filename}"
            rel = f"{base}/{e.filename}" if base else e.filename
            if stat.S_ISDIR(e.st_mode):
                walk(full, rel)
            else:
                result[rel] = (e.st_size, int(e.st_mtime))
    walk(root, "")
    return result


def ensure_remote_dir(sftp, remote_path):
    """逐级创建远程父目录。"""
    cur = REMOTE_DIR
    parent_rel = os.path.dirname(remote_path)[len(REMOTE_DIR):].strip("/")
    for part in parent_rel.split("/"):
        if part:
            cur = f"{cur}/{part}"
            try:
                sftp.stat(cur)
            except IOError:
                sftp.mkdir(cur)


def main():
    dry = DRY_RUN or ("--dry-run" in sys.argv)

    if not os.path.isdir(LOCAL_DIR):
        log.error("本地目录不存在: %s", LOCAL_DIR)
        sys.exit(1)

    client = connect_bt()

    # ① 查站点原始状态，记录以便决定是否重新启动
    code, out, _ = run_remote(client, f"sudo {STATUS_SCRIPT}")
    was_running = "start" in out.lower()
    log.info("站点原始状态: %s", "运行中" if was_running else "已停止")

    # ② dry-run 模式：只列差异，不碰任何东西
    if dry:
        log.info("==== DRY-RUN：只列差异，不停站、不传文件 ====")
        sftp = client.open_sftp()
        remote = scan_remote(sftp, REMOTE_DIR)
        local = scan_local(LOCAL_DIR)
        to_up = [r for r, (s, m) in local.items()
                 if remote.get(r) is None or remote[r][0] != s or remote[r][1] != m]
        to_del = [r for r in remote if r not in local] if DELETE_REMOTE else []
        log.info("本地 %d，远端 %d，待上传 %d，待删除 %d",
                 len(local), len(remote), len(to_up), len(to_del))
        for r in to_up[:30]:
            log.info("[DRY] 上传 %s", r)
        if len(to_up) > 30:
            log.info("[DRY] ... 还有 %d 个", len(to_up) - 30)
        for r in to_del[:30]:
            log.info("[DRY] 删除 %s", r)
        if len(to_del) > 30:
            log.info("[DRY] ... 还有 %d 个", len(to_del) - 30)
        sftp.close()
        client.close()
        return

    # ③ 先停站（仅当原本在运行）
    stopped_by_us = False
    if was_running:
        code, out, err = run_remote(client, f"sudo {STOP_SCRIPT}")
        log.info("停站 exit=%d out=%s err=%s", code, out, err)
        stopped_by_us = True
        time.sleep(1)

    ok = False
    try:
        sftp = client.open_sftp()
        try:
            t0 = time.time()
            remote = scan_remote(sftp, REMOTE_DIR)
            local = scan_local(LOCAL_DIR)
            log.info("本地 %d，远端 %d", len(local), len(remote))

            to_upload = [r for r, (s, m) in local.items()
                         if remote.get(r) is None or remote[r][0] != s or remote[r][1] != m]
            to_delete = [r for r in remote if r not in local] if DELETE_REMOTE else []
            log.info("待上传 %d，待删除 %d", len(to_upload), len(to_delete))

            # ④ 上传（临时文件 + 原子替换）
            up_ok = up_fail = 0
            for rel in to_upload:
                local_path = os.path.join(LOCAL_DIR, rel.replace("/", os.sep))
                remote_path = f"{REMOTE_DIR}/{rel}"
                ensure_remote_dir(sftp, remote_path)
                tmp = remote_path + ".uploading"
                try:
                    sftp.put(local_path, tmp, confirm=True)
                    try:
                        sftp.posix_rename(tmp, remote_path)
                    except IOError:
                        try:
                            sftp.remove(remote_path)
                        except IOError:
                            pass
                        sftp.rename(tmp, remote_path)
                    up_ok += 1
                except Exception as e:
                    up_fail += 1
                    log.warning("上传失败 %s: %s", rel, e)
                    try:
                        sftp.remove(tmp)
                    except IOError:
                        pass

            # ⑤ 删除远程多余文件
            del_ok = del_fail = 0
            for rel in to_delete:
                try:
                    sftp.remove(f"{REMOTE_DIR}/{rel}")
                    del_ok += 1
                except Exception as e:
                    del_fail += 1
                    log.warning("删除失败 %s: %s", rel, e)

            log.info("上传 %d 失败 %d，删除 %d 失败 %d，耗时 %.1fs",
                     up_ok, up_fail, del_ok, del_fail, time.time() - t0)

            # ⑥ 校验（宝塔端执行，读 exit code）
            if up_fail or del_fail:
                log.error("存在传输失败，跳过校验直接判定失败")
                ok = False
            else:
                code, out, err = run_remote(
                    client, f"python3 {VALIDATE_SCRIPT}")
                log.info("校验 exit=%d out=%s err=%s", code, out, err)
                ok = (code == 0)
        finally:
            sftp.close()
    except Exception as e:
        log.exception("同步异常: %s", e)
        ok = False

    # ⑦ 决定是否启站
    if ok:
        if was_running:
            code, out, err = run_remote(client, f"sudo {START_SCRIPT}")
            log.info("校验通过，启站 exit=%d", code)
        else:
            log.info("校验通过，但站点原本停止，保持停止")
        client.close()
        sys.exit(0)
    else:
        log.error("校验失败，站点保持停止状态，需人工介入")
        client.close()
        sys.exit(2)


if __name__ == "__main__":
    main()
Windows 任务计划程序：

程序：python.exe 完整路径（where python 查）

参数：C:\mc\scripts\push_squaremap.py

起始于：C:\mc\scripts

触发器：每 2 分钟重复，持续时间"无限"

勾选"不管用户是否登录都要运行"

4.2 宝塔端（Linux）
第 1 步：建接收用户

bash
useradd -m -s /bin/bash mapsync
mkdir -p /home/mapsync/.ssh && chmod 700 /home/mapsync/.ssh
touch /home/mapsync/.ssh/authorized_keys && chmod 600 /home/mapsync/.ssh/authorized_keys
# 粘贴游戏服 bt_key.pub 内容到 authorized_keys

usermod -aG www mapsync
chown -R mapsync:www /www/wwwroot/squaremap_map
chmod 755 /www/wwwroot/squaremap_map
第 2 步：包装 bt 命令 + sudoers

bash
cat > /usr/local/bin/map_status.sh << 'EOF'
#!/bin/bash
/usr/local/bin/bt site_status 12    # 12 换成实际 SITE_ID
EOF
cat > /usr/local/bin/map_stop.sh << 'EOF'
#!/bin/bash
/usr/local/bin/bt site_stop 12
EOF
cat > /usr/local/bin/map_start.sh << 'EOF'
#!/bin/bash
/usr/local/bin/bt site_start 12
EOF
chmod +x /usr/local/bin/map_*.sh

cat > /etc/sudoers.d/mapsync << 'EOF'
mapsync ALL=(root) NOPASSWD: /usr/local/bin/map_status.sh, /usr/local/bin/map_stop.sh, /usr/local/bin/map_start.sh
EOF
chmod 440 /etc/sudoers.d/mapsync

sudo -u mapsync sudo /usr/local/bin/map_status.sh
注意：不同宝塔版本子命令名可能是 site_stop/siteStop，site_status 输出可能是 start/stop 或 running。先用 bt --help 和手动执行确认，脚本里 "start" in out.lower() 的判断字符串要对应。

第 3 步：校验脚本 /www/server/panel/script/validate_map.py

python
import os, sys

LOCAL_DIR = "/www/wwwroot/squaremap_map"   # 与主脚本 REMOTE_DIR 一致
MIN_INDEX = 1024                            # 与主脚本 MIN_INDEX_SIZE 一致
MIN_TILES = 10                              # 与主脚本 MIN_TILE_COUNT 一致

errors = []
idx = os.path.join(LOCAL_DIR, "index.html")
if not os.path.isfile(idx):
    errors.append("缺少 index.html")
elif os.path.getsize(idx) < MIN_INDEX:
    errors.append(f"index.html 过小({os.path.getsize(idx)}B)")

leftovers = []
for dp, _, fs in os.walk(LOCAL_DIR):
    for n in fs:
        if n.endswith(".uploading") or n.endswith(".downloading"):
            leftovers.append(os.path.join(dp, n))
if leftovers:
    errors.append(f"存在 {len(leftovers)} 个临时文件残留")

tiles = 0
td = os.path.join(LOCAL_DIR, "tiles")
if os.path.isdir(td):
    for _, _, fs in os.walk(td):
        tiles += len(fs)
if tiles < MIN_TILES:
    errors.append(f"tiles 文件数 {tiles} 低于阈值 {MIN_TILES}")

for e in errors:
    print(e)
sys.exit(0 if not errors else 1)
三个参数必须和主脚本一致。

第 4 步：安全组

宝塔腾讯云实例入站规则加：TCP 22，来源填游戏服出口 IP（游戏服 curl ifconfig.me 查），不要 0.0.0.0/0。

4.3 宝塔 HTML 项目
宝塔面板 → 网站 → HTML项目 → 添加：

绑定域名：map.mcvcr.cn（先解析到宝塔公网 IP）

根目录：/www/wwwroot/squaremap_map（专用目录，与 REMOTE_DIR 一致）

SSL：Let's Encrypt 免费证书 + 强制 HTTPS

5. 部署检查清单（按顺序执行并记录结果）
游戏服 curl ifconfig.me 能返回 IP（能出网）

游戏服 Test-NetConnection 宝塔公网IP -Port 22 通

游戏服 ssh -i C:\mc\keys\bt_key mapsync@宝塔公网IP echo ok 返回 ok

宝塔 sudo -u mapsync sudo /usr/local/bin/map_status.sh 返回正常

主脚本 DRY_RUN=True 跑一次，差异清单合理（看待删除列表没有意外文件）

DRY_RUN=False + DELETE_REMOTE=False 跑一次，文件能正常上传、网页能打开

确认无误后 DELETE_REMOTE=True 再跑一次

加 Windows 任务计划程序（每 2 分钟）

6. 待办项（优先级从高到低）
6.1 失败告警（必做，风险最高）：校验失败时站点保持停止，sys.exit(2) 只在任务计划程序"上次运行结果"显示非零，不会主动通知。需在脚本失败分支加企业微信/钉钉 webhook：

python
subprocess.run(["curl", "-s", "-X", "POST", "https://qyapi.weixin.qq.com/...",
                "-H", "Content-Type: application/json",
                "-d", '{"msgtype":"text","text":{"content":"squaremap 同步失败，地图站点已停止"}}'])
6.2 看门狗（建议做）：脚本中途被 kill 或网络中断时站点会停在"停止"状态。宝塔加低频（每 10 分钟）计划任务：检查站点若停止超过 5 分钟 且 同步日志最后一行显示上次校验通过 → 自动启站。

6.3 日志轮转：游戏服 C:\mc\logs\squaremap_push.log 持续追加，需定期清理。

6.4 同步与渲染错开：fullrender 运行时同步可能抓到半成品，安排在凌晨低峰。

7. 已知 YAML 坑
visibility-limits 里 enabled: 'false' 带引号是字符串，YAML 会当"真"，限制反而生效。必须是 enabled: false 不加引号。已在配置中修正。

8. 约束与禁止事项
不要改 internal-webserver.enabled: false（静态模式核心）

不要改 web-address（必须指向宝塔域名）

不要用 service nginx stop 或任何全局命令启停网站

不要给 mapsync 用户 root 权限，只用 sudoers 白名单

不要复用 SSH 连接或缓存文件清单

不要跳过 DRY_RUN 首次验证

不要把 REMOTE_DIR 指向非专用目录（DELETE_REMOTE 会删多余文件）

9. 你必须输出的报告格式
执行完成后，按以下结构输出报告，每一项都要填实际值，不能写"略"或"同上"。

9.1 完成状态总览
用表格列出每个步骤的完成状态：

步骤	状态	备注
游戏服 paramiko 安装	✅/❌/跳过	实际版本
SSH 密钥生成 + 公钥部署	✅/❌	密钥路径、公钥指纹
宝塔 mapsync 用户创建	✅/❌	组、权限
包装脚本 + sudoers	✅/❌	实际 SITE_ID
validate_map.py 部署	✅/❌	实际路径
push_squaremap.py 部署	✅/❌	实际路径
安全组 22 端口规则	✅/❌	来源 IP
宝塔 HTML 项目	✅/❌	域名、根目录、SSL
DRY_RUN 首次验证	✅/❌	差异数量
首次真实同步	✅/❌	上传/删除数、耗时
DELETE_REMOTE=True 验证	✅/❌	结果
Windows 任务计划程序	✅/❌	周期、上次运行结果
失败告警（6.1）	✅/❌/未做	实际方案
看门狗（6.2）	✅/❌/未做	实际方案
9.2 实际配置值
逐项列出所有配置项实际填入的值（不是文档里的示例值）：

text
BT_HOST = 
BT_PORT = 
BT_USER = 
BT_KEY = 
SITE_ID = 
LOCAL_DIR = 
REMOTE_DIR = 
DELETE_REMOTE = 
DRY_RUN = 
MIN_INDEX_SIZE = 
MIN_TILE_COUNT = 
游戏服出口 IP = 
宝塔公网 IP = 
9.3 测试结果实录
按第 5 节检查清单逐条贴实际命令输出（截取关键行即可）：

curl ifconfig.me 输出：

Test-NetConnection 输出：

ssh ... echo ok 输出：

sudo -u mapsync sudo map_status.sh 输出：

DRY_RUN 日志（差异数量、前 10 条待删/待传）：

首次同步日志（上传数、删除数、耗时、校验 exit code）：

DELETE_REMOTE=True 后日志：

任务计划程序上次运行结果（退出码）：

9.4 遇到的问题与处理
每条问题按「现象 → 原因 → 处理 → 结果」四段写，包括但不限于：

连接失败/认证失败

bt 子命令名不对

权限 403

SSH 密钥权限问题（Windows authorized_keys 权限敏感）

路径格式问题（Windows SFTP 路径是 /C:/... 不是 C:\...）

校验阈值需要调整（实际 index.html 大小、tiles 数量）

9.5 未完成项
列出 6.1~6.4 中哪些没做、原因、建议下一步。失败告警（6.1）如果没做，必须明确说明原因。

9.6 文件清单
列出创建/修改的所有文件及路径：

路径	位置	用途
...	游戏服/宝塔	...
9.7 是否可交付
当前系统是否可正常工作：是/否

是否有阻塞问题：列出

建议原 AI 审查重点：列出

10. 审查与完成版流程
你输出的报告会交回原 AI 审查。审查通过后，原 AI 会输出一份最终完成版文档（包含实际部署值、测试实录、遗留问题）。所以：

报告里的每个值都必须是你实际执行得到的，不能是推测或照抄文档

如果某步没做或失败，如实写，不要假装完成

如果实际环境和文档假设不符（比如宝塔版本不同导致 bt 子命令名不同），记录偏差和处理方式

报告要能让原 AI 不重新登录机器就判断部署是否成功

现在开始执行。完成后按第 9 节格式输出报告。
