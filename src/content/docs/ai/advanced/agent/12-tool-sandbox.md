---
title: 工具执行沙箱：把 Agent 的手关进笼子
description: 容器加固、gVisor 用户态内核、Firecracker microVM 与出口换密钥——隔离边界画在哪层、各付什么代价
level: advanced
---

权限闸门（basic 第三篇）回答的是「这一步**该不该**做」；沙箱回答的是另一
个问题：**这一步真做了，最坏能伤到哪**。两者不能互相替代——模型可以被
说服、审批可以被绕过、外部文档里可能埋着注入指令（护栏篇），只要工具
进程和宿主共享同一个内核、同一份环境变量、同一条网络出口，
前面所有判断都只值一次误操作的代价。

## 核心一句话

沙箱的强度不由「用了容器」决定，由**攻击者要同时利用几层**决定：
共享内核 → 用户态内核 → 硬件虚拟化，三档的量级完全不同。

## 一、三档边界，一句官方判词

Linux 原语路线（namespace + cgroup + seccomp-bpf + AppArmor）的问题，
gVisor 安全模型页写得直白：*"the workload is only one system call away
from host compromise"*；而虚拟机才是 *"strong security boundary /
gold standard"*。三档排布：

| 档位 | 代表 | 内核 | 逃逸要利用 | 典型代价 |
| --- | --- | --- | --- | --- |
| 共享内核容器 | Docker / runc | 宿主内核 | 一次内核 syscall 漏洞 | 几乎为零 |
| 用户态内核 | **gVisor** | Sentry 自己实现 | 同时打穿 Sentry **和**宿主内核 | per-syscall 开销 + 兼容性 |
| 硬件虚拟化 | **Firecracker** / Kata | 每实例专属内核 | 打穿 VMM（hypervisor） | 冷启动与编排复杂度 |

## 二、gVisor：换掉内核实现，而不是过滤 syscall

官方定义先划清身份：gVisor 是 **"an application kernel, not a virtual
machine hypervisor or a system call filter"**——用内存安全的 Go 重写
Linux 的系统调用接口、内存管理、文件系统、网络栈与进程/信号/namespace。
最关键的一条原则是 **"gVisor never passes through any system call to
the host"**：沙箱里 `getpid` 由 Sentry 自己的 PID 表回答，宿主上 `top`
看不到这些进程；逃逸需要同时利用 Sentry 与宿主内核，而这两块代码不共享。
seccomp / namespace / AppArmor 在它里面只是 **defense-in-depth 的第二层**。

落地是标准 OCI runtime：`runsc`。containerd 配 `runtime_type =
"io.containerd.runsc.v1"`，`/etc/containerd/runsc.toml` 的
`[runsc_config]` 透传参数；K8s 侧用 `RuntimeClass`，配合
`pod_annotations = ["dev.gvisor.*"]`，改完 `systemctl restart containerd`。

代价必须提前知道（都来自官方兼容性页）：

- **"gVisor does not presently implement every system call, `/proc`
  file, or `/sys` file"**——冷门依赖会 EPERM/ENOSYS，跑不通不一定是配置错；
- **沙箱内的 cgroup 只做 accounting、不做 limit 强制**，限额要打在宿主
  cgroup 上限制整个 sandbox；
- `io_uring` 默认关闭、沙箱内不能用 KVM、`iptables` 只部分支持、
  块设备上的 `fat32/ext3/ext4` 文件系统不支持；
- 官方明确三类**不防护**：沙箱之上组件被利用（如绕过 runsc 直接打
  containerd）、**硬件侧信道**（"gVisor does not presently protect
  against hardware side channels"，所以**不同客户的负载要跑在不同
  sandbox**）、沙箱内应用自身被攻破。

还有一句该贴在评审单上：**"A sandbox is not a substitute for a secure
architecture."** 顺手记下官方文档里的坑：`runsc do` 作为便捷调试入口，
**默认把整个宿主文件系统只读挂进去**——别拿它当生产隔离。

## 三、Firecracker：给多租户造的极简 VMM

定位是把 VM 的隔离和容器的效率合起来：*"combine the security and
workload isolation properties of traditional VMs with the speed, agility
and resource efficiency enabled by containers"*，README 自述为
AWS Lambda / Fargate 那类多租户负载而开发。官方 SPECIFICATION 给了有
测试背书的数字：`InstanceStart` 到 guest `/sbin/init` **≤ 125 ms**、
每个 microVM 内存开销 **≤ 5 MiB**（1 vCPU/128 MiB 规格）、创建速率
5 microVMs/host core/second（36 核约 180/s）、vCPU 上限 64。

隔离来自**设备模型极简**：只有 VirtIO Net/Block/Vsock、串口与少量
i8042；生产环境 **"should be started only via the `jailer` binary"**；
自动装载 seccomp filter；带宽与 IOPS 用 token-bucket rate limiter 限住。

它**不提供**的部分最容易踩：

- **不是容器运行时**，编排、镜像、网络模型要自己接（官方预期客户自行
  处理 on-host networking）；
- **"Firecracker does not perform any network traffic filtering"**——
  出站流量一律视为不可信，过滤必须做在宿主；
- 快照文件 *"must be protected like any other privileged input"*。

**Kata Containers** 站在中间：口号 *"The speed of containers, the
security of VMs"*，跑专属内核的轻量 VM，支持 OCI 格式与 K8s CRI，
hypervisor 可选 **QEMU / Cloud-Hypervisor / Firecracker**。与裸
Firecracker 的差别就是这层容器生态兼容层——**Firecracker 只是 VMM**。

## 四、裸 Docker 能加固到什么程度

没有条件上 microVM 时，下面这组是文档确认存在且常用的最小集。
关键是认清**每条各挡住什么**：

| 参数 | 挡住的现实场景 |
| --- | --- |
| `--network none` | Agent 把仓库内容 curl 出去、装依赖时的任意下载 |
| `--read-only` + `--tmpfs /run:rw,noexec,nosuid,size=65536k` | 改自己的 rootfs 做持久化后门 |
| `--cap-drop=ALL` | 挂载设备、改路由、加载内核模块 |
| `--security-opt no-new-privileges=true` | `su` / `sudo` 提权（子进程无法再获特权） |
| `--security-opt seccomp=profile.json` | 默认 profile 即 allowlist，屏蔽 `mount`/`reboot`/`kexec_load`/`ptrace`/`io_uring_*` 等约 44 个调用（官方不建议直接改默认） |
| `--memory` / `--cpus` / `--pids-limit` | 一条 `while true` 把宿主吃死；`--pids-limit=-1` 才是无限 |
| `--user` / `--shm-size` / `--init` | 以宿主用户身份跑、共享内存失控、僵尸进程堆积 |

两条反向警告同样来自官方文档：`--privileged` 下的进程 *"is not a
securely sandboxed process"*，可以拿到宿主 root shell；
**挂载 Docker socket 等于把宿主 daemon 交出去**，与不加隔离无异。
另外 seccomp 的参数过滤不覆盖 `socketcall(2)`（32 位程序路径），
namespace + cgroup 也**完全不解决密钥外带**——这正是下一节的内容。

## 五、密钥：不要把 provider key 送进沙箱

Agent 沙箱最独特的泄露面不是文件，是**环境变量里的模型厂商 Key**。
三家托管平台和 Claude Code 官方文档指向同一个设计——**占位符 + 出口替换**：

- **Daytona**：官方原话 *"A secret never enters the sandbox in plaintext"*。
  沙箱内只放 `dtn_secret_<random_string>`，代理仅对 HTTPS 的**请求头**、
  且命中 `hosts` 白名单时才替换成真值；不改写 body/query、不支持明文
  HTTP，并且做 **response scrubbing** 把回显里的真值换回占位符；
- **E2B**：secrets API 返回 `randomizedPlaceholder`，官方说明它
  "keeps secret values out of responses, logs, spans and errors"，
  真值由编排器 **at sandbox egress** 注入；工作负载身份走 `iam.tokens`，
  "The API mints no credential and delivers nothing into the sandbox"；
- **Modal**：`secrets=[modal.Secret.from_dict(...)]`，并提供
  `include_oidc_identity_token=True` 注 `MODAL_IDENTITY_TOKEN`——
  给短时身份而不是长期 Key；
- **Claude Code**：官方沙箱文档承认继承风险（env 一栏直言
  "Inherited from Claude Code, **including any secrets in its
  environment**"），对策是默认 reads 屏蔽 `~/.ssh`、`~/.aws`、
  `~/.config/gcloud` 等凭据位置，`sandbox.credentials.envVars` 可选
  `mode:"deny"`（每次命令前 unset）或 `mode:"mask"`（沙箱只见 per-session
  sentinel，由 sandbox proxy 在 TLS 终止后按 `injectHosts` 注入真值），
  网络默认不通、全部走本机 proxy 与 `network.allowedDomains`。

抄这三条就够：**沙箱内只见占位符、真值只在出口注入、回显要反向洗回去**。
只做到「不把 Key 打印出来」是不够的——模型完全可以把
`os.environ` 内容写进文件再被工具输出。

## 六、托管沙箱：Agent 场景的现实选项

| 平台 | 官方口径的实现 | 生命周期 |
| --- | --- | --- |
| **E2B** | 数据面 "built on **Firecracker microVMs**"，每沙箱一个 microVM；不冷启动而是 "resume pre-booted snapshots"（userfaultfd 惰性分页 + CoW overlay rootfs），VM 内跑 `envd` | `timeoutMs`（JS）/ `timeout`（Python，秒）、`set_timeout`、`lifecycle: {onTimeout:'kill'}`；连续上限 **24h（Pro）/ 1h（Hobby）**，pause/resume 重置窗口 |
| **Modal** | Sandbox "running as **gVisor containers or hardware-virtualized microVMs**" | 默认最长生命周期 **5 分钟**，`timeout` 可到 **24 小时**，另有 `idle_timeout` 与 readiness probe；`sb.terminate()` 发 SIGKILL（returncode 137） |
| **Daytona** | Container 类 = 专属 namespace + 资源硬限；VM 类 = *"Full virtual machine with its own kernel"*（支持 pause/resume、fork、热快照）。是否基于 Firecracker 无官方声明 | 默认 sandbox 间互相不可见（不共享文件系统/内存/网络）；出站靠 `network_block_all` / `network_allow_list` / `domain_allow_list` 加出站代理 |

选型看三件事：**每沙箱的隔离粒度（会话级还是用户级）、超时与暂停模型
（Agent 的任务时长方差极大）、出口能不能按域名白名单收紧**。

## 七、浏览器也要算工具执行

视觉 Agent（计算机使用篇）驱动浏览器时，隔离靠 Chromium 自己的
Site Isolation——官方目标是 *"sandboxed renderer processes as a security
boundary between web sites, even in the presence of vulnerabilities in
the renderer process"*（桌面 Chrome 67 起默认开启），但同一份文档明确
它**不缓解 XSS / CSRF / clickjacking**。所以别自己拆脚手架：Puppeteer
官方文档对 `--no-sandbox` 的措辞是「只有在你 **absolutely trust** 打开的
内容时才用」，并 caution *"Running without a sandbox is strongly
discouraged"*；官方给的容器方案是加一个非 root 用户，
而不是关掉沙箱。

## 高频追问速答

- **本地开发要不要上 microVM？** 个人机上的第一层其实是
  worktree/临时目录 + 出口白名单；microVM 的必要性随**多租户**出现
  （对照 Agent 服务化篇的执行隔离线）。
- **gVisor 会拖慢多少？** 官方口径是 per-syscall 开销与结构成本，
  不是固定百分比——IO/系统调用密集的负载掉得多，纯算力密集影响小。
- **有了沙箱还要权限闸门吗？** 要。沙箱管半径，闸门管意图；
  「不许删生产库」这件事永远不会由 seccomp 来表达。
- **审批卡片上写的「将要发生什么」能信吗？** 不能直接信模型自述。那一栏要由
  执行器实测（干跑 / 预览 diff）生成，外部内容不占结论位——这条注入落点见
  [人在环路审批流](/ai/advanced/agent/24-human-in-the-loop/)。

## 小结

- 三档边界按「要同时打穿几层」分级：共享内核 → gVisor（syscall 不透传
  宿主）→ Firecracker/Kata（专属内核）。
- 每档都有官方划出的**不防护**清单：gVisor 不防侧信道与上层组件漏洞，
  Firecracker 不做网络过滤，`--privileged` 与挂 docker socket 等于没隔离。
- 密钥的正确形状是**占位符进沙箱、真值在出口按域名注入、回显反向脱敏**。
- 沙箱是半径，不是意图——它不替你判断「这一步该不该做」。
