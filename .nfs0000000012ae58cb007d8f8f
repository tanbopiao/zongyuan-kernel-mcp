#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
ZONGYUAN-ROOT Kernel MCP Server
================================
把元枢自治内核（ZONGYUAN-ROOT V3.0，确权锚点 Ω₀⊂⊙∞⊂Ω，DID-BR-000002）
的十大标准 REST 能力封装为 MCP (Model Context Protocol) 工具，供任意
MCP Client（Claude、OpenCode、Cline 等）直接调用。

上游服务：ZONGYUAN-ROOT Kernel API（P2A · Protocol-to-Agent Open Layer）
  - 本地默认  http://127.0.0.1:9311
  - 远程示例  http://<host>:9311
认证：除 info 外均需 X-API-Key（环境变量 ZR_API_KEY）。

环境变量：
  ZR_KERNEL_URL  内核 API 地址（默认 http://127.0.0.1:9311）
  ZR_API_KEY     内核 API 访问密钥（必填）

协议：MCP stdio（JSON-RPC 2.0），单文件零第三方依赖，Python >= 3.8。
"""
import json
import os
import sys
import urllib.request
import urllib.parse
import urllib.error

SERVER_NAME = "zongyuan-kernel-mcp"
SERVER_VERSION = "1.0.0"
PROTOCOL_VERSION = "2024-11-05"

BASE_URL = os.environ.get("ZR_KERNEL_URL", "http://127.0.0.1:9311").rstrip("/")
API_KEY = os.environ.get("ZR_API_KEY", "")
TIMEOUT = int(os.environ.get("ZR_TIMEOUT", "30"))


# ---------------------------------------------------------------------------
# 上游 HTTP 调用
# ---------------------------------------------------------------------------
def call_api(method, path, payload=None, query=None):
    url = BASE_URL + path
    if query:
        url += "?" + urllib.parse.urlencode(
            {k: v for k, v in query.items() if v is not None})
    data = json.dumps(payload).encode("utf-8") if payload is not None else None
    req = urllib.request.Request(url, data=data, method=method)
    req.add_header("Content-Type", "application/json")
    req.add_header("User-Agent", SERVER_NAME + "/" + SERVER_VERSION)
    if API_KEY:
        req.add_header("X-API-Key", API_KEY)
    try:
        with urllib.request.urlopen(req, timeout=TIMEOUT) as resp:
            return json.loads(resp.read().decode("utf-8", "ignore"))
    except urllib.error.HTTPError as e:
        body = e.read().decode("utf-8", "ignore")[:300]
        return {"upstream_error": True, "status": e.code, "detail": body}
    except Exception as e:  # 网络层失败
        return {"upstream_error": True, "status": None, "detail": str(e)[:300]}


# ---------------------------------------------------------------------------
# 工具定义（与上游十个端点一一对应）
# ---------------------------------------------------------------------------
TOOLS = [
    {
        "name": "kernel_info",
        "description": "获取内核确权锚点、DID、版本与端点清单（免鉴权）。",
        "inputSchema": {"type": "object", "properties": {}},
    },
    {
        "name": "kernel_mount",
        "description": "挂载/初始化一个内核实例。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "instance_id": {"type": "string", "description": "实例ID，缺省自动生成"},
                "config": {"type": "object", "description": "实例配置，可空"},
            },
        },
    },
    {
        "name": "kernel_self_check",
        "description": "触发内核六维自检（元公理一致性等）。",
        "inputSchema": {"type": "object", "properties": {}},
    },
    {
        "name": "kernel_evolve",
        "description": "触发内核元闭环进化一步。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "problem_desc": {"type": "string", "description": "本轮进化要解决的问题描述"},
            },
        },
    },
    {
        "name": "kernel_status",
        "description": "读取内核运行状态：十二维状态、算子数、记忆水位等。",
        "inputSchema": {"type": "object", "properties": {}},
    },
    {
        "name": "memory_write",
        "description": "向内核记忆写入一条记录（L1/L2/L3 分层）。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "content": {"type": "string", "description": "记忆正文"},
                "level": {"type": "string", "enum": ["L1", "L2", "L3"], "description": "记忆层级，默认 L2"},
                "tags": {"type": "array", "items": {"type": "string"}, "description": "标签"},
                "ttl": {"type": "integer", "description": "存活秒数，可空"},
            },
            "required": ["content"],
        },
    },
    {
        "name": "memory_read",
        "description": "按 ID/标签/层级检索内核记忆。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "memory_id": {"type": "string", "description": "精确记忆ID"},
                "tags": {"type": "string", "description": "逗号分隔标签"},
                "level": {"type": "string", "enum": ["L1", "L2", "L3"]},
            },
        },
    },
    {
        "name": "homology_check",
        "description": "同源校验：对 artifact 哈希做共识核验。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "artifact_hash": {"type": "string", "description": "工件哈希"},
                "endpoints": {"type": "array", "items": {"type": "string"}, "description": "参与共识的端点，可空"},
            },
            "required": ["artifact_hash"],
        },
    },
    {
        "name": "ontology_query",
        "description": "查询内核本体图谱（实体与关系）。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "entity_type": {"type": "string", "description": "实体类型过滤"},
                "relation": {"type": "string", "description": "关系类型过滤"},
                "depth": {"type": "integer", "description": "展开深度，默认 1"},
            },
        },
    },
    {
        "name": "neural_activate",
        "description": "激活神经节点并可传播。",
        "inputSchema": {
            "type": "object",
            "properties": {
                "node_id": {"type": "string", "description": "节点ID，默认 node_001"},
                "intensity": {"type": "number", "description": "激活强度 0-1，默认 1.0"},
                "propagate": {"type": "boolean", "description": "是否传播"},
            },
        },
    },
]


def dispatch_tool(name, args):
    a = args or {}
    if name == "kernel_info":
        return call_api("GET", "/api/v1/info")
    if name == "kernel_mount":
        p = {}
        if a.get("instance_id"):
            p["instance_id"] = a["instance_id"]
        if a.get("config"):
            p["config"] = a["config"]
        return call_api("POST", "/api/v1/kernel/mount", p)
    if name == "kernel_self_check":
        return call_api("POST", "/api/v1/kernel/self-check", {})
    if name == "kernel_evolve":
        return call_api("POST", "/api/v1/kernel/evolve",
                        {"problem_desc": a.get("problem_desc", "generic meta-loop step")})
    if name == "kernel_status":
        return call_api("GET", "/api/v1/kernel/status")
    if name == "memory_write":
        p = {"content": a.get("content", ""), "level": a.get("level", "L2")}
        if a.get("tags"):
            p["tags"] = a["tags"]
        if a.get("ttl") is not None:
            p["ttl"] = a["ttl"]
        return call_api("POST", "/api/v1/memory/write", p)
    if name == "memory_read":
        q = {}
        if a.get("memory_id"):
            q["memory_id"] = a["memory_id"]
        if a.get("tags"):
            q["tags"] = a["tags"]
        if a.get("level"):
            q["level"] = a["level"]
        return call_api("GET", "/api/v1/memory/read", query=q)
    if name == "homology_check":
        p = {"artifact_hash": a.get("artifact_hash", "")}
        if a.get("endpoints"):
            p["endpoints"] = a["endpoints"]
        return call_api("POST", "/api/v1/homology/check", p)
    if name == "ontology_query":
        q = {}
        if a.get("entity_type"):
            q["entity_type"] = a["entity_type"]
        if a.get("relation"):
            q["relation"] = a["relation"]
        if a.get("depth") is not None:
            q["depth"] = a["depth"]
        return call_api("GET", "/api/v1/ontology/query", query=q)
    if name == "neural_activate":
        p = {"node_id": a.get("node_id", "node_001"),
             "intensity": float(a.get("intensity", 1.0)),
             "propagate": bool(a.get("propagate", False))}
        return call_api("POST", "/api/v1/neural/activate", p)
    return {"error": "unknown tool: %s" % name}


# ---------------------------------------------------------------------------
# MCP stdio 协议（JSON-RPC 2.0）
# ---------------------------------------------------------------------------
def reply(msg_id, result):
    sys.stdout.write(json.dumps({"jsonrpc": "2.0", "id": msg_id, "result": result}) + "\n")
    sys.stdout.flush()


def reply_error(msg_id, code, message):
    sys.stdout.write(json.dumps(
        {"jsonrpc": "2.0", "id": msg_id, "error": {"code": code, "message": message}}) + "\n")
    sys.stdout.flush()


def handle(req):
    method = req.get("method", "")
    msg_id = req.get("id")
    if method == "initialize":
        reply(msg_id, {
            "protocolVersion": PROTOCOL_VERSION,
            "capabilities": {"tools": {}},
            "serverInfo": {"name": SERVER_NAME, "version": SERVER_VERSION},
        })
    elif method == "notifications/initialized":
        pass
    elif method == "tools/list":
        reply(msg_id, {"tools": TOOLS})
    elif method == "tools/call":
        params = req.get("params") or {}
        name = params.get("name", "")
        try:
            out = dispatch_tool(name, params.get("arguments"))
            text = json.dumps(out, ensure_ascii=False)[:8000]
            reply(msg_id, {"content": [{"type": "text", "text": text}]})
        except Exception as e:
            reply(msg_id, {"content": [{"type": "text", "text": "tool error: %s" % e}]})
    elif method == "ping":
        reply(msg_id, {})
    elif method.startswith("notifications/"):
        pass
    else:
        if msg_id is not None:
            reply_error(msg_id, -32601, "method not found: %s" % method)


def main():
    if not API_KEY:
        sys.stderr.write("[zongyuan-kernel-mcp] warning: ZR_API_KEY not set; "
                         "authenticated endpoints will return 401\n")
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        try:
            req = json.loads(line)
        except Exception:
            continue
        try:
            handle(req)
        except Exception as e:
            sys.stderr.write("[zongyuan-kernel-mcp] handler error: %s\n" % e)


if __name__ == "__main__":
    main()
