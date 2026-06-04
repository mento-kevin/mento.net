# OPC Assistant - 创业助手 产品需求文档 (PRD)

**文档版本**: v1.5  
**最后更新**: 2026-06-04  
**产品状态**: 云端模式部署中

---

## 1. 产品概览

### 1.1 产品定位

OPC Assistant (Mento) 是一个面向创业者的一站式管理平台，帮助用户从创业规划、日常管理到财务分析的全流程支持。

### 1.2 核心价值

- 🗺️ **智能规划**: AI 驱动的创业规划，帮助用户系统性地构建创业路径
- 📊 **数据洞察**: 实时财务和销售数据统计，辅助决策
- 📝 **成长复盘**: 每日/每周复盘 + AI 分析，持续迭代优化
- 💰 **财务管控**: 客户、合同、发票、税务全链路管理
- 💡 **知识沉淀**: 灵感笔记 + 知识库，经验资产化
- 🔐 **安全认证**: 邀请码注册机制，保护用户隐私

### 1.3 目标用户

- 初期创业者（0-1 阶段）
- 小型企业主/个体户
- 自由职业者

### 1.4 技术架构

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端框架 | React 18 + TypeScript | UI 开发框架 |
| 状态管理 | Zustand + Persist | 状态管理与持久化 |
| UI 组件 | Material-UI 5 | 组件库 |
| 路由 | React Router 6 | 页面路由 |
| 构建工具 | Vite 5 | 快速构建 |
| 图表 | ECharts 5 | 数据可视化 |
| 后端服务 | Supabase | 认证与数据库 |
| 静态托管 | Vercel | 前端部署 |

---

## 2. 功能架构

```
OPC Assistant
├── 登录与认证
│   ├── 快速体验模式
│   ├── 手机号注册登录
│   ├── 邮箱登录（Supabase认证）
│   └── 邀请码验证机制
├── 首页仪表盘
│   ├── 今日工作卡片
│   ├── 财务统计卡片
│   ├── 销售统计卡片
│   ├── AI 建议卡片
│   └── 使用指南入口
├── 创业规划
│   ├── 6步问卷向导
│   ├── 90天规划生成
│   └── 阶段任务管理
├── 复盘系统
│   ├── 每日复盘
│   └── 周复盘
├── 财务中心
│   ├── 收支记账
│   ├── 税务情况
│   └── 客户管理
├── 知识库
├── 个人中心
│   ├── 个人资料
│   ├── 系统设置
│   ├── 邀请码管理
│   └── 数据导出导入
└── AI 配置
```

---

## 3. 功能模块详细设计

### 3.1 登录与认证

#### 功能描述
提供多种登录方式，支持快速体验和正式注册，通过邀请码机制控制用户访问。

#### 登录方式
| 方式 | 说明 | 适用场景 |
|------|------|----------|
| 快速体验 | 输入昵称即可进入 | 新用户试用 |
| 手机号登录 | 手机号+密码 | 国内用户 |
| 邮箱登录 | 邮箱+密码（Supabase） | 国际用户 |

#### 邀请码机制
- **邀请码格式**: 大写随机英文 + 数字（如 `A3B7K9M2`）
- **管理员权限**: 管理员可生成、复制邀请码
- **使用规则**: 邀请码被复制后自动标记为已使用
- **申请方式**: 联系微信 `17768014009` 申请

#### 管理员账号
- **账号**: `17768014009`
- **密码**: `hzltllove1314`

#### 页面路径
- 登录页: `/login`
- 注册页: `/login` (切换模式)

#### 登录页配置
```typescript
// 副标题配置
subtitle: "不弃微末，久久为功"

// 注册页底部
footerLink: {
  text: "邀请码申请",
  dialog: {
    title: "邀请码申请",
    content: "加微信17768014009申请邀请码，备注：Mento邀请码申请"
  }
}
```

#### 数据模型
```typescript
// User - 用户基础信息
interface User {
  id: string;
  nickname: string;
  avatar: string;              // Emoji 头像
  avatarUrl?: string;           // 自定义头像（Base64）
  backgroundUrl?: string;      // 个人中心背景图
  realName?: string;
  birthDate?: string;
  phone?: string;
  email?: string;
  address?: string;
  company?: string;             // 公司名称
  wechatQrCode?: string;        // 微信二维码（Base64）
  signature?: string;
  isAdmin: boolean;
  aiConfig: AiConfig;
  reminderConfig: ReminderConfig;
  createdAt: string;
  updatedAt: string;
}

// Account - 账户信息（Supabase认证）
interface Account {
  id: string;
  phone?: string;
  email?: string;
  password: string;            // 加密存储
  nickname?: string;
  isAdmin: boolean;
  createdAt: string;
  updatedAt: string;
}

// InviteCode - 邀请码
interface InviteCode {
  code: string;                 // 格式：A3B7K9M2
  isUsed: boolean;
  usedAt?: string;
  createdAt: string;
  createdBy: string;            // 创建者ID
}
```

---

### 3.2 首页仪表盘

#### 功能描述
用户登录后的首页，展示核心业务数据概览、今日工作内容和使用指南入口。

#### 核心功能
| 功能 | 说明 |
|------|------|
| **今日工作卡片** | 展示今日待办事项，自动同步昨日复盘的明日计划 |
| **财务统计卡片** | 本月收入、支出、利润、人员工资概览 |
| **销售统计卡片** | 新增客户、签约合同、回款金额等销售数据 |
| **AI 建议卡片** | 基于数据的智能建议 |
| **AI 状态卡片** | 显示 AI 连接状态、快速配置入口 |
| **提醒弹窗** | 每日复盘和周复盘定时提醒 |
| **使用指南按钮** | 跳转至飞书文档 |

#### 今日任务自动同步机制
- 每日首次打开首页时，自动从昨日复盘的"明日计划"同步任务
- 同步规则：
  - 仅在当天未同步过的情况下同步
  - 自动去除任务标题的前缀符号（`-`、`*`、序号等）
  - 已有任务不会被覆盖，按顺序追加
- 同步记录：使用 `localStorage` 记录 `lastTaskSyncDate`

#### 页面路径
`/dashboard`

#### 组件结构
```
components/dashboard/
├── TodayWorkCard.tsx       # 今日工作卡片（含自动同步逻辑）
├── FinanceStatsCard.tsx    # 财务统计卡片
├── SalesStatsCard.tsx      # 销售统计卡片
├── AiSuggestionCard.tsx    # AI 建议卡片
├── AiStatusCard.tsx        # AI 状态卡片
└── ReminderDialog.tsx      # 提醒弹窗
```

---

### 3.3 创业规划

#### 功能描述
通过多步骤问卷 + AI 分析，生成 90 天创业规划，分阶段落地执行。

#### 核心功能
| 步骤 | 名称 | 核心内容 |
|------|------|----------|
| Step 1 | 市场定位 | 目标用户、痛点、竞品分析 |
| Step 2 | 价值主张 | 产品/服务核心价值 |
| Step 3 | 商业模式 | 盈利模式、渠道策略 |
| Step 4 | MVP 规划 | 最小可行产品定义 |
| Step 5 | 转化路径 | 用户获取、激活、留存 |
| Step 6 | 资源盘点 | 所需资源与获取方式 |

#### 规划结果
- 生成 3 个阶段（Phase）的执行计划
- 每个阶段包含任务清单
- 支持进度追踪和任务管理

#### 页面路径
`/planning`

#### 数据模型
```typescript
// Planning - 创业规划
interface Planning {
  id: string;
  userId: string;
  steps: StepData[];
  result: PlanResult | null;
  status: 'draft' | 'generated' | 'in_progress' | 'completed';
  createdAt: string;
  updatedAt: string;
}

// PlanPhase - 规划阶段
interface PlanPhase {
  id: string;
  planningId: string;
  name: string;
  duration: string;
  description: string;
  tasks: PlanTask[];
  progress: number;
  status: 'pending' | 'in_progress' | 'completed';
  order: number;
  createdAt: string;
  updatedAt: string;
}

// PlanTask - 计划任务
interface PlanTask {
  id: string;
  phaseId: string;
  title: string;
  description?: string;
  status: 'pending' | 'in_progress' | 'completed';
  priority: number;
  dueDate?: string;
  completedAt?: string;
  createdAt: string;
}
```

---

### 3.4 复盘系统

#### 3.4.1 每日复盘

##### 功能描述
每日工作结束后的回顾与总结，支持 AI 反馈分析，并将明日计划自动转为任务。

##### 核心功能
- **今日成就**: 记录 3-5 条成就，每条不少于 10 字
- **遇到的问题**: 记录遇到的困难与挑战
- **今日学习**: 记录学到的新知识
- **明日计划**: 记录明天要做的事，自动解析为任务
- **AI 反馈**: 基于复盘内容生成改进建议
- **心情选择**: 记录当日心情（5种表情）
- **自动保存知识库**: 复盘内容自动存入知识库"复盘"文件夹

##### 页面路径
`/daily-review`

##### 数据模型
```typescript
// DailyReview - 每日复盘
interface DailyReview {
  id: string;
  userId: string;
  date: string;                 // YYYY-MM-DD 格式
  achievements: string[];       // 今日成就
  problems: string[];           // 遇到的问题
  learning: string;             // 今日学习
  tomorrowPlan: string;         // 明日计划（多行文本）
  aiFeedback: string;            // AI 反馈
  mood: 'great' | 'good' | 'neutral' | 'bad' | 'terrible';
  createdAt: string;
  updatedAt: string;
}
```

#### 3.4.2 周复盘

##### 功能描述
每周一次的深度回顾，总结经验教训，规划下周工作。

##### 核心功能
- **本周总结**: 整体回顾
- **关键成就**: 本周重要成果
- **遇到的问题**: 本周难点与挑战
- **学到的经验**: 经验总结
- **下周计划**: 下周工作安排
- **AI 反馈**: 周度分析建议
- **自动保存知识库**: 自动存入"复盘"文件夹
- **移动端适配**: 周复盘按钮图标大小优化

##### 页面路径
`/weekly-review`

##### 数据模型
```typescript
// WeeklyReview - 周复盘
interface WeeklyReview {
  id: string;
  userId: string;
  weekStartDate: string;        // 周一日期
  weekEndDate: string;          // 周日日期
  weekNumber: number;           // 年度周数
  weekSummary: string;          // 本周总结
  keyAchievements: string[];    // 关键成就
  problemsEncountered: string[];// 遇到的问题
  lessonsLearned: string;      // 学到的经验
  nextWeekPlan: string;         // 下周计划
  aiFeedback: string;           // AI 反馈
  createdAt: string;
  updatedAt: string;
}
```

---

### 3.5 财务中心

#### 3.5.1 收支记账

##### 功能描述
快速记录收入和支出，支持分类、备注、日期，并生成趋势图表。

##### 核心功能
- **快速录入**: 一键添加收入/支出
- **分类管理**: 预设常用分类，支持自定义
- **交易列表**: 查看、编辑、删除历史记录
- **趋势图表**: 月度收支趋势（ECharts 可视化）
- **数据导出**: 支持 CSV 导出
- **发票追踪**: 支出可标记发票状态（待收/已收）

##### 页面路径
`/finance` → 收支记账 Tab

##### 数据模型
```typescript
// Transaction - 交易记录
interface Transaction {
  id: string;
  userId: string;
  type: 'income' | 'expense';
  amount: number;               // 金额（单位：分）
  category: string;
  description: string;
  date: string;                // YYYY-MM-DD
  createdAt: string;
  linkedId?: string;           // 关联ID
  linkedType?: 'salary' | 'tax' | 'contract';
  invoiceStatus?: 'na' | 'pending' | 'received';
  invoiceImage?: string;       // 发票图片Base64
}
```

#### 3.5.2 税务情况

##### 功能描述
税务数据统计、AI 税务建议、工资管理、税务记录与提醒。

##### 核心功能
| 功能 | 说明 |
|------|------|
| **数据概览** | 支持本月/季度/年度切换，显示收入、支出、利润、待收发票 |
| **AI 税务建议** | 基于公司名称、注册地、财务数据生成建议 |
| **公司注册地** | 可设置公司注册地（用于税务建议） |
| **工资管理** | 员工工资、个税、社保公积金计算 |
| **税务计算器** | 增值税、所得税等计算 |
| **税务记录** | 纳税记录管理 |
| **税务提醒** | 申报截止日提醒 |

##### 页面路径
`/finance` → 税务情况 Tab

##### 数据模型
```typescript
// Salary - 工资记录
interface Salary {
  id: string;
  userId: string;
  name: string;
  position: string;
  monthlyGross: number;        // 月度应发（分）
  socialInsurance: number;      // 社保
  housingFund: number;         // 公积金
  specialDeduction: number;    // 专项扣除
  monthlyNet: number;          // 月度实发
  monthlyTax: number;          // 月度个税
  startDate: string;
  isActive: boolean;
  createdAt: string;
}

// TaxRecord - 纳税记录
interface TaxRecord {
  id: string;
  userId: string;
  taxType: 'vat' | 'income_tax' | 'corporate_tax' | 'surcharge' | 'other';
  amount: number;
  paidAmount: number;
  period: string;
  status: 'pending' | 'paid' | 'overdue';
  paidDate?: string;
  description: string;
  createdAt: string;
}

// TaxReminder - 税务提醒
interface TaxReminder {
  id: string;
  userId: string;
  taxType: string;
  deadline: string;
  period: string;
  isNotified: boolean;
  status: 'pending' | 'done' | 'overdue';
  createdAt: string;
}
```

#### 3.5.3 客户管理

##### 功能描述
客户全生命周期管理，从线索跟进、合同签约、回款到履约完成。

##### 核心功能
| 功能 | 说明 |
|------|------|
| **客户列表** | 客户信息、状态、来源管理 |
| **合同管理** | 合同信息、金额、付款进度、附件上传 |
| **AI 合同分析** | 上传合同文档，AI 自动解析并生成建议 |
| **发票管理** | 开票状态、金额、邮寄追踪 |
| **回款记录** | 记录每笔回款 |
| **跟进记录** | 客户沟通记录 |
| **履约管理** | 项目进度、状态更新 |
| **销售数据统计** | 支持本月/近6月/年度筛选，可视化图表 |

##### 移动端适配
- 橙色方框位置排版优化
- 图标大小适配移动端
- 使用 flex 布局避免拥挤

##### 页面路径
`/finance` → 客户管理 Tab

##### 数据模型
```typescript
// Client - 客户
interface Client {
  id: string;
  userId: string;
  name: string;
  contact: string;
  phone: string;
  industry: string;
  status: 'potential' | 'following' | 'contracted' | 'fulfilling' | 'completed' | 'lost';
  source: string;
  notes: string;
  createdAt: string;
  updatedAt: string;
}

// Contract - 合同
interface Contract {
  id: string;
  userId: string;
  clientId: string;
  name: string;
  amount: number;
  paidAmount: number;
  status: 'unpaid' | 'partial' | 'paid' | 'overdue';
  startDate: string;
  endDate: string;
  description: string;
  attachments?: ContractAttachment[];
  aiAnalysis?: string;
  aiAnalysisAt?: string;
  createdAt: string;
  updatedAt: string;
}

// Invoice - 发票
interface Invoice {
  id: string;
  userId: string;
  contractId: string;
  clientId: string;
  type: 'ordinary' | 'special';
  amount: number;
  status: 'not_issued' | 'issued' | 'mailed' | 'received';
  issueDate: string;
  trackingNo: string;
  description: string;
  createdAt: string;
}

// PaymentRecord - 回款记录
interface PaymentRecord {
  id: string;
  userId: string;
  contractId: string;
  amount: number;
  date: string;
  description: string;
  createdAt: string;
}

// FulfillmentRecord - 履约记录
interface FulfillmentRecord {
  id: string;
  clientId: string;
  serviceItems: string;
  serviceContent: string;
  projectManager: string;
  startDate: string;
  endDate: string;
  progress: number;
  statusUpdates: FulfillmentStatusUpdate[];
  createdAt: string;
  updatedAt: string;
}
```

---

### 3.6 知识库

#### 功能描述
灵感记录、笔记管理、知识沉淀，支持文件夹、标签、搜索等功能。

#### 核心功能
| 功能 | 说明 |
|------|------|
| **笔记创建** | Markdown 编辑器，支持富文本 |
| **文件夹管理** | 新建、删除文件夹，笔记移动 |
| **系统文件夹** | "复盘"文件夹（自动保存复盘内容，不可删除） |
| **标签管理** | 笔记标签分类 |
| **搜索功能** | 标题、内容、标签搜索 |
| **附件支持** | 图片、文档、链接 |
| **AI 摘要** | 自动生成笔记摘要 |

#### 页面路径
`/inspiration`

#### 数据模型
```typescript
// Folder - 文件夹
interface Folder {
  id: string;
  userId: string;
  name: string;
  isSystem: boolean;           // 系统文件夹不可删除
  createdAt: string;
  updatedAt: string;
}

// Inspiration - 灵感笔记
interface Inspiration {
  id: string;
  userId: string;
  title: string;
  content: string;
  tags: string[];
  source?: string;
  aiSummary?: string;
  attachments?: Attachment[];
  folderId?: string | null;
  createdAt: string;
  updatedAt: string;
}
```

---

### 3.7 个人中心

#### 功能描述
用户信息管理、名片预览、提醒设置、邀请码管理、数据管理。

#### 核心功能
| 功能 | 说明 |
|------|------|
| **个人资料编辑** | 昵称、头像、姓名、联系方式、地址、公司名称等 |
| **背景设置** | 个人中心自定义背景图（Base64存储） |
| **微信二维码** | 上传微信二维码（Base64存储） |
| **名片预览** | 生成个人名片，支持分享 |
| **提醒配置** | 每日复盘提醒时间、周复盘提醒时间 |
| **邀请码管理** | 管理员可生成、复制邀请码（仅管理员可见） |
| **清除业务数据** | 仅删除业务数据，保留基本资料 |
| **数据导出** | 导出所有数据为JSON |
| **数据导入** | 从JSON文件导入数据 |
| **建议反馈** | 显示联系微信信息 |

#### 用户菜单
点击用户信息区域弹出菜单，包含：
- **退出登录**: 清除登录状态，返回登录页
- **建议反馈**: 显示联系信息（微信 `17768014009`）

#### 清除业务数据范围
- ❌ AI接口配置 → 重置为默认值
- ❌ 创业规划数据 → 全部清除
- ❌ 复盘数据 → 全部清除
- ❌ 财务数据 → 全部清除
- ❌ 知识库数据 → 全部清除
- ❌ 销售数据 → 全部清除
- ✅ 个人基本信息 → 保留
- ✅ 名片信息 → 保留
- ✅ 提醒配置 → 保留

#### 页面路径
- 个人中心: `/profile`
- 个人资料编辑: `/profile/edit`

#### 数据模型
```typescript
// ReminderConfig - 提醒配置
interface ReminderConfig {
  dailyReview: boolean;
  weeklySummary: boolean;
  reviewTime: string;               // HH:mm 格式
  weeklyReminderDay: number;         // 0=周日, 1=周一, ..., 6=周六
  weeklyReminderTime: string;
}

// BasicInfo - 基本资料（清除数据时保留）
interface BasicInfo {
  id: string;
  nickname: string;
  realName?: string;
  phone?: string;
  email?: string;
  address?: string;
  company?: string;
  signature?: string;
}
```

---

### 3.8 AI 配置

#### 功能描述
支持多种 AI 服务商配置，连接后可使用所有 AI 功能。

#### 支持的 AI 服务商
| 服务商 | 模型 | 说明 |
|--------|------|------|
| OpenAI | GPT-3.5, GPT-4, GPT-4o | 通用对话 |
| Anthropic | Claude 3, Claude 3.5, Claude 3.7 | 长文本分析 |
| 通义千问 | Qwen-Turbo, Qwen-Plus, Qwen-Max | 阿里云 |
| 智谱 AI | GLM-4, GLM-4V | 清华系 |
| 月之暗面 | Kimi-Chat, Moonshot-V1 | 长文档处理 |
| DeepSeek | deepseek-chat, deepseek-reasoner, **deepseek-v4-flash**, **deepseek-v4-pro** | 国产模型 |
| MiniMax | MiniMax-Text-01 | 海螺AI |

#### 核心功能
- API Key 配置（加密存储）
- 模型选择
- API 端点自定义
- 连接测试
- 多模型切换
- 代理端点支持

#### 页面路径
`/ai-config`

#### 数据模型
```typescript
// AiConfig - AI 配置
interface AiConfig {
  provider: string;
  apiKey: string;              // Base64 编码存储
  model: string;
  apiEndpoint?: string;        // 自定义端点
  proxyEndpoint?: string;       // 代理端点
  isConnected: boolean;
  lastTestedAt?: string;
}

// AI 模型配置
const AI_PROVIDERS = {
  deepseek: {
    id: 'deepseek',
    name: 'DeepSeek',
    icon: '🔍',
    defaultModel: 'deepseek-chat',
    defaultEndpoint: 'https://api.deepseek.com/v1',
    proxyEndpoint: '/api/deepseek/v1',
    models: ['deepseek-chat', 'deepseek-reasoner', 'deepseek-v4-flash', 'deepseek-v4-pro'],
  },
  // ... 其他服务商
};
```

---

## 4. Supabase 云端集成

### 4.1 Supabase 配置

#### 项目信息
- **Project URL**: `https://mixemozlpunluvoxhquk.supabase.co`
- **Anon Key**: `sb_publishable_M61h2C9OE1zxUJADjC2fWg_QrTQrW_j`

#### 环境变量
```bash
VITE_SUPABASE_URL=https://mixemozlpunluvoxhquk.supabase.co
VITE_SUPABASE_ANON_KEY=sb_publishable_M61h2C9OE1zxUJADjC2fWg_QrTQrW_j
```

### 4.2 数据库设计

#### 表结构
```sql
-- 用户账户表（Supabase Auth）
CREATE TABLE auth.users (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  phone TEXT UNIQUE,
  email TEXT UNIQUE,
  password TEXT NOT NULL,
  nickname TEXT,
  is_admin BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 用户资料表
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  nickname TEXT,
  avatar TEXT,
  avatar_url TEXT,
  background_url TEXT,
  real_name TEXT,
  birth_date TEXT,
  phone TEXT,
  email TEXT,
  address TEXT,
  company TEXT,
  wechat_qr_code TEXT,
  signature TEXT,
  ai_config JSONB,
  reminder_config JSONB,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 每日复盘表
CREATE TABLE daily_reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  achievements JSONB,
  problems JSONB,
  learning TEXT,
  tomorrow_plan TEXT,
  ai_feedback TEXT,
  mood TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(user_id, date)
);

-- 周复盘表
CREATE TABLE weekly_reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  week_start_date DATE NOT NULL,
  week_end_date DATE NOT NULL,
  week_number INTEGER NOT NULL,
  week_summary TEXT,
  key_achievements JSONB,
  problems_encountered JSONB,
  lessons_learned TEXT,
  next_week_plan TEXT,
  ai_feedback TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(user_id, week_start_date)
);

-- 邀请码表
CREATE TABLE invite_codes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code TEXT UNIQUE NOT NULL,
  is_used BOOLEAN DEFAULT false,
  used_at TIMESTAMPTZ,
  used_by UUID REFERENCES auth.users(id),
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 财务交易表
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  type TEXT NOT NULL,
  amount BIGINT NOT NULL,
  category TEXT,
  description TEXT,
  date DATE NOT NULL,
  linked_id UUID,
  linked_type TEXT,
  invoice_status TEXT,
  invoice_image TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 客户表
CREATE TABLE clients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  contact TEXT,
  phone TEXT,
  industry TEXT,
  status TEXT DEFAULT 'potential',
  source TEXT,
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 合同表
CREATE TABLE contracts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  amount BIGINT NOT NULL,
  paid_amount BIGINT DEFAULT 0,
  status TEXT DEFAULT 'unpaid',
  start_date DATE,
  end_date DATE,
  description TEXT,
  attachments JSONB,
  ai_analysis TEXT,
  ai_analysis_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 发票表
CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  contract_id UUID REFERENCES contracts(id) ON DELETE CASCADE,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  type TEXT,
  amount BIGINT,
  status TEXT DEFAULT 'not_issued',
  issue_date DATE,
  tracking_no TEXT,
  description TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 知识库表
CREATE TABLE inspirations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  content TEXT,
  tags JSONB,
  source TEXT,
  ai_summary TEXT,
  attachments JSONB,
  folder_id UUID,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 文件夹表
CREATE TABLE folders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  is_system BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
```

### 4.3 认证策略

#### 本地模式（未配置 Supabase）
- 使用 `localStorage` 存储所有数据
- Zustand persist 中间件实现数据持久化
- 邀请码存储在 `invite-codes.json`

#### 云端模式（已配置 Supabase）
- Supabase Auth 处理用户认证
- 所有数据同步到 Supabase 数据库
- 支持多设备数据共享

### 4.4 Supabase 客户端配置

```typescript
// src/lib/supabase.ts
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL || '';
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY || '';

export const supabase = createClient(supabaseUrl, supabaseAnonKey);

// 检查是否配置了 Supabase
export const isSupabaseConfigured = () => {
  return !!(supabaseUrl && supabaseAnonKey);
};
```

---

## 5. 移动端适配

### 5.1 响应式断点
- **移动端**: < 768px
- **平板端**: 768px - 1024px
- **桌面端**: > 1024px

### 5.2 移动端特性

#### 导航
- 移动端：底部导航栏 + 使用指南按钮
- 桌面端：侧边导航栏

#### 交互优化
- 禁用双击缩放
- 禁用鼠标hover效果
- 触摸友好的按钮尺寸
- 滑动手势支持

#### 排版优化
- 周复盘按钮图标大小适配
- 客户管理页面布局优化
- 按钮内边距调整
- 图表响应式显示

#### 移动端元数据
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
```

---

## 6. 部署方案

### 6.1 部署环境

#### 当前配置
- **前端托管**: Vercel
- **后端服务**: Supabase（认证 + 数据库）
- **GitHub 仓库**: `mento-kevin/mento-assistant`

### 6.2 Vercel 部署配置

#### vercel.json
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/" }
  ],
  "buildCommand": "npm run build",
  "outputDirectory": "dist"
}
```

#### 环境变量配置
在 Vercel 项目 Settings → Environment Variables 中配置：

| 名称 | 值 | 环境 |
|------|-----|------|
| VITE_SUPABASE_URL | `https://mixemozlpunluvoxhquk.supabase.co` | Production, Preview, Development |
| VITE_SUPABASE_ANON_KEY | `sb_publishable_M61h2C9OE1zxUJADjC2fWg_QrTQrW_j` | Production, Preview, Development |

### 6.3 部署步骤

1. **代码推送到 GitHub**
   ```bash
   git add .
   git commit -m "Update code"
   git push origin main
   ```

2. **Vercel 自动部署**
   - 连接 GitHub 仓库后，每次 push 自动触发部署
   - 或手动触发：Deployments → Trigger Deployment

3. **验证部署**
   - 访问 `https://project-s6l5v.vercel.app`
   - 测试登录、注册功能
   - 验证数据同步

### 6.4 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview
```

---

## 7. 版本历史

### v1.5 (2026-06-04) - 云端模式
- ✅ Supabase 云端认证集成
- ✅ 邀请码功能（管理员生成/复制）
- ✅ 邀请码格式改为大写随机英文+数字
- ✅ 管理员账号配置（17768014009 / hzltllove1314）
- ✅ 清除数据功能优化（保留基本资料）
- ✅ 登录页副标题修改
- ✅ 注册页邀请码申请入口
- ✅ 用户菜单（退出登录、建议反馈）
- ✅ 移动端使用指南按钮
- ✅ 移动端排版优化
- ✅ 今日任务自动同步优化
- ✅ 个人资料昵称保存修复
- ✅ 背景图/微信二维码上传修复
- ✅ DeepSeek v4 模型支持
- ✅ Vercel 部署配置

### v1.4 (2026-05-31)
- ✅ 删除财务中心公司资料模块
- ✅ 税务情况按钮切换（本月/季度/年度）
- ✅ 所有时间范围包含待收发票数据
- ✅ AI 税务分析公司名称配置
- ✅ 税务数据布局优化

### v1.3 (2026-05-20)
- ✅ 新增周复盘功能
- ✅ 知识库文件夹管理
- ✅ 今日工作卡片
- ✅ 周复盘提醒配置

### v1.2 (2026-05-10)
- ✅ 客户管理销售数据统计
- ✅ 税务建议季度/年度数据
- ✅ 公司资料管理

### v1.1 (2026-04-25)
- ✅ 每日复盘 AI 反馈
- ✅ 知识库标签搜索
- ✅ 客户合同 AI 分析

### v1.0 (2026-04-10)
- ✅ 初始版本发布
- ✅ 创业规划、收支记账、客户管理
- ✅ 每日复盘、知识库基础功能

---

## 8. 已知问题与修复

### 已修复问题

| 问题 | 修复时间 | 修复方式 |
|------|----------|----------|
| 管理员账号登录提示未注册 | 2026-06-04 | 添加 onRehydrateStorage 钩子自动创建管理员 |
| 邀请码页面错误 | 2026-06-04 | 添加错误处理和默认值 |
| 今日任务重复同步 | 2026-06-04 | 使用 localStorage 记录同步日期 |
| 个人资料昵称无法保存 | 2026-06-04 | 添加 .trim() 处理和 useEffect 同步 |
| 移动端使用指南未显示 | 2026-06-04 | 在移动端导航栏添加按钮 |
| 背景图上传丢失 | 2026-06-04 | Base64 编码存储 |
| 登录后昵称被覆盖 | 2026-06-04 | 优化 App.tsx 同步逻辑 |
| 注册后需重新输入账号密码 | 2026-06-04 | 注册成功后直接跳转首页 |
| 移动端放大缩小按钮 | 2026-06-04 | viewport 设置 user-scalable=no |
| 周复盘按钮手机端过大 | 2026-06-04 | 调整图标大小样式 |
| 客户管理手机端拥挤 | 2026-06-04 | 优化 flex 布局 |

---

## 9. 未来规划 (Roadmap)

### 短期规划
- [ ] 完善 Supabase 数据同步
- [ ] 多设备登录管理
- [ ] 数据备份与恢复

### 中长期规划
- [ ] 多用户协作
- [ ] 移动端 App
- [ ] 第三方服务集成（银行、发票平台）
- [ ] AI 智能助手升级

---

## 10. 附录

### 10.1 术语表
| 术语 | 说明 |
|------|------|
| OPC | One-Person Company / Our Personal Coach |
| MVP | Minimum Viable Product，最小可行产品 |
| SPA | Single-Page Application，单页应用 |
| Supabase | 开源 Firebase 替代品，提供数据库和认证服务 |
| Base64 | 一种编码格式，用于存储图片等二进制数据 |

### 10.2 相关文档
- [README.md](file:///c:/Users/79849/Desktop/opc/opc-assistant/README.md) - 项目介绍
- [SUPABASE_SETUP.md](file:///c:/Users/79849/Desktop/opc/opc-assistant/SUPABASE_SETUP.md) - Supabase 配置指南
- [DEPLOYMENT.md](file:///c:/Users/79849/Desktop/opc/opc-assistant/DEPLOYMENT.md) - 部署指南

### 10.3 联系方式
- **微信**: `17768014009`（备注：Mento产品建议/邀请码申请）

---

**文档结束**
