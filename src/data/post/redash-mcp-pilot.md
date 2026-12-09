---
publishDate: 2026-12-09T00:00:00Z
title: 'Redash MCP Pilot：让 AI Agent 把一条 SQL 变成可筛选的看板'
excerpt: 'Redash MCP Pilot 为 Redash 提供 40 个 MCP 工具。本文用一张每日注册趋势图串起 SQL 试跑、图表创建和看板参数映射，并介绍如何验证查询结果与筛选效果。'
category: 'tech'
tags: ['redash-mcp-pilot', 'mcp', 'redash', 'ai-agent', 'bi', 'sql', 'open-source']
author: 'iFLYTEK Open Source Team'
---

“周会前，给增长看板补一张每日注册趋势图，沿用现有的起止日期筛选。”

这项需求从一条 SQL 开始。写完 SQL，还要用选定日期跑出结果，把日期和注册数映射到折线图坐标轴，再让图表跟着看板的日期控件刷新。查数、配图和接筛选器，原本要在 Redash 的几个页面之间来回切换。

科大讯飞开源的 **Redash MCP Pilot** 把这些操作封装成 AI Agent 可调用的工具。它基于 MCP Python SDK，通过 Streamable HTTP 提供 40 个工具，覆盖数据源、查询、执行、可视化、看板及个人工作区。下面用增长看板的示例，走一遍从试跑到验收的流程。

## 从试跑 SQL 到挂上趋势图

### 先核对数据，再保存查询

先用 `list_data_sources` 和 `get_schema` 找到数据源及表结构，确认注册日期列的类型和注册数的统计口径。临时探查可以用 `execute_sql`，从小范围的 `SELECT` 开始，先看返回列和样例行。

确认 SQL 后，用 `create_query` 保存查询，再用 `set_query_parameters` 定义 `start_date` 和 `end_date` 两个日期参数。随后用 `execute_query` 传入一组日期重跑，核对返回的日期范围、列名和样例值。需要检查更多行时，用返回的 `query_result_id` 调 `get_query_result`，通过 `offset` 和 `max_rows` 分页读取此次结果。

### 把查询结果变成看板控件

查询跑通后，用 `create_visualization` 创建折线图，把日期列映射到横轴、注册数列映射到纵轴。用 `list_dashboards` 找到目标看板，再调用 `add_widget` 添加图表。传入 `param_names="start_date,end_date"`，把两个同名查询参数映射为看板级筛选项。若要在测试看板先演练，可以用 `create_dashboard` 创建空看板，再添加组件。

最后用 `get_dashboard(compact=True)` 回读组件位置和参数映射，再打开 Redash 页面切换一组日期，检查曲线是否随筛选刷新。查询执行、图表配置回读和页面渲染分别验证不同的环节。

### 给旧图表加筛选时，保留已有配置

假设现有查询还有一个渠道筛选，这次只要补起止日期。`set_query_parameters` 默认按参数名合并，新参数追加，同名参数更新，未提到的渠道参数继续保留。需要整体替换时，先提交 `merge=False` 查看 `would_remove` 中将移除的参数，再传入 `confirm_replace=True` 确认替换。

看板组件也可以用 `update_widget` 原地调整宽度和位置，保留 Widget ID。只调整看板级筛选映射时，用 `set_widget_parameters` 提交**完整的目标参数名清单**，因为省略的看板级映射会被移除。

## 工具如何分工

| 分类   | 可完成的操作                             | 代表工具                                             |
| ------ | ---------------------------------------- | ---------------------------------------------------- |
| 数据源 | 测试连接、列出数据源、查看表结构         | `test_connection`、`get_schema`                      |
| 查询   | 搜索、创建、修改、复制及配置参数         | `list_queries`、`fork_query`、`set_query_parameters` |
| 执行   | 试跑 SQL、执行已保存查询、分页读取结果   | `execute_sql`、`execute_query`、`get_query_result`   |
| 可视化 | 创建图表、读取或修改图表配置             | `create_visualization`、`get_visualization`          |
| 看板   | 管理看板、调整组件位置和筛选映射         | `add_widget`、`update_widget`                        |
| 工作区 | 浏览自己的查询、管理收藏、恢复软删除资源 | `list_my_queries`、`restore_dashboard`               |
| 截图   | 启用 Playwright 后截取看板或图表         | `screenshot_dashboard`、`screenshot_visualization`   |
| 帮助   | 按分类查询工具及推荐调用流程             | `redash_help`                                        |

HTTP 客户端可以用 `X-Redash-Api-Key` 携带自己的 Redash 用户 API Key，也支持 `X-Redash-Email` 和 `X-Redash-Password` 凭据组合。部署时按调用方分配 Redash 权限，分析用数据源优先使用数据库只读账号。临时 SQL 的 `safety="strict"` 会拦截工具识别到的危险语句模式，默认 `warn` 会提示并继续执行。该检查作用于 `execute_sql`，数据库权限负责实际的读写控制。

## 快速开始

准备一个容器可访问的 Redash 实例、对应的用户 API Key 和 Docker Compose v2。克隆项目后，从示例文件创建 `.env`，将 `REDASH_URL` 指向 Redash 基础地址，再填入 `REDASH_API_KEY`。

```bash
git clone https://github.com/iflytek/redash-mcp-pilot.git
cd redash-mcp-pilot
cp .env.example .env
# 编辑 .env，填写 REDASH_URL 与 REDASH_API_KEY
docker compose --profile dev up -d redash-mcp-pilot-dev
docker compose --profile dev ps
```

默认 MCP 入口是 `http://localhost:8000/mcp`。在支持 Streamable HTTP 的客户端中按其配置格式添加服务。下面是一份通用配置示例，API Key 是占位值。

```json
{
  "mcpServers": {
    "redash": {
      "type": "streamable-http",
      "url": "http://localhost:8000/mcp",
      "headers": {
        "X-Redash-Api-Key": "your_redash_user_api_key"
      }
    }
  }
}
```

接通后，先让 Agent “列出我能访问的数据源和看板，只执行读取操作”，确认凭据和连接可用。再让它在测试看板上完成一条查询、一张图表和一组日期筛选，逐步核对结果。

- [Redash MCP Pilot 项目仓库（Apache-2.0）](https://github.com/iflytek/redash-mcp-pilot)
- [从 SQL 到看板的完整示例](https://github.com/iflytek/redash-mcp-pilot/blob/main/examples/quickstart.md)
- [客户端配置](https://github.com/iflytek/redash-mcp-pilot/blob/main/docs/client-config.md) · [工具 API 参考](https://github.com/iflytek/redash-mcp-pilot/blob/main/docs/api-reference.md)
