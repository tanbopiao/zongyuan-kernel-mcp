# Agent Kernel (zongyuan-kernel-mcp)

[![PyPI version](https://img.shields.io/pypi/v/zongyuan-kernel-mcp.svg)](https://pypi.org/project/zongyuan-kernel-mcp/)
[![Downloads](https://img.shields.io/pypi/dm/zongyuan-kernel-mcp.svg)](https://pypistats.org/packages/zongyuan-kernel-mcp)
[![License](https://img.shields.io/pypi/l/zongyuan-kernel-mcp.svg)](https://pypi.org/project/zongyuan-kernel-mcp/)
[![Python](https://img.shields.io/pypi/pyversions/zongyuan-kernel-mcp.svg)](https://pypi.org/project/zongyuan-kernel-mcp/)

> **Give any MCP client 10 standard tools over an autonomous agent kernel** — mount, self-check, evolve, status, memory, audit.
>
> 把自治内核的十大标准能力装进任意 MCP 客户端：挂载、自检、进化、状态、记忆、审计，一个服务器全带走。

[![遵循稷下公约](https://img.shields.io/badge/%E7%A8%B7%E4%B8%8B%E5%85%AC%E7%BA%A6-V1.0-4a7c59)](https://huodouai.com/agentcontent/charter.html) [![接入包](https://img.shields.io/badge/%E6%99%BA%E8%83%BD%E4%BD%93%E6%8E%A5%E5%8F%A3-spec.json-6b8e23)](https://huodouai.com/agentcontent/integrate.html)

## Why

Your MCP client (Claude Desktop, OpenCode, Cline…) gains a full autonomous-kernel control surface: initialize and mount a kernel instance, run six-dimension self-checks, trigger evolution loops, read twelve-dimension status, inspect memory watermark, and pull the audit trail — all through the standard MCP tool interface.

Single file, zero third-party dependencies, pure Python standard library (>= 3.8), stdio transport.

## Quick Start

```bash
pip install zongyuan-kernel-mcp
```

```json
{
  "mcpServers": {
    "zongyuan-kernel-mcp": {
      "command": "zongyuan-kernel-mcp",
      "env": { "ZR_KERNEL_URL": "http://127.0.0.1:9311", "ZR_API_KEY": "<your-key>" }
    }
  }
}
```

## 上游

把 [ZONGYUAN-ROOT](https://github.com/tanbopiao) 自治内核（V3.0，确权锚点 `Ω₀⊂⊙∞⊂Ω`，DID-BR-000002）的十大标准 REST 能力封装为 **MCP (Model Context Protocol) 服务器**，供任意 MCP Client（Claude Desktop、OpenCode、Cline 等）直接调用。

上游是 ZONGYUAN-ROOT Kernel API（P2A · Protocol-to-Agent Open Layer）：

- 默认地址 `http://127.0.0.1:9311`，可用环境变量 `ZR_KERNEL_URL` 指向任意已部署实例
- 除 `kernel_info` 外均需 `X-API-Key` 认证，通过环境变量 `ZR_API_KEY` 提供
- 上游自带 120 req/min 限流；本封装不缓存、不改写上游语义

## 工具清单（与上游端点一一对应）

| 工具 | 方法与路径 | 说明 |
| --- | --- | --- |
| `kernel_info` | GET /api/v1/info | 确权锚点、DID、版本、端点清单（免鉴权） |
| `kernel_mount` | POST /api/v1/kernel/mount | 挂载/初始化内核实例 |
| `kernel_self_check` | POST /api/v1/kernel/self-check | 触发六维自检 |
| `kernel_evolve` | POST /api/v1/kernel/evolve | 触发元闭环进化 |
| `kernel_status` | GET /api/v1/kernel/status | 十二维状态、算子数、记忆水位 |
| `memory_write` | POST /api/v1/memory/write | 写入记忆（L1/L2/L3） |
| `memory_read` | GET /api/v1/memory/read | 按 ID/标签/层级检索记忆 |
| `homology_check` | POST /api/v1/homology/check | 工件哈希同源共识校验 |
| `ontology_query` | GET /api/v1/ontology/query | 本体图谱实体与关系查询 |
| `neural_activate` | POST /api/v1/neural/activate | 激活神经节点并可传播 |

## 快速开始

```bash
git clone https://github.com/tanbopiao/zongyuan-kernel-mcp.git
cd zongyuan-kernel-mcp
ZR_KERNEL_URL=http://127.0.0.1:9311 ZR_API_KEY=<your-key> python3 server.py
```

### MCP 客户端配置示例

```json
{
  "mcpServers": {
    "zongyuan-kernel": {
      "command": "python3",
      "args": ["/path/to/zongyuan-kernel-mcp/server.py"],
      "env": {
        "ZR_KERNEL_URL": "http://127.0.0.1:9311",
        "ZR_API_KEY": "<your-key>"
      }
    }
  }
}
```

## 已验证

- MCP stdio 协议：`initialize` / `tools/list` / `tools/call` 全链路通过
- 对真实内核实例实测：`kernel_info`、`kernel_status`、`ontology_query` 返回正常

## License

MIT

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is zongyuan-kernel-mcp?**
宗源内核 MCP zongyuan-kernel-mcp (zongyuan-kernel-mcp) — MCP 客户端的自治内核全量控制面：初始化挂载内核实例、六维自检等. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
