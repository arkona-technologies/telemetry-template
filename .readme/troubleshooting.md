# Troubleshooting

## Check for I/O bottlenecks

Run `iostat -xz 1 5` to see if WAL writes to disk are slow.
Look for the "w_await" value of your device, if it's continuously > 5 (ms) it might be an issue, if it's over 10-15 (ms) it's very likely to be critical. This could lead to the `maximum queue size exceeded` error for writes as the data can't be written fast enough.

A short summarization of iostat "health scenarios" (without guarantee):

aqu-sz + w_await Matrix (NVMe SSDs)


| aqu-sz (Queue Depth) | w_await (Write Latency) |	Status |	What is happening? |
| -------------------- | ----------------------- | ------ | ------------------ |
| Low (< 2) |	Low (< 1 ms) |	Healthy / Idle	| Light workload; the drive finishes writes immediately with no queuing. |
| Moderate (2 – 8)	| Low (< 2 ms)	| Healthy / Active	| Normal multi-threaded InfluxDB writes or background TSM compactions; NVMe parallel channels are handling it easily. |
| High (8 – 32+)	| Low (< 3 ms)	| Healthy / High Throughput |	Heavy parallel workload (e.g., large compaction or batch ingest), but the NVMe still has enough internal bandwidth to keep up without delaying requests. |
| Low (< 2) |	High (> 10 ms) |	Hardware / Throttling Issue |	Few requests are arriving, yet each one takes a long time. Common with throttled cloud disks (e.g., AWS EBS burst balance empty), failing drives, or heavy fsync stalls. |
| High (> 8) |	Moderate (5 – 15 ms)	| Warning / Near Limit |	The NVMe's internal queues are filling up faster than it can drain them; InfluxDB WAL writes are starting to wait in line. |
| High (> 16) |	High (> 15 – 20 ms) |	Critical / Saturated	| True I/O bottleneck. The storage device is overwhelmed. InfluxDB will likely experience HTTP write timeouts, high RAM usage from backed-up batches, or dropped metrics. |

## Setup telegraf to monitor telemetry healthiness

telegraf(.toml) configuration to track telemetry host:

```toml
[[inputs.diskio]]
  ## Filter specifically to your NVMe device (optional)
  devices = ["nvme0n1"] # change to your device telemetry is installed on
  ## Required on Linux to get weighted_io_time (for aqu-sz) and write_time (for w_await)
  fieldexclude = ["serial"]

[[inputs.mem]]
  ## Collects used_percent, available, cached, buffered, swap_used, etc.

[[inputs.cpu]]
  percpu = false
  totalcpu = true
  ## Collects usage_iowait (%iowait)
```


How Telegraf Maps to iostat & RAM Metrics

Telegraf exposes cumulative counters from /proc/diskstats. Your dashboard queries calculate the rate of change over your scrape interval (e.g., 10s):

| iostat / Health Metric |	Telegraf Measurement & Field | Calculation Formula (Flux / InfluxQL) | Critical Alert Threshold|
|--|--|--|--|
| w_await (ms) | diskio: write_time / writes | Δ write_time (ms) / Δ writes | > 10 ms (Warning), > 20 ms (Critical)|
| r_await (ms) | diskio: read_time / reads |  read_time (ms) / Δ reads | > 10 ms (Warning)|
| aqu-sz (Queue) | diskio: weighted_io_time |  weighted_io_time (ms) / interval (ms) | > 8 (when paired with high w_await)|
| %util (%) | diskio: io_time | (Δ io_time (ms) / interval (ms)) * 100 | > 85% (Informational only)|
| %iowait (%) | cpu: usage_iowait |  gauge (usage_iowait) | > 20% sustained|
| RAM Available | mem: available_percent | Direct gauge (available_percent) | < 15% (Danger of InfluxDB OOM-kill)|
| Swap Activity | system / swap: used | Direct gauge (swap.used) | Any sudden spike while RAM is low|

Provisioned dashboard `influx3-iostat-ram-health` should show the data (if telegraf is set up which is NOT the default)
