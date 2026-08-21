# 机场性能监控平台搭建｜用 SLI/SLO 量化"到底好不好用"（2026-05-21 专题）

> 本仓库是「2026 年最佳机场推荐」系列的**性能监控专项**。
>
> 别人的机场评测是"我用着挺快的"，本篇要做的是：**建一套持续运行的监控系统，
> 用 30 天的曲线和数字告诉你——这个机场到底值不值这个价。**
>
> 你会得到：指标体系、Exporter 代码、Prometheus 配置、告警规则、Grafana 大屏、性能基线方法。

---

## 一句话讲清价值

**没有监控的机场评测，等于没有体温计的看病。**

| 场景 | 无监控 | 有监控 |
|------|-------|-------|
| 机场宣传"99.9% 在线" | 只能信 | 30 天实测在线率 98.4%，有据可查 |
| 觉得晚高峰变慢了 | "好像慢了？" | P95 延迟从 92ms 涨到 340ms，21:00-23:00 集中 |
| 要不要续费 | 凭感觉 | 可用率 + 解锁率 + 延迟三项打分，横向对比 |
| 找客服 | "你们网络不行" | "HK 组 5/20 号 20:41 起可用率 0%，持续 47 分钟" |
| 换机场 | 换了才知道好坏 | 新旧机场同期并行监控，数据说话 |

---

## 目录

- [第一章：指标体系设计（先想清楚测什么）](#第一章指标体系设计)
- [第二章：SLI / SLO / 错误预算](#第二章sli--slo--错误预算)
- [第三章：架构选型（三种规模三套方案）](#第三章架构选型)
- [第四章：自研 Exporter（Python，可直接用）](#第四章自研-exporterpython可直接用)
- [第五章：Prometheus 配置与录制规则](#第五章prometheus-配置与录制规则)
- [第六章：告警规则（PromQL 实战）](#第六章告警规则promql-实战)
- [第七章：Grafana 大屏设计](#第七章grafana-大屏设计)
- [第八章：性能基线建立方法](#第八章性能基线建立方法)
- [第九章：轻量方案（不装 Prometheus 也能监控）](#第九章轻量方案)
- [第十章：用监控数据做机场横向评测](#第十章用监控数据做机场横向评测)
- [机场选择：可监控性评估维度](#机场选择可监控性评估维度)
- [推荐服务与资源](#推荐服务与资源)

---

## 第一章：指标体系设计

### 四个黄金信号（改编自 SRE 方法论）

| 信号 | 机场场景下的含义 | 指标名 |
|------|----------------|-------|
| **延迟** | 建立连接与首字节耗时 | `airport_node_delay_ms` |
| **流量** | 上下行速率、连接数 | `airport_traffic_bytes_total` |
| **错误** | 探测失败、握手失败、DNS 失败 | `airport_probe_failures_total` |
| **饱和度** | 带宽跑满程度、连接数占比 | `airport_bandwidth_utilization` |

### 完整指标清单（建议采集的 14 个）

| 指标 | 类型 | 标签 | 采集周期 | 用途 |
|------|------|------|---------|------|
| `airport_node_delay_ms` | Gauge | node, region, provider | 60s | 延迟趋势、P95 |
| `airport_node_up` | Gauge | node, region | 60s | 可用率、在线率 |
| `airport_probe_success_total` | Counter | node, target | 60s | 成功率计算 |
| `airport_probe_failures_total` | Counter | node, target, reason | 60s | 错误分类 |
| `airport_download_mbps` | Gauge | node | 30min | 真实带宽 |
| `airport_upload_mbps` | Gauge | node | 60min | 上行能力 |
| `airport_jitter_ms` | Gauge | node | 60s | 抖动（游戏/通话关键） |
| `airport_packet_loss_ratio` | Gauge | node | 5min | 丢包率 |
| `airport_unlock_status` | Gauge | node, platform | 30min | 流媒体解锁 |
| `airport_exit_ip_changes_total` | Counter | node | 30min | 出口漂移次数 |
| `airport_connections_active` | Gauge | — | 30s | 并发连接 |
| `airport_traffic_bytes_total` | Counter | direction | 15s | 流量统计 |
| `airport_subscription_expire_seconds` | Gauge | provider | 6h | 到期提醒 |
| `airport_subscription_quota_ratio` | Gauge | provider | 6h | 流量余额 |

### 采集频率的取舍

**别把所有指标都设成 15 秒。** 采集本身是有成本的：

| 频率 | 适用指标 | 代价 |
|------|---------|------|
| 15s | 流量计数（本地读取，零外部请求） | 极低 |
| 60s | 延迟、可用性（轻量 HTTP 204） | 低 |
| 5min | 丢包率（需多包统计） | 中 |
| 30min | 带宽、解锁状态（消耗真实流量） | **高，务必控制** |
| 6h | 订阅信息 | 极低 |

**血泪教训**：把带宽测速设成 5 分钟一次，一个月能白烧掉 100+ GB 流量。

---

## 第二章：SLI / SLO / 错误预算

### 定义你的 SLI（服务水平指标）

不要笼统说"可用"。给出可计算的定义：

```
SLI_可用性 = 成功探测数 / 总探测数           （目标站点 HTTP 204 成功即算成功）
SLI_延迟   = 延迟 < 200ms 的探测数 / 总探测数  （不是平均延迟！）
SLI_解锁   = 解锁成功次数 / 解锁探测次数
SLI_带宽   = 下载速率 ≥ 30 Mbps 的测试次数 / 总测试次数
```

**关键点**：SLI 要用"**好的请求比例**"，而不是平均值。
平均延迟 120ms 可能是"一半 40ms 一半 200ms"，体验完全不同。

### 设定 SLO（服务水平目标）

按用途分层，别一刀切：

| 用途 | 可用性 SLO | 延迟 SLO | 解锁 SLO | 月度允许故障 |
|------|-----------|---------|---------|-------------|
| 日常浏览 | 99.0% | 90% < 300ms | — | 7.2 小时 |
| 远程办公 | 99.5% | 95% < 200ms | — | 3.6 小时 |
| 流媒体 | 99.0% | 90% < 250ms | 95% | 7.2 小时 |
| 在线游戏 | 99.5% | 99% < 120ms，抖动 < 30ms | — | 3.6 小时 |
| 开发协作 | 99.5% | 95% < 250ms | — | 3.6 小时 |

### 错误预算的用法

月度 SLO 99.5% → 允许不可用 0.5% ≈ **3.6 小时/月**。

```
预算消耗 < 50%  → 一切正常，可以放心折腾配置
预算消耗 50-80% → 停止非必要变更，观察
预算消耗 > 80%  → 启用备用订阅，评估更换服务商
预算耗尽        → 该换了，用数据去申请退款或降级套餐
```

这套方法把"我觉得这机场不行"变成了"**本月错误预算已消耗 143%，超支 43%**"，
去找客服或做决策时，说服力完全不同。

---

## 第三章：架构选型

### 方案 A：单机极简（个人自用，推荐起步）

```
采集脚本(cron 60s) → SQLite → 本地 HTML 报表
```

- 优点：零依赖、5 分钟搭好、不占资源
- 缺点：无实时告警、图表简陋
- 适合：1 台设备、只想知道"这机场稳不稳"

### 方案 B：Prometheus + Grafana（推荐主力）

```
自研 Exporter (:9101)
      ↓ scrape
   Prometheus  ←→  Alertmanager → 手机推送
      ↓ query
    Grafana（大屏 + 告警面板）
```

- 优点：标准生态、告警强大、历史查询灵活
- 缺点：需要一台常驻机器（树莓派/低配 VPS/家里小主机都够）
- 资源占用：Prometheus 约 200-400MB 内存（15 天数据），Grafana 约 150MB

### 方案 C：Prometheus + VictoriaMetrics（长期存储）

数据保留 1 年以上时，用 VictoriaMetrics 替代 Prometheus 存储层，
磁盘占用能降到 1/5，单机也能存两年数据用于**跨年度服务商对比**。

### 三方案对比

| 维度 | A 单机极简 | B Prom+Grafana | C +VictoriaMetrics |
|------|-----------|----------------|-------------------|
| 搭建时间 | 5 分钟 | 1-2 小时 | 2-3 小时 |
| 实时告警 | ✗ | ✓ | ✓ |
| 数据保留 | 手动清理 | 15-90 天 | 1-3 年 |
| 内存占用 | < 50MB | 400-600MB | 300-500MB |
| 适合人数 | 1 人 | 1 人-小团队 | 长期数据党 |

Docker Compose 一把起（方案 B）：

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./rules:/etc/prometheus/rules:ro
      - prom-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=90d'
    ports: ['9090:9090']
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=change_me_please
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes: [grafana-data:/var/lib/grafana]
    ports: ['3000:3000']
    restart: unless-stopped

  alertmanager:
    image: prom/alertmanager:latest
    volumes: ['./alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro']
    ports: ['9093:9093']
    restart: unless-stopped

  airport-exporter:
    build: ./exporter
    network_mode: host          # 需要访问本机 7890 / 9090 内核端口
    environment:
      - CLASH_API=http://127.0.0.1:9090
      - CLASH_SECRET=${CLASH_SECRET}
      - PROXY=http://127.0.0.1:7890
    restart: unless-stopped

volumes:
  prom-data:
  grafana-data:
```

---

## 第四章：自研 Exporter（Python，可直接用）

没有现成的"机场 exporter"，自己写一个只需 200 行。零第三方依赖，标准库即可。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
airport_exporter.py —— 机场性能 Prometheus Exporter
暴露端口: :9101/metrics
依赖: 仅标准库（内核需开启 external-controller）
环境变量:
  CLASH_API     默认 http://127.0.0.1:9090
  CLASH_SECRET  内核 secret（可空）
  PROXY         本地代理，默认 http://127.0.0.1:7890
  DELAY_INTERVAL 延迟采集间隔秒，默认 60
  HEAVY_INTERVAL 带宽/解锁采集间隔秒，默认 1800
"""
import json
import os
import re
import threading
import time
import urllib.parse
import urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

API = os.getenv('CLASH_API', 'http://127.0.0.1:9090')
SECRET = os.getenv('CLASH_SECRET', '')
PROXY = os.getenv('PROXY', 'http://127.0.0.1:7890')
DELAY_INTERVAL = int(os.getenv('DELAY_INTERVAL', '60'))
HEAVY_INTERVAL = int(os.getenv('HEAVY_INTERVAL', '1800'))
PROBE_URL = 'https://www.gstatic.com/generate_204'
DL_URL = 'https://speed.cloudflare.com/__down?bytes=20000000'   # 20MB

REGION_MAP = [
    (r'香港|HK|Hong', 'HK'), (r'台湾|TW|Taiwan', 'TW'),
    (r'日本|JP|Japan|Tokyo|Osaka', 'JP'), (r'新加坡|SG|Singapore', 'SG'),
    (r'美国|US|United|LA|SJC|Seattle', 'US'), (r'韩国|KR|Korea|Seoul', 'KR'),
    (r'英国|UK|London', 'UK'), (r'德国|DE|Frankfurt', 'DE'),
]
UNLOCK_TARGETS = {
    'netflix': 'https://www.netflix.com/title/81280792',
    'youtube': 'https://www.youtube.com/generate_204',
    'disney': 'https://www.disneyplus.com',
    'github': 'https://api.github.com/zen',
}

STORE = {'delay': {}, 'up': {}, 'jitter': {}, 'hist': {},
         'bw': {}, 'unlock': {}, 'traffic': {'up': 0, 'down': 0},
         'conns': 0, 'fail': {}, 'sub': {}, 'exit_changes': {}, 'exit_ip': {}}
LOCK = threading.Lock()


def region_of(name):
    for pat, code in REGION_MAP:
        if re.search(pat, name, re.I):
            return code
    return 'OTHER'


def api(path):
    req = urllib.request.Request(f'{API}{path}')
    if SECRET:
        req.add_header('Authorization', f'Bearer {SECRET}')
    with urllib.request.urlopen(req, timeout=15) as r:
        b = r.read()
        return json.loads(b) if b else {}


def real_nodes():
    virtual = {'Selector', 'URLTest', 'Fallback', 'LoadBalance',
               'Direct', 'Reject', 'Relay', 'Compatible', 'Pass'}
    try:
        return [n for n, v in api('/proxies')['proxies'].items()
                if v.get('type') not in virtual]
    except Exception:
        return []


def probe_delay(node):
    q = urllib.parse.urlencode({'url': PROBE_URL, 'timeout': 3000})
    try:
        return api(f'/proxies/{urllib.parse.quote(node)}/delay?{q}').get('delay', 0) or 0
    except Exception:
        return 0


def collect_delay():
    while True:
        nodes = real_nodes()
        for n in nodes:
            d = probe_delay(n)
            with LOCK:
                STORE['delay'][n] = d
                STORE['up'][n] = 1 if d > 0 else 0
                h = STORE['hist'].setdefault(n, [])
                if d > 0:
                    h.append(d)
                    del h[:-20]                       # 保留最近 20 个样本
                    STORE['jitter'][n] = max(h) - min(h)
                else:
                    key = (n, 'timeout')
                    STORE['fail'][key] = STORE['fail'].get(key, 0) + 1
        try:
            with LOCK:
                STORE['conns'] = len(api('/connections').get('connections') or [])
        except Exception:
            pass
        time.sleep(DELAY_INTERVAL)


def opener():
    h = urllib.request.ProxyHandler({'http': PROXY, 'https': PROXY})
    return urllib.request.build_opener(h)


def collect_heavy():
    while True:
        op = opener()
        # 带宽
        try:
            t0 = time.time()
            with op.open(DL_URL, timeout=60) as r:
                total = 0
                while True:
                    chunk = r.read(65536)
                    if not chunk:
                        break
                    total += len(chunk)
                    if time.time() - t0 > 15:          # 最多测 15 秒
                        break
            dt = max(time.time() - t0, 0.001)
            with LOCK:
                STORE['bw']['current'] = round(total * 8 / dt / 1e6, 2)
        except Exception:
            with LOCK:
                STORE['bw']['current'] = 0.0
        # 解锁
        for plat, url in UNLOCK_TARGETS.items():
            ok = 0
            try:
                with op.open(url, timeout=20) as r:
                    ok = 1 if r.status < 400 else 0
            except Exception:
                ok = 0
            with LOCK:
                STORE['unlock'][plat] = ok
        # 出口 IP 漂移
        try:
            with op.open('https://ipinfo.io/json', timeout=20) as r:
                info = json.loads(r.read())
            ip = info.get('ip', '')
            with LOCK:
                prev = STORE['exit_ip'].get('current')
                if prev and prev != ip:
                    STORE['exit_changes']['current'] = \
                        STORE['exit_changes'].get('current', 0) + 1
                STORE['exit_ip']['current'] = ip
        except Exception:
            pass
        time.sleep(HEAVY_INTERVAL)


def collect_traffic():
    """读取内核累计流量（本地接口，成本极低）"""
    while True:
        try:
            req = urllib.request.Request(f'{API}/traffic')
            if SECRET:
                req.add_header('Authorization', f'Bearer {SECRET}')
            with urllib.request.urlopen(req, timeout=30) as r:
                line = r.readline()
                if line:
                    d = json.loads(line)
                    with LOCK:
                        STORE['traffic']['up'] += int(d.get('up', 0))
                        STORE['traffic']['down'] += int(d.get('down', 0))
        except Exception:
            time.sleep(5)
        time.sleep(15)


def render():
    out = []
    a = out.append
    with LOCK:
        a('# HELP airport_node_delay_ms 节点延迟毫秒，0 表示超时')
        a('# TYPE airport_node_delay_ms gauge')
        for n, d in STORE['delay'].items():
            a(f'airport_node_delay_ms{{node="{n}",region="{region_of(n)}"}} {d}')

        a('# HELP airport_node_up 节点是否可用')
        a('# TYPE airport_node_up gauge')
        for n, u in STORE['up'].items():
            a(f'airport_node_up{{node="{n}",region="{region_of(n)}"}} {u}')

        a('# HELP airport_jitter_ms 最近 20 次采样的延迟极差')
        a('# TYPE airport_jitter_ms gauge')
        for n, j in STORE['jitter'].items():
            a(f'airport_jitter_ms{{node="{n}",region="{region_of(n)}"}} {j}')

        a('# HELP airport_probe_failures_total 探测失败累计')
        a('# TYPE airport_probe_failures_total counter')
        for (n, reason), c in STORE['fail'].items():
            a(f'airport_probe_failures_total{{node="{n}",reason="{reason}"}} {c}')

        a('# HELP airport_download_mbps 当前出口下载带宽')
        a('# TYPE airport_download_mbps gauge')
        a(f'airport_download_mbps {STORE["bw"].get("current", 0)}')

        a('# HELP airport_unlock_status 流媒体/平台可达性')
        a('# TYPE airport_unlock_status gauge')
        for p, v in STORE['unlock'].items():
            a(f'airport_unlock_status{{platform="{p}"}} {v}')

        a('# HELP airport_exit_ip_changes_total 出口 IP 变更次数')
        a('# TYPE airport_exit_ip_changes_total counter')
        a(f'airport_exit_ip_changes_total {STORE["exit_changes"].get("current", 0)}')

        a('# HELP airport_connections_active 当前活动连接数')
        a('# TYPE airport_connections_active gauge')
        a(f'airport_connections_active {STORE["conns"]}')

        a('# HELP airport_traffic_bytes_total 累计流量字节')
        a('# TYPE airport_traffic_bytes_total counter')
        a(f'airport_traffic_bytes_total{{direction="up"}} {STORE["traffic"]["up"]}')
        a(f'airport_traffic_bytes_total{{direction="down"}} {STORE["traffic"]["down"]}')
    return '\n'.join(out) + '\n'


class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path.startswith('/metrics'):
            body = render().encode()
            self.send_response(200)
            self.send_header('Content-Type', 'text/plain; version=0.0.4')
            self.send_header('Content-Length', str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        else:
            self.send_response(404)
            self.end_headers()

    def log_message(self, *a):
        pass


if __name__ == '__main__':
    for fn in (collect_delay, collect_heavy, collect_traffic):
        threading.Thread(target=fn, daemon=True).start()
    print('airport_exporter listening on :9101/metrics')
    HTTPServer(('0.0.0.0', 9101), H).serve_forever()
```

验证：

```bash
python3 airport_exporter.py &
sleep 90
curl -s localhost:9101/metrics | head -30
```

---

## 第五章：Prometheus 配置与录制规则

```yaml
# prometheus.yml
global:
  scrape_interval: 60s
  evaluation_interval: 60s
  external_labels:
    setup: home

rule_files:
  - /etc/prometheus/rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

scrape_configs:
  - job_name: airport
    static_configs:
      - targets: ['127.0.0.1:9101']
        labels:
          provider: primary

  # 如果你并行监控两家机场做对比，就再加一个 exporter 实例
  - job_name: airport-secondary
    static_configs:
      - targets: ['127.0.0.1:9102']
        labels:
          provider: secondary
```

### 录制规则（预计算，让大屏秒开）

```yaml
# rules/airport-recording.yml
groups:
  - name: airport-recording
    interval: 60s
    rules:
      # 整体可用率（按地区）
      - record: airport:region_availability:ratio
        expr: avg by (region) (airport_node_up)

      # 全局可用率
      - record: airport:availability:ratio
        expr: avg(airport_node_up)

      # 只统计存活节点的延迟，避免 0 值拉低均值
      - record: airport:alive_delay:avg
        expr: |
          avg by (region) (airport_node_delay_ms > 0)

      # 达标率：延迟 < 200ms 的节点占比（这就是 SLI_延迟）
      - record: airport:delay_slo:ratio
        expr: |
          count(airport_node_delay_ms > 0 and airport_node_delay_ms < 200)
          /
          count(airport_node_up == 1)

      # 每小时新增探测失败
      - record: airport:probe_failures:rate1h
        expr: sum by (node) (increase(airport_probe_failures_total[1h]))

      # 解锁综合率
      - record: airport:unlock:ratio
        expr: avg(airport_unlock_status)

      # 30 天滚动可用率（用于 SLO 结算）
      - record: airport:availability:30d
        expr: avg_over_time(airport:availability:ratio[30d])
```

---

## 第六章：告警规则（PromQL 实战）

```yaml
# rules/airport-alerts.yml
groups:
  - name: airport-alerts
    rules:
      # ===== P1 严重 =====
      - alert: AirportAllNodesDown
        expr: airport:availability:ratio == 0
        for: 3m
        labels: { severity: critical }
        annotations:
          summary: "全部节点不可用（已持续 3 分钟）"
          description: "所有节点探测失败。请先确认本地网络，再检查订阅与机场状态页。"

      - alert: RegionGroupDown
        expr: airport:region_availability:ratio == 0
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "{{ $labels.region }} 地区全部节点不可用"
          description: "该地区所有节点探测失败，其他地区可能正常，建议临时切换地区组。"

      # ===== P2 警告 =====
      - alert: AvailabilityBelowSLO
        expr: avg_over_time(airport:availability:ratio[1h]) < 0.95
        for: 15m
        labels: { severity: warning }
        annotations:
          summary: "1 小时可用率低于 95%"
          description: "当前 {{ $value | humanizePercentage }}，低于 SLO 门槛。"

      - alert: DelaySLOBreach
        expr: airport:delay_slo:ratio < 0.7
        for: 20m
        labels: { severity: warning }
        annotations:
          summary: "延迟达标率低于 70%"
          description: "仅 {{ $value | humanizePercentage }} 的节点延迟 < 200ms。"

      # 与自身基线对比：比过去 7 天同期慢 1.5 倍以上
      - alert: DelayRegressionVsBaseline
        expr: |
          airport:alive_delay:avg
            > 1.5 * (airport:alive_delay:avg offset 7d)
        for: 30m
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.region }} 延迟相比 7 天前明显退化"
          description: "当前 {{ $value | printf \"%.0f\" }}ms，超过上周同期 1.5 倍。"

      - alert: HighJitter
        expr: avg_over_time(airport_jitter_ms[10m]) > 150
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.node }} 抖动过大"
          description: "抖动 {{ $value | printf \"%.0f\" }}ms，游戏与语音会明显卡顿。"

      - alert: UnlockDegraded
        expr: airport_unlock_status == 0
        for: 30m
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.platform }} 解锁失效"
          description: "持续 30 分钟不可达，可能是出口 IP 被识别。"

      - alert: ExitIPFlapping
        expr: increase(airport_exit_ip_changes_total[1h]) > 5
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "出口 IP 一小时内变更超过 5 次"
          description: "中转出口频繁漂移，会导致登录态失效与解锁不稳。"

      # ===== P3 提示 =====
      - alert: NodeFlaky
        expr: airport:probe_failures:rate1h > 10
        for: 10m
        labels: { severity: info }
        annotations:
          summary: "{{ $labels.node }} 一小时内失败超过 10 次"
          description: "建议从常用节点列表中移除该节点。"

      - alert: ConnectionsSurge
        expr: airport_connections_active > 800
        for: 10m
        labels: { severity: info }
        annotations:
          summary: "活动连接数异常偏高"
          description: "当前 {{ $value }} 条，通常是某个应用在疯狂重连。"

      - alert: BandwidthLow
        expr: avg_over_time(airport_download_mbps[1h]) < 10
        for: 30m
        labels: { severity: warning }
        annotations:
          summary: "平均下载带宽低于 10 Mbps"
          description: "当前 {{ $value | printf \"%.1f\" }} Mbps，4K 播放会持续缓冲。"
```

### Alertmanager：抑制与静默

```yaml
# alertmanager.yml
route:
  receiver: default
  group_by: ['alertname', 'region']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: [ 'severity="critical"' ]
      receiver: push-mobile
      repeat_interval: 30m
    - matchers: [ 'severity="info"' ]
      receiver: log-only
      repeat_interval: 24h

# 全站挂了就别再重复报单个地区/单个节点
inhibit_rules:
  - source_matchers: [ 'alertname="AirportAllNodesDown"' ]
    target_matchers: [ 'severity=~"warning|info"' ]
    equal: ['setup']
  - source_matchers: [ 'alertname="RegionGroupDown"' ]
    target_matchers: [ 'alertname="NodeFlaky"' ]
    equal: ['region']

receivers:
  - name: default
  - name: log-only
  - name: push-mobile
    webhook_configs:
      - url: 'http://127.0.0.1:8080/push'      # 换成你自己的推送网关
        send_resolved: true
```

**抑制规则是告警能不能长期开着的关键**。没有抑制，一次机房故障会给你推 40 条通知，
第二天你就把告警关了。

---

## 第七章：Grafana 大屏设计

### 布局：三行足够

```
┌───────────────────────────────────────────────────────────┐
│ 行1 概览：可用率 | 延迟达标率 | 当前带宽 | 解锁率 | 错误预算  │  ← Stat 面板
├───────────────────────────────────────────────────────────┤
│ 行2 趋势：延迟 P50/P95 曲线   │   可用率曲线（按地区堆叠）    │
├───────────────────────────────────────────────────────────┤
│ 行3 明细：节点延迟热力图      │   失败 TopN 表格 | 解锁状态灯 │
└───────────────────────────────────────────────────────────┘
```

### 核心面板 PromQL

```promql
# 1. 当前可用率（Stat，单位 percentunit）
airport:availability:ratio

# 2. 延迟达标率
airport:delay_slo:ratio

# 3. 存活节点延迟 P95（Time series）
quantile(0.95, airport_node_delay_ms > 0)

# 4. 存活节点延迟 P50
quantile(0.50, airport_node_delay_ms > 0)

# 5. 按地区可用率（Time series，堆叠）
airport:region_availability:ratio

# 6. 节点延迟热力图（Heatmap，横轴时间纵轴节点）
airport_node_delay_ms > 0

# 7. 失败 TopN（Table，Instant 查询）
topk(10, increase(airport_probe_failures_total[24h]))

# 8. 30 天错误预算消耗率（SLO 99.5%）
(1 - airport:availability:30d) / 0.005

# 9. 解锁状态（Stat，值映射 1=解锁 0=失效）
airport_unlock_status

# 10. 今日流量（Stat，单位 bytes）
increase(airport_traffic_bytes_total[24h])

# 11. 最不稳定的 5 个节点（按抖动）
topk(5, avg_over_time(airport_jitter_ms[6h]))

# 12. 晚高峰专用：只看 21:00-23:00 的延迟
# Grafana 里用时间范围过滤即可，无需特殊 PromQL
```

### 设计原则（比面板数量更重要）

1. **首屏 5 个数字定生死**：可用率、延迟达标率、带宽、解锁率、错误预算
2. **颜色阈值统一**：绿 ≥ SLO、黄 = 接近、红 = 已破
3. **一切曲线加基线**：用 `offset 7d` 画一条上周同期虚线做对比
4. **不放平均延迟**：只放 P50 和 P95
5. **热力图优先**：20 个节点用曲线图会糊成一团，热力图一眼看出问题节点
6. **面板不超过 12 个**：超过就没人看了

---

## 第八章：性能基线建立方法

### 为什么必须有基线

"延迟 200ms 算不算慢？"——**没有基线，这个问题无解。**
晚高峰 200ms 可能很正常，凌晨 200ms 就是出问题了。

### 基线采集协议（严格执行 7 天）

| 项目 | 要求 |
|------|------|
| 周期 | 连续 7 天（含至少一个周末） |
| 时段 | 每小时至少 4 个采样点 |
| 节点 | 固定同一批节点，中途不换 |
| 网络 | 同一条本地宽带，不切热点 |
| 记录 | 延迟、可用性、带宽（每 30 分钟）、解锁（每 30 分钟） |

### 基线计算脚本

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
从 Prometheus 拉取历史数据，生成分时段性能基线
用法：python3 baseline.py --days 7 --out baseline.json
"""
import argparse
import json
import statistics
import time
import urllib.parse
import urllib.request
from collections import defaultdict

PROM = 'http://127.0.0.1:9090'


def query_range(expr, start, end, step='300s'):
    q = urllib.parse.urlencode({'query': expr, 'start': int(start),
                                'end': int(end), 'step': step})
    with urllib.request.urlopen(f'{PROM}/api/v1/query_range?{q}', timeout=60) as r:
        return json.loads(r.read())['data']['result']


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('--days', type=int, default=7)
    ap.add_argument('--out', default='baseline.json')
    args = ap.parse_args()

    end = time.time()
    start = end - args.days * 86400

    by_hour = defaultdict(list)
    avail_by_hour = defaultdict(list)

    for series in query_range('quantile(0.95, airport_node_delay_ms > 0)', start, end):
        for ts, val in series['values']:
            h = time.localtime(float(ts)).tm_hour
            try:
                by_hour[h].append(float(val))
            except ValueError:
                pass

    for series in query_range('airport:availability:ratio', start, end):
        for ts, val in series['values']:
            h = time.localtime(float(ts)).tm_hour
            try:
                avail_by_hour[h].append(float(val))
            except ValueError:
                pass

    baseline = {}
    print(f'{"时段":<8}{"P50":>8}{"P90":>8}{"P99":>8}{"可用率":>10}{"样本":>8}')
    for h in range(24):
        vals = sorted(by_hour.get(h, []))
        av = avail_by_hour.get(h, [])
        if len(vals) < 10:
            continue
        q = statistics.quantiles(vals, n=100)
        rec = {
            'p50': round(statistics.median(vals), 1),
            'p90': round(q[89], 1),
            'p99': round(q[98], 1),
            'avail': round(sum(av) / len(av), 4) if av else None,
            'samples': len(vals),
        }
        baseline[f'{h:02d}'] = rec
        print(f'{h:02d}:00   {rec["p50"]:>8}{rec["p90"]:>8}{rec["p99"]:>8}'
              f'{(rec["avail"] or 0):>10.2%}{rec["samples"]:>8}')

    peak = max(baseline.items(), key=lambda x: x[1]['p90']) if baseline else None
    best = min(baseline.items(), key=lambda x: x[1]['p90']) if baseline else None
    if peak and best:
        print(f'\n最差时段: {peak[0]}:00  P90={peak[1]["p90"]}ms')
        print(f'最佳时段: {best[0]}:00  P90={best[1]["p90"]}ms')
        print(f'高峰劣化倍数: {peak[1]["p90"] / max(best[1]["p90"], 1):.2f}x')

    json.dump(baseline, open(args.out, 'w', encoding='utf-8'),
              ensure_ascii=False, indent=2)
    print(f'\n基线已写入 {args.out}')


if __name__ == '__main__':
    main()
```

### 基线怎么用

| 用途 | 做法 |
|------|------|
| 判断"今天是不是变差了" | 当前值 vs 同时段 P90 |
| 判断"要不要换机场" | 高峰劣化倍数 > 3x 且持续两周 |
| 判断"新机场好不好" | 同期并行监控 7 天，对比同时段 P90 |
| 找最佳使用时段 | 看最佳时段，把大文件下载安排在那时 |
| 谈退款/降级 | 用 30 天可用率与 SLO 差距举证 |

**高峰劣化倍数**是本篇最推荐的单一指标：**晚高峰 P90 / 凌晨 P90**。

```
< 1.5x  → 优秀，说明带宽有余量
1.5-2.5x → 正常水平
2.5-4x  → 明显超售
> 4x    → 严重超售，晚上基本不可用
```

---

## 第九章：轻量方案

不想装 Prometheus？下面这个脚本 + SQLite 就能建基线。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""极简监控：每次运行采一个点，写入 SQLite；配 cron 每 5 分钟跑一次"""
import sqlite3
import time
import json
import urllib.request
import urllib.parse
import os

DB = os.path.expanduser('~/airport-monitor.db')
API = 'http://127.0.0.1:9090'
SECRET = os.getenv('CLASH_SECRET', '')

conn = sqlite3.connect(DB)
conn.execute('''CREATE TABLE IF NOT EXISTS metrics(
    ts INTEGER, hour INTEGER, node TEXT, delay INTEGER, up INTEGER)''')
conn.execute('CREATE INDEX IF NOT EXISTS idx_ts ON metrics(ts)')
conn.execute('CREATE INDEX IF NOT EXISTS idx_node ON metrics(node)')


def api(p):
    req = urllib.request.Request(API + p)
    if SECRET:
        req.add_header('Authorization', f'Bearer {SECRET}')
    with urllib.request.urlopen(req, timeout=15) as r:
        b = r.read()
        return json.loads(b) if b else {}


virtual = {'Selector', 'URLTest', 'Fallback', 'LoadBalance',
           'Direct', 'Reject', 'Relay', 'Compatible'}
nodes = [n for n, v in api('/proxies')['proxies'].items()
         if v.get('type') not in virtual]

now = int(time.time())
hour = time.localtime(now).tm_hour
rows = []
for n in nodes:
    q = urllib.parse.urlencode({'url': 'https://www.gstatic.com/generate_204',
                                'timeout': 3000})
    try:
        d = api(f'/proxies/{urllib.parse.quote(n)}/delay?{q}').get('delay', 0) or 0
    except Exception:
        d = 0
    rows.append((now, hour, n, d, 1 if d else 0))

conn.executemany('INSERT INTO metrics VALUES(?,?,?,?,?)', rows)
conn.execute('DELETE FROM metrics WHERE ts < ?', (now - 90 * 86400,))
conn.commit()

# 打印近 24h 小时基线
print(f'{"时段":<7}{"存活样本":>9}{"平均延迟":>10}{"可用率":>9}')
for h, cnt, avg, up in conn.execute('''
    SELECT hour, COUNT(*), AVG(CASE WHEN delay>0 THEN delay END), AVG(up)
    FROM metrics WHERE ts > ? GROUP BY hour ORDER BY hour''', (now - 7 * 86400,)):
    print(f'{h:02d}:00  {cnt:>9}{(avg or 0):>10.0f}{(up or 0):>9.1%}')
conn.close()
```

配 cron：

```cron
*/5 * * * * /usr/bin/python3 /opt/clash-ops/mini-monitor.py >> /var/log/airport-mon.log 2>&1
```

---

## 第十章：用监控数据做机场横向评测

这是把监控用出价值的最后一步：**并行监控两家机场，7 天后用数据决定留谁。**

### 做法

1. 起两个 exporter 实例（:9101 主 / :9102 备），各自连一份订阅
2. Prometheus 用 `provider` 标签区分
3. 7 天后跑对比查询

```promql
# 可用率对比
avg by (provider) (avg_over_time(airport_node_up[7d]))

# 延迟 P95 对比
quantile by (provider) (0.95, airport_node_delay_ms > 0)

# 晚高峰劣化倍数对比（21-23 点 vs 凌晨 3-5 点，需按时段查两次）
quantile by (provider) (0.90, airport_node_delay_ms > 0)

# 解锁率对比
avg by (provider) (avg_over_time(airport_unlock_status[7d]))

# 抖动对比
avg by (provider) (avg_over_time(airport_jitter_ms[7d]))
```

### 评分表模板

| 维度 | 权重 | 机场 A | 机场 B | 说明 |
|------|------|-------|-------|------|
| 7 天可用率 | 30% | 99.4% | 97.1% | 最重要，压倒一切 |
| 延迟 P95 | 20% | 118ms | 96ms | B 更快 |
| 高峰劣化倍数 | 20% | 1.6x | 3.4x | **A 明显不超售** |
| 解锁率 | 15% | 100% | 75% | A 全解锁 |
| 抖动均值 | 10% | 22ms | 61ms | A 更稳 |
| 价格/月 | 5% | 25 元 | 19 元 | B 便宜 |

**这张表的意义**：B 看起来"延迟更低更便宜"，但高峰劣化 3.4x 说明它严重超售，
晚上真正要用的时候不可用。**只看平均延迟选机场，是新手最常犯的错。**

---

## 机场选择：可监控性评估维度

一个机场"能不能被监控"，直接决定你能不能对它做质量管理：

| 维度 | 优秀 | 及格 | 无法监控 |
|------|------|------|---------|
| 节点命名 | 地区-序号-倍率，规范可解析 | 含地区关键字 | 纯 emoji/随机串，无法按地区聚合 |
| 节点稳定性 | 节点名长期稳定，变更有公告 | 偶尔变动 | 每天名字都不一样，时序数据断裂 |
| 订阅头信息 | 返回完整 `subscription-userinfo` | 只有流量 | 什么都没有，无法监控余额 |
| 状态页 | 独立 status + 历史故障记录 | 群公告 | 无，只能自己猜 |
| 请求频率 | 明确允许的探测频率 | 未说明但宽松 | 稍探测就限流/封号 |
| 协议与 UDP | 支持 UDP relay，可测抖动/丢包 | 部分节点支持 | 全不支持，游戏指标无从测 |
| 流量统计 | 用户中心逐日流量可查 | 只有总量 | 无，扣量无法举证 |
| 客服可举证 | 接受监控数据、给机房层面答复 | 模板回复 | 一律"重启试试" |

**结论**：要做长期监控，必须选**节点命名规范、节点名稳定、返回订阅信息头、有状态页**的服务商。
命名混乱的机场，你连"HK 组可用率"这种最基础的指标都算不出来。

本系列长期推荐 [ClashVIP](https://clashvip.net)：节点命名规范（地区+序号+倍率）、
支持多协议与 UDP relay（可测抖动与丢包）、返回标准订阅信息头、有中文技术客服可对接故障举证，
非常适合做本篇这套监控体系。更多服务商横向对比见 [nav.clashvip.net](https://nav.clashvip.net)，
配置与分流进阶教程见 [clashhub.net](https://clashhub.net)，
真实用户实测反馈与故障通报见 [bbs.clashhub.net](https://bbs.clashhub.net)。

监控系统需要一台 7x24 常驻的机器：Prometheus + Grafana + Exporter 全套约需 1 核 1G，
低配 VPS 或家用小主机都能胜任，选购参考 [vpsvip.net](https://vpsvip.net)。
Windows 客户端与版本说明见 [clash-for-windows.net](https://clash-for-windows.net)。

---

## 常见问题

**Q1：监控本身会不会消耗大量流量？**
延迟探测用 HTTP 204（几百字节），一天 20 个节点 × 1440 次也只有几十 MB。
**真正吃流量的是带宽测速**：20MB × 每 30 分钟 × 24 小时 = 约 1GB/天。
建议把 `HEAVY_INTERVAL` 设成 3600 或更长，或只在晚高峰测。

**Q2：Prometheus 磁盘占用多大？**
按本文指标量（约 20 节点 × 14 指标 × 60s），90 天大约 1.5-3 GB。够用。

**Q3：可以监控别人的机场吗？**
只能监控你自己订阅的服务。不要对不属于你的服务做高频探测。

**Q4：为什么 P95 比平均延迟重要？**
平均值会被大量健康节点稀释。你的实际体验取决于**最差的那部分请求**，
所以看 P95（甚至 P99）才有意义。

**Q5：告警一直误报怎么办？**
三步：拉长 `for` 时间窗、加抑制规则、把绝对阈值换成 `offset 7d` 基线对比。

**Q6：监控数据能用来找客服退款吗？**
能作为有力材料。关键是：连续记录、有时间戳、能区分本地故障与服务端故障。
本篇的日志与探测双证据结构，正是为此设计。

**Q7：树莓派跑得动吗？**
4GB 版本轻松跑 Prometheus + Grafana + Exporter。2GB 版本建议改用
VictoriaMetrics 或第九章的 SQLite 轻量方案。

**Q8：多久该复盘一次？**
建议每月看一次 30 天报表，每季度做一次机场横向对比。
日常靠告警就够，不必天天盯大屏。

---

## 免责声明

1. 本仓库仅提供技术信息与脚本参考，不参与任何商业活动
2. 请勿对非自有服务进行高频探测，遵守服务商使用条款
3. 监控数据可能包含订阅信息，请勿公开分享未脱敏的配置与数据库
4. 请遵守当地法律法规使用网络服务
5. 请勿用于任何违法用途

## 许可证

MIT License

---
**本篇专题**：性能监控平台 ｜ **系列**：2026 年最佳机场推荐
更新时间：2026-08-21
