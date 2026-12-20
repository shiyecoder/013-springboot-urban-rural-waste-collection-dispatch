# 城乡垃圾清运调度与台账管理系统

**项目编号** `013`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 013，城乡垃圾清运调度与台账管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统管理垃圾收集点、清运车辆、司机、路线、周期计划、临时报满、派单、称重和异常。使用手工选择车辆和推荐规则完成调度，不开发实时 GPS 路径优化。

#### 适用角色

- **收集点管理员**　日常报量、报满、查看派单和确认清运。
- **调度员**　制定计划、合并任务、分配车辆司机和处理异常。
- **司机**　查看任务、到达打卡、上传现场图片、录入重量和完成任务。
- **运营管理员**　维护收集点、车辆、路线、垃圾类型、处置场和报表。

#### 核心功能

- **基础档案**　管理收集点位置、容量、负责人，车辆载重、年检、状态和司机驾驶证。
- **周期计划**　为收集点设置清运频率、默认路线、垃圾类型和预估重量。
- **临时报满**　收集点填写满溢程度、预估量和图片，系统根据紧急度排序。
- **调度派单**　调度员合并同路线收集点，选择车辆、司机、计划时间和处置场。
- **执行记录**　司机按站点记录到达、离开、预估/实际重量和现场图片。
- **处置交接**　记录进场重量、出场重量、净重、处置方式和称重单。
- **异常管理**　对车辆故障、收集点无法进入、重量超载和漏站建立异常并改派。

所有列表使用服务端分页，默认每页 10 条，可切换 20/50 条。切换筛选条件后页码回到第 1 页。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **清运调度台**　采用状态标签与任务列表组合，待办操作固定在行末，批量操作仅在勾选数据后出现。
- **司机任务页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **清运凭证详情**　单独呈现“容量与时效联合调度”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

**移动端适配**

低于 768px 时侧边栏改为抽屉，筛选条件折叠为底部筛选面板，主要按钮固定在安全区域内。移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

取消、拒接和中止必须填原因，执行中任务改派保留原司机记录。派单预估重量不得超过车辆载重，司机当时不得有重叠任务。交接净重与各点实际重量偏差超阈值时进入复核。

- **主流程**　待生成→待派车→已接单→清运中→待确认→已完成。

#### 系统设计

**技术要求**

现场、称重单和异常图片使用上传组件，司机端适配手机。用里程区间、车辆载重和车况进行简单可用性推荐。

#### 可演示的业务场景

**统计与验收**

统计日均清运量、垃圾类型、收集点报满次数、车辆出勤率、准时率、空驶率和异常类型。验收覆盖周期任务、紧急插单、超载校验、时间冲突、中途改派、重量复核和保养禁用。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/013/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 013」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
