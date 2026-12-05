# strata-iq3s-config

Strata 引擎跑 **Qwen3.8-Flash-Next-IQ3_S**（GSQ-RCO IQ3_S 量化、Q8 engram/PLE、DFlash2 草稿、ESP 控制向量）的完整配置快照。
公开仓库；**api_key 已替换为 `REDACTED`**，其余字段原样。

## 引擎

- 组件: `strata-engine` 0.1.73 + control 0.1.74.4（带 ESP control vector）
- 服务: 用户级 systemd `iq3s-q8.service`，监听 8080，`systemctl --user start iq3s-q8.service`
- 模型 id: `Qwen3.8-Flash-Next-IQ3_S`（strict_model，别名已删）
- ESP（experimental_speed_projection，拒绝向量投影，layer range 4-44）开关落在
  `settings/*.shared-settings.json`：true=抑制拒绝更配合，false=原声。服务级、落盘、重启粘回。

## 硬件环境

- GPU: Tesla V100 SXM2 16 GB (SM70, CUDA 12)
- 内存: 94.1 GiB DDR3L ECC REG（双阵列拓扑，非三通道）
- 磁盘权重 + 内存映射加载；显存常驻 KV 见配置 `--kv-resident`

## 配置要点（profiles/iq3s-current.json）

- `--max-context 524288` + `--rope-scaling yarn` + `--rope-scale 2`（512K 窗口）
- `--kv int8`、`--kv-resident 32768`
- `--draft dflash2` + `--draft-conf 0.8` + `--spec 6` + `--draft-fallback none` + `--mtp-draft-vocab`
- `--control-vector-scaled <ESP gguf>:1.0` + `--cvec-mode project` + `--cvec-dir per-layer`（ESP 向量常驻显存，逐请求按开关跳过投影）
- `--ple-io direct`、`--expert-cache auto`、`--vram-reserve-mib 1280`
- 权重 78.1 GiB（IQ3_S 两分片），加载靠内存映射

## 性能（历史实测，非今日复测）

- 2026-11-25：换 DFlash2（conf 0.8）当天长段 **47~49 tok/s**，投机接受率 **60%**
- 2026-11-27：dflash2 开启下实测 **68 tok/s**
- 2026-12-06 未复测（复测要切服务、2~3 分钟真空期）；需要的话可补一轮同条件实测。
- 注：以上为不同日期的历史实测，草稿与置信线相同、负载条件不同，横向比较仅供参考。

## 脱敏说明

- `api_key` → `REDACTED`
- 其余路径/参数原样保留；`allowed_hosts` 里的主机名与内网地址不含凭据，保留。
