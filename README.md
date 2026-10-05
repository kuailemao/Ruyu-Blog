# 博客介绍

## 鸣谢

该开源项目fork自[Ruyu-Blog](https://github.com/kuailemao/Ruyu-Blog)  
该项目的webdav服务基于[webdav](https://github.com/hacdias/webdav)  
该项目邮件功能基于[Docker Mailserver](https://docker-mailserver.github.io/docker-mailserver/edge/)

## 运行环境

### 后端

|   名称   | 环境  |
| :------: | :---: |
|  MySQL   |  8.0  |
|  Redis   | 7.2.3 |
| RabbitMQ | 最新  |
|  minio   | 最新  |
|   JDK    |  17   |

### 前端

| 名称 |  环境   |
| :--: | :-----: |
| pnpm | 8.12.0  |
| node | 16.17.0 |

## 技术介绍

**前台前端（博客）：** Vue3 + Pinia +  Vue Router + TypeScript + Axios + Element Plus + Echarts……

**后台启动（管理）：** Vue3 + Pinia +  Vue Router + TypeScript + Axios + Antdv Pro + Ant Design Vue……

**后端：** JDK17 + SpringBoot3 + SpringSecurity + Mysql + Redis + Quartz  + RabbitMQ + Minio + Mybatis-Plus + Nginx + Docker……

**其他：** Gitee、Github 第三方登录

### 推荐

> 最低 2 核 4 G

**服务器厂商：** 雨云

**系统：** **ubunt**

**前端\后端：** Docker

## 后续计划

- [ ] 实现后台导入导出
- [ ] 后台图片资源管理模块
- [ ] 后台首页数据大屏
- [ ] 后台图片资源管理
- [ ] 后端的开发环境不友善
- [ ] 将webdav变为可选项
- [ ] 将网站更嗨为https协议（任然保留http）
- [ ] 修改依赖漏洞

## 项目问题

- [ ] blog容器承担网关的功能需要解耦
- [ ] 博客管理系统的位置分类刷新不及时
