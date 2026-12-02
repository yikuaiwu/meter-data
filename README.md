# meter-data

「每日要闻」App 的电表只读快照数据仓库（公开）。

## 用途

- `data/meter/latest.json`：6 台设备的最新快照，App 冷启动时读取。包含每台设备的**完整原始返回**，不是只挑当前 UI 显示的字段。
- `data/meter/raw/YYYY-MM-DD.jsonl`：追加式原始记录，每台设备每次拉取一行，永久保留。每行包含 `fetched_at`、`sn`、`endpoint`、`request`、`http_status`、`content_hash` 和完整的 `raw`。
- `data/meter/alert_state.json`：采集任务自身的异常连续计数，仅供告警判定，不影响展示数据。

采集由私有仓库 `yikuaiwu/notify-hub` 的 GitHub Actions 每小时执行一次，只调用 `client_device_info` 只读接口，不下发任何控制指令。

## 字段约定

`latest.json`：

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-02T15:xx:xx+08:00",
  "source": "client_device_info",
  "devices": {
    "YMxxxxxxxx": {
      "sn": "YMxxxxxxxx",
      "fetched_at": "2026-12-02T15:xx:xx+08:00",
      "read_time": "2026-12-02T14:58:00+08:00",
      "read_time_text": "12月02日 14:58",
      "raw": { "...": "云牧接口解密后的完整 JSON" }
    }
  },
  "health": {
    "last_success_at": "...",
    "max_read_time": "...",
    "hours_since_new_read": 1.2
  }
}
```

`raw/*.jsonl` 每行是一个 JSON 对象，成功记录带 `raw`，失败记录带 `error_type` / `error`，不会覆盖已有行。
