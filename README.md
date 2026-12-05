# strata-iq3s-config

Strata 引擎跑 **Qwen3.8-Flash-Next-IQ3_S**（GSQ-RCO IQ3_S 量化、Q8 engram/PLE、DFlash2 草稿、ESP 控制向量）的完整配置快照。
公开仓库；**api_key 已替换为 `REDACTED`**，其余字段原样。

## 引擎

- 组件: `strata-engine` 0.1.73 + control 0.1.74.4（带 ESP control vector）
- 服务: 用户级 systemd `iq3s-q8.service`，监听 8080，`systemctl --user start iq3s-q8.service`
- 模型 id: `Qwen3.8-Flash-Next-IQ3_S`（strict_model，别名已删）
- ESP（experimental_speed_projection，拒绝向量投影，layer range 4-44）开关落在
  `settings/*.shared-settings.json`：true=抑制拒绝更配合，false=原声。服务级、落盘、重启粘回。

## 硬件环境（2026-12-06 实读）

- CPU: Intel Xeon E5-2686 v4 @ 2.30GHz，36 线程；主板 HUANANZHI
- 内存: 128 GB 物理（4 × 32 GB DDR3 ECC REG 1866 MT/s，配置电压 1.2V，A1/B1/C1/D1 四槽全插）；MemTotal 读 125.6 GiB，差额是内核预留
- GPU: Tesla V100-SXM2-16GB（SM70 / Volta），驱动 580.178.04，CUDA 12
- 显存分配: `--vram-reserve-mib 1280`；KV int8 常驻 32768 token（见配置）
- 权重 78.1 GiB 经内存映射加载（磁盘型号与挂载按老大要求不写）

## 配置要点（profiles/iq3s-current.json）

- `--max-context 524288` + `--rope-scaling yarn` + `--rope-scale 2`（512K 窗口）
- `--kv int8`、`--kv-resident 32768`
- `--draft dflash2` + `--draft-conf 0.8` + `--spec 6` + `--draft-fallback none` + `--mtp-draft-vocab`
- `--control-vector-scaled <ESP gguf>:1.0` + `--cvec-mode project` + `--cvec-dir per-layer`（ESP 向量常驻显存，逐请求按开关跳过投影）
- `--ple-io direct`、`--expert-cache auto`、`--vram-reserve-mib 1280`
- 权重 78.1 GiB（IQ3_S 两分片），加载靠内存映射

## 性能（引擎日志实测记录）

引擎自报（`strata serve:` 行，当前配置最后一次运行 2026-12-05 13:4x，约 309k token 上下文）：

- decode **43.2 ~ 59.7 tok/s**（单请求生成 21~404 token 不等）
- 投机接受率 **67% ~ 84%**（drafts accepted 268/318、39/58、94/118、10/13）
- prefill **65.9 ~ 405.3 tok/s** —— 前缀缓存命中时极快（309k 里 30.9 万是 reused），冷读时低
- 历史对照：2026-11-25 换 DFlash2 当天长段 47~49 tok/s、接受率 60%；2026-11-27 dflash2 开启 68 tok/s
- 2026-12-06 未单独复测（复测要切服务、2~3 分钟真空期）；以上日志数为当前配置下的真实记录。

## 脱敏说明

- `api_key` → `REDACTED`
- 其余路径/参数原样保留；`allowed_hosts` 里的主机名与内网地址不含凭据，保留。
