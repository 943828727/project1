# 给 Codex 的第一轮任务拆分清单
## Round 1：仓库初始化 + MVP 骨架 + 可演示基础界面

---

## 0. 本轮目标
第一轮不是做完整系统，而是做出一个**结构正确、界面漂亮、服务可启动、文档完整**的项目骨架。

本轮完成后，项目至少要具备：
- monorepo 结构；
- Web 前端骨架；
- API 后端骨架；
- runner 服务骨架；
- Docker Compose；
- 数据库模型初版；
- 首页 / 登录页 / 工作台 / 仪表盘；
- README 与 `.env.example`；
- 一个能清楚展示未来扩展路径的工程化底座。

---

## 1. 任务 T0：阅读与计划
### 目标
读懂需求，固定本轮边界，生成计划文件。

### 必做
- 阅读 `AGENTS.md`
- 阅读 `docs/requirements/project_master.md`
- 阅读 `PLANS.md`
- 阅读本文件
- 创建 `docs/plans/initial_execution_plan.md`

### 完成标准
- 已明确本轮只做骨架
- 已给出目录结构
- 已说明后续轮次安排

---

## 2. 任务 T1：创建 monorepo 目录骨架
### 目标
搭建统一、清晰、适合后续扩展的仓库结构。

### 必做
创建至少如下结构：

```text
apps/
  web/
  api/
  runner/
packages/
  shared/
docs/
  requirements/
  plans/
  architecture/
data/
  knowledge_base/
  seeds/
scripts/
infra/
```

### 完成标准
- 目录结构清晰
- 每个主要目录都有明确职责
- 没有把所有内容堆在根目录

---

## 3. 任务 T2：创建前端应用骨架
### 目标
先把产品外壳做出来，保证页面有“毕业设计展示感”。

### 必做
创建前端基础技术栈并完成：
- Next.js + TypeScript
- Tailwind CSS
- 基础 UI 组件体系
- 全局布局与导航
- 主题变量或设计 token（可简化）

### 必做页面
- `/` 首页
- `/login` 登录页
- `/workspace` 学习工作台
- `/dashboard` 学习画像页

### 页面要求
#### 首页
- Hero 区
- 功能亮点卡片
- 系统流程简图或步骤说明
- 进入系统按钮

#### 工作台
必须体现 4 区块：
- 题目/知识区
- 代码编辑区
- 输出结果区
- AI 辅导区

#### 仪表盘
先做图表占位与统计卡片布局，后续再接真实数据。

### 完成标准
- 页面不是默认模板
- 页面有产品感和层次感
- 页面结构能直接用于后续真实功能接入

---

## 4. 任务 T3：创建后端应用骨架
### 目标
建立 FastAPI 工程基础和后续扩展位。

### 必做
- FastAPI 应用入口
- 配置管理
- 路由分层
- schema / service / repository 基础结构
- health endpoint
- CORS 与基础异常处理

### 至少预留的路由组
- `/health`
- `/auth/*`
- `/problems/*`
- `/chat/*`
- `/recommendations/*`
- `/admin/*`

### 完成标准
- API 结构清晰
- 路由存在
- 至少 health 可访问

---

## 5. 任务 T4：创建数据库模型与迁移骨架
### 目标
先建立核心数据实体，不求一次性极致完整。

### 必做实体（初版）
- users
- problems
- conversations
- messages
- code_submissions
- execution_results
- knowledge_documents
- knowledge_chunks
- recommendations

### 必做
- 数据库连接配置
- ORM 模型初版
- 迁移工具初始化
- 第一版迁移脚本

### 完成标准
- 数据模型可读
- 能说明实体关系
- 后续能继续扩展

---

## 6. 任务 T5：创建 runner 服务骨架
### 目标
从第一轮开始就把代码执行服务独立出去。

### 必做
- 创建独立服务 `apps/runner`
- 提供 `/health`
- 提供 Python 执行接口骨架
- 预留 C++ / Java 扩展接口或抽象
- 明确 timeout / memory limit 位置

### 完成标准
- runner 独立存在
- 没有把代码执行放到主 API 服务里
- 接口设计有扩展性

---

## 7. 任务 T6：Docker 与环境配置
### 目标
让项目从第一轮开始就具备可部署和可复现属性。

### 必做
- `docker-compose.yml`
- `.env.example`
- web / api / runner / db 服务定义
- PostgreSQL 服务
- pgvector 初始化方案（可先预留）

### 完成标准
- Compose 结构清晰
- 环境变量完整
- 能说明本地如何启动

---

## 8. 任务 T7：README 与文档
### 目标
让别人拿到仓库就知道它是什么、怎么跑、下一步做什么。

### 必做
README 至少包含：
- 项目简介
- 技术栈
- 当前完成度
- 目录结构
- 本地启动方式
- Docker 启动方式
- 环境变量说明
- 下一阶段开发计划

### 完成标准
- README 不是空壳
- 能指导运行
- 能体现项目专业度

---

## 9. 本轮输出格式要求
本轮结束时，必须按以下格式汇报：

```text
1. 本轮目标
2. 已完成内容
3. 关键文件清单
4. 运行命令
5. 验证结果
6. 当前不足
7. 下一轮建议
```

---

## 10. 本轮禁止事项
这一轮严禁：
- 直接实现完整 RAG 管线；
- 直接实现复杂推荐算法；
- 直接做多智能体系统；
- 直接训练或微调模型；
- 把首页、工作台做成简陋原型；
- 为了“看起来完成了”而写大量无法运行的假代码。

---

## 11. 本轮验收标准
只要满足下面这些，就算第一轮成功：
- 项目结构清晰；
- 页面美观且有产品感；
- 前后端与 runner 分离；
- README 和环境变量完整；
- Docker 启动路径明确；
- 后续功能扩展位已预留。

