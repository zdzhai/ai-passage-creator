# 前端 Editorial Teal 主题改版设计

## 概述

本次改动将 `./frontend` 现有以亮绿色为核心的视觉主题，整体替换为 `Editorial Teal` 方向，覆盖全局主题变量、页面级高亮样式、辅助强调色以及品牌位图资源。

这次改动只涉及视觉主题，不涉及布局、文案、导航结构、交互流程或业务逻辑变更。

本设计采用“平衡式主题收拢”方案：既会更新全局主题系统，也会清理当前页面中仍然写死的旧绿色和不协调强调色，但不会额外扩展成一次完整的主题系统重构。

## 目标

- 将前端整体视觉从亮绿色切换到更冷静、更耐看的 `Editorial Teal`
- 保持产品的现代感和工具属性，但避免落入普通企业蓝后台风格
- 保留用户在视觉比较阶段确认的“内容产品气质”
- 统一全局 CTA、Hero 区域、导航高亮、焦点态、卡片、图表和品牌资源的色彩方向
- 在统一主题的同时，保留 `warning` / `error` 的语义辨识度

## 非目标

- 不调整页面布局
- 不修改文案和信息架构
- 不改变交互流程或业务逻辑
- 不做超出本次主题替换所需范围的大规模设计系统重构
- 不把警告态、错误态等语义色强行改成 teal

## 主题方向

### 主色板

- `--color-primary`: `#0F766E`
- `--color-primary-light`: `#14B8A6`
- `--color-primary-dark`: `#115E59`
- `--color-cta`: `#0F766E`
- `--color-success`: `#0F766E`
- `--color-info`: 使用偏青蓝的相邻色，中心值控制在 `#0891B2`

### 背景与渐变

- Hero 主渐变：`#D9F9F1 -> #FFFFFF`
- 深色 Hero / 品牌深色渐变：以 `#134E4A` 和 `#115E59` 为主
- 浅色强调背景：`rgba(15, 118, 110, 0.08)` 到 `rgba(15, 118, 110, 0.14)`
- 焦点环 / 发光：`rgba(15, 118, 110, 0.10)` 到 `rgba(15, 118, 110, 0.30)`
- CTA 投影：`rgba(15, 118, 110, 0.22)` 到 `rgba(15, 118, 110, 0.35)`

### 语义色规则

- `success` 跟随 teal 主色体系
- `info` 使用相邻的青蓝色，保持信息态区分度
- `warning` 保持琥珀色
- `error` 保持红色

目标是让整体视觉统一，但不牺牲状态识别能力。

## 范围

### 1. 全局主题层

优先更新全局共享主题基础：

- [frontend/src/styles/variables.css](/Users/zzd/me/ai-passage-creator/frontend/src/styles/variables.css)
- [frontend/src/App.vue](/Users/zzd/me/ai-passage-creator/frontend/src/App.vue)
- [frontend/src/styles/common.css](/Users/zzd/me/ai-passage-creator/frontend/src/styles/common.css)

覆盖内容包括：

- 主色变量
- Hero 渐变
- 毛玻璃背景
- 主按钮渐变
- Hover / Active 背景层
- 主色阴影
- 输入框与交互焦点态

### 2. 页面级硬编码颜色清理

更新当前仍然写死旧绿色或与新主题冲突的页面 / 组件样式：

- [frontend/src/pages/HomePage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/HomePage.vue)
- [frontend/src/pages/VipPage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/VipPage.vue)
- [frontend/src/pages/user/UserLoginPage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/user/UserLoginPage.vue)
- [frontend/src/pages/user/UserRegisterPage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/user/UserRegisterPage.vue)
- [frontend/src/components/AuthBrandSection.vue](/Users/zzd/me/ai-passage-creator/frontend/src/components/AuthBrandSection.vue)
- [frontend/src/components/GlobalHeader.vue](/Users/zzd/me/ai-passage-creator/frontend/src/components/GlobalHeader.vue)
- [frontend/src/components/StatusBadge.vue](/Users/zzd/me/ai-passage-creator/frontend/src/components/StatusBadge.vue)
- `frontend/src/pages/article/` 下的创作流程页及相关子组件
- 管理统计与管理页中仍以前景绿色为主的卡片与图表

处理规则：

- 清理旧绿色背景、边框、阴影和发光
- 替换为主色 teal 或对应的浅色 teal 背景层
- 保留错误态、警告态的语义独立性
- 对那些只是装饰性而非语义性的高饱和紫色 / 橙色 / 蓝色进行收敛，避免新主题下显得过花

### 3. 辅助强调色收拢

不是所有强调色都改成同一个 teal，否则界面会失去扫描层级。

允许使用的强调色层级：

- 深 teal：主 CTA、导航激活态、品牌锚点
- 亮 teal：主强调、高亮状态、成功态附近视觉
- 青蓝 teal：信息态、图表第二序列
- 浅薄荷：浅背景、badge、hover 底色

这样可以在统一主题方向的前提下，保留必要的视觉层次。

### 4. 品牌资源

同步更新：

- [frontend/src/assets/logo.png](/Users/zzd/me/ai-passage-creator/frontend/src/assets/logo.png)
- [frontend/public/favicon.png](/Users/zzd/me/ai-passage-creator/frontend/public/favicon.png)

处理规则：

- 保留现有 logo 的图形轮廓和结构
- 仅把颜色收拢到 `Editorial Teal`
- favicon 保持足够简洁，保证小尺寸可辨识
- 不额外增加复杂渐变和细碎细节

如果现有位图可以直接无损重着色，则优先重着色；如果不能，则进行最小幅度重绘，但不得改变当前品牌形状。

## 实现方式

### 阶段 1：建立统一主题 Token

先更新全局 CSS 变量和重复定义的根级主题变量，让默认主题系统先统一。

预期结果：

- 主按钮、共享背景、共享卡片、导航高亮和复用型表面样式，能先整体切换到 teal

### 阶段 2：消除页面级视觉漂移

再处理页面内部仍然写死绿色或与新主题冲突的局部样式。

预期结果：

- 用户高频页面不再残留明显旧绿色
- 局部高亮、浅底和阴影与新主题一致

### 阶段 3：统一辅助视觉系统

更新图表配色、状态类辅助色、功能卡片强调色等二级视觉元素，使其与新主题协调，同时保留必要区分度。

预期结果：

- 图表仍可区分数据序列
- 功能区块仍有活力，不会全部压成一片
- 整个应用不会出现“主题已切换，但局部还像旧时代拼接”的感觉

### 阶段 4：替换品牌位图资源

在 CSS 主题稳定之后再更新 logo 和 favicon，确保品牌资源跟随最终实现效果，而不是早期草稿色值。

## 文件级指导

### 首页

- 重做 Hero badge、Hero 渐变、主 CTA、最近文章状态相关浅底
- 将功能卡片当前的绿 / 蓝 / 紫 / 橙 / 红 / 青等装饰色，收敛到 teal 邻近色带
- 保留卡片之间足够的对比度，避免功能区全部变钝

### 登录 / 注册

- 将大面积品牌渐变和玻璃面板切换到 teal 体系
- 更新输入框 focus ring 和激活态 glow
- 保持白色内容卡在新背景上的可读性

### 创作流程页

- 替换旧绿色的进度条、选中态、焦点态和 glow
- 保留红色错误态和琥珀色警告态
- 将流程进度与完成态统一到新的主色渐变

### 管理统计页

- 更新统计卡图标底色与图表主序列，让第一主序列跟随新主色
- 至少保留一个相邻青蓝色和一个中性灰序列，确保数据可分辨
- 避免同一张图中使用过多相近 teal，导致数据层级不清

## 数据流与依赖说明

这次改动不影响后端接口、数据结构或数据流，依赖仅限于：

- CSS 变量解析
- 组件 scoped 样式
- Ant Design Vue 和图表组件的内联颜色配置
- 静态位图资源

本次实现的主要风险不是行为回归，而是硬编码颜色覆盖不全，导致旧主题残留。

## 风险控制

- 实现完成后，只要还有肉眼可见的旧绿色主视觉残留，就视为缺陷
- 保留红色和琥珀色的语义独立性
- 在浅 teal 背景上重点检查文字对比度
- 避免把所有辅助色压成一个颜色，尤其是图表和功能卡片区
- 如果 Ant Design 默认色有局部泄漏，只覆盖明显破坏主题一致性的部分，不做过度全局覆盖

## 测试与验收

### 必做验证

- 成功执行一次前端生产构建
- 目视检查以下页面：
  - 首页
  - 登录页
  - 注册页
  - VIP 页
  - 创作流程页
  - 文章列表 / 详情页
  - 管理统计页

### 验收标准

- 上述关键页面不再残留明显旧绿色主视觉
- 主 CTA、导航激活态、Hero 背景、焦点态和 hover 背景统一为 `Editorial Teal`
- `warning` / `error` 状态仍然语义清晰
- 辅助强调色仍可区分，但整体不跳出 teal 邻近色系
- `logo.png` 和 `favicon.png` 与新主题一致
- 前端生产构建通过

## 接受的范围外风险

- 某些低可见度、非关键路径的边角颜色，可能不会在本次改动中被完全统一
- 本文档不尝试把所有未来强调色进一步抽象成完整语义 token 体系
- 本次不增加运行时主题切换，也不引入 dark mode

## 实现边界

这是一轮主题迁移，不是 UI 重做。实现时应优先采用“全局 token 调整 + 必要页面局部修正”的方式，而不是做结构性重构。
