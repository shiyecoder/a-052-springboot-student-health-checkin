# 基于SpringBoot+vue的web端大学生健康打卡与运动管理系统

**项目编号** `A-052`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-052，基于SpringBoot+vue的web端大学生健康打卡与运动管理系统」。具体材料以回复为准。

## 项目简介

源于当前大学生群体中存在的健康监测不规律、运动习惯难坚持等问题，以及学校对学生健康状况缺乏实时掌握、难以有效引导学生健康生活的现实需求，尤其在疫情防控常态化背景下，学校对学生日常健康数据的收集与管理需求更为迫切。

为管理员提供用户、角色、记录、盘点、通知、Exercisegoal等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员（admin）**　系统管理、数据统计、内容管理、用户管理。
- **学生（student）**　健康打卡、运动记录、查看报告、个人中心。

#### 核心功能

搭建一个便捷的健康管理平台，让大学生能轻松完成每日健康信息打卡，记录运动情况，同时帮助学校及时获取学生健康数据，了解学生运动状态。

**项目意义**

帮助大学生培养规律的健康监测与运动习惯，提升自身健康素养。为学校开展健康管理工作、制定体育活动计划提供数据支撑。助力学校构建更完善的学生健康服务体系，推动校园健康文化建设。

**个人信息管理**

修改个人信息（姓名、手机、邮箱、班级等）。上传/修改头像（头像同步显示在右上角）。

**数据统计仪表盘（首页）**

今日打卡人数统计（数字卡片）。运动目标完成率（进度图/仪表盘图）。

**健康管理**

- **健康打卡记录列表**　查看所有学生的打卡记录，支持按姓名、日期、健康状态搜索，分页显示。
- **异常数据预警**　体温异常（≥37.3°C）的打卡记录列表，支持搜索、分页。

**运动管理**

- **运动记录列表**　查看所有学生的运动记录，支持按姓名、运动类型、日期搜索，分页。
- **运动目标列表**　查看所有学生的运动目标及完成情况，分页。
- **运动记录**　添加运动记录（运动类型、时长、距离、消耗热量），记录列表，分页。
- **运动目标**　设定运动目标（目标类型、目标值、起止日期），目标列表，分页。

- **防护指南管理**　增删改查健康防护指南（标题、内容、分类、图片上传），分页。

发布通知（标题、内容、接收对象）。

**系统管理**

- **用户管理**　用户列表、新增、编辑、删除、重置密码，分页。
- **角色管理**　角色列表、新增、编辑、删除，为角色分配菜单权限。
- **菜单管理**　菜单树形列表、新增、编辑、删除（隐藏，不在侧边栏显示）。

**健康打卡**

每日健康信息填报（体温、健康状态、症状描述、是否咳嗽、是否疲劳、所在位置）。打卡记录列表（查看个人历史打卡记录），分页。

**健康报告**

个人健康打卡统计（近7天/30天打卡记录）。个人运动数据统计（运动时长、距离趋势图）。

浏览健康防护指南列表，分页。

- **展示列**　用户ID / 体温 / 健康状态（0-异常 1-正常） / 症状描述 / 是否咳嗽（0-否 1-是） / 是否疲劳（0-否 1-是） / 所在位置 / 打卡时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 01:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-052/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-052」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
