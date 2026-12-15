# 基于SpringBoot+Vue的校园外卖配送系统的设计与实现

**项目编号** `A-153`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-153，基于SpringBoot+Vue的校园外卖配送系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个校园外卖配送平台，旨在整合校内餐饮资源，为师生提供高效、便捷的订餐与配送服务。系统采用SpringBoot + MyBatis + Vue3 + Element Plus技术栈，前后端分离架构。

为管理员提供订单、用户、菜品、商家、角色、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统管理员，管理整个平台，包括用户、商家、订单、数据统计等。
- **商家(merchant)**　餐厅/商家，管理自己的店铺、菜品、订单。
- **用户(user)**　普通用户（学生/教师），浏览菜品、下单、评价。
- **配送员(rider)**　骑手/配送员，接单配送。

#### 核心功能

查看所有用户列表（分页、搜索）。

- **注意**　在菜单管理和分配菜单中隐藏"菜单管理"选项。

近7天用户增长趋势（折线图）。

**店铺管理**

查看/编辑店铺信息（名称、地址、营业时间、店铺图片、简介）。设置营业状态（营业中/休息中）。

- **菜品字段**　名称、价格、原价、分类、图片、描述、销量、库存、状态。

**订单管理**

查看本店订单列表（分页、搜索）。提交订单（选择收货地址、备注）。

用户注册（用户名、密码、手机号）。

对已完成订单进行评价（评分+文字）。

**个人信息管理**

修改个人信息（昵称、手机号、邮箱等）。上传/更换头像（右上角同步显示）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　角色名称 / 角色标识 / 角色描述 / 状态(1启用 0禁用) / 创建时间 / 更新时间。

- **展示列**　父菜单ID / 菜单名称 / 路由路径 / 组件路径 / 菜单图标 / 排序 / 是否可见(1是 0否) / 创建时间。

- **展示列**　关联用户ID / 店铺名称 / 店铺logo / 店铺地址 / 经度 / 纬度 / 联系电话 / 店铺简介。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，15 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/02.jpg)

[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/03.jpg)
[![演示视频 00:35](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/04.jpg)

[![演示视频 01:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/05.jpg)
[![演示视频 01:30](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/06.jpg)

[![演示视频 01:48](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/07.jpg)
[![配送员管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/08.jpg)

[![配送订单管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/09.jpg)
[![取消配送管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-153/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-153」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
