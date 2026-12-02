# QBL 视频会员平台
https://sy4t3jvdruog.xsanao148.com:8521/video/49835.htm
基于 Laravel 11 + Vue 3（Element Plus / Vant 双布局）的视频会员平台。

## 目录结构

```
qbl/
├── server/          # Laravel 11 后端（API + 静态资源服务）
│   ├── app/         # Models / Http\Controllers（Api 前台 + Admin 后台）/ Services
│   ├── database/    # 28 张表迁移 + 种子数据（60+ 视频演示数据）
│   ├── routes/      # api.php（前台契约）、admin.php（管理端）
│   └── public/web/  # 前端构建产物（npm run build 后生成）
├── view/            # 前端工程（Vue3 + Vite，单应用双布局）
│   ├── src/         # 用户端：PC(Element Plus) + H5(Vant) 按 UA 自动切换
│   └── src-admin/   # 管理端 SPA
└── tools/           # QA 测试脚本（API 全功能 / UI 布局 / 浏览器 E2E / 设备适配）
```

## 运行环境

- PHP 8.2（phpstudy，系统 PATH 已配置，`php` 命令即 PHP 8.2.9）
- MySQL 5.7+（本机 3306 端口运行中的 MySQL，root/123456，库 `qbl_new`）
- Node.js 20+

## 启动步骤

```bash
# 1. 初始化数据库（首次）
cd server
php artisan migrate:fresh --seed

# 2. 启动后端（serve_router.php 固定 public 目录并自带静态文件输出，
#    支持 /web/xxx 伪静态深路径；Windows 下 artisan serve 的 cwd 依赖会导路径 404）
php -S 127.0.0.1:8000 serve_router.php

# 3. 前端开发模式（热更新，代理 /api 到 8000）
cd ../view
npm install   # 首次
npm run dev   # http://localhost:5174/web/

# 4. 生产构建（输出到 server/public/web/）
npm run build
# 之后直接访问 http://127.0.0.1:8000/ 或 /web/（伪静态路径，如 /web/panel/new、/web/admin/videos）
```

## 演示账号

| 角色 | 账号 | 密码 | 说明 |
|---|---|---|---|
| 用户 | test@qbl.com | 123456 | 演示用户 |
| 用户 | demo@qbl.com | 123456 | 带 1000 钻石 |

| 管理员 | admin@qbl.com | admin123 | 管理后台 /web/admin/ |

- 注册无需验证码；找回密码、绑定手机/邮箱使用验证码（本地 mail 为 log 驱动，开发模式下接口响应含 `debug_code` 字段可直接回填）
- 支付：模拟收银台（创建订单后 mock-pay 一键成功），支付宝/微信为演示选项
- 视频源：本地占位样片 `/storage/videos/sample1.mp4`，管理端可上传真实视频

## 功能清单

用户端：注册登录、找回密码、绑定手机/邮箱、密保问题、账号注销、个人空间、
首页多板块（轮播/新片速递/限免/猜你喜欢/热播/付费精选）、两级分类（下拉菜单+筛选条，一级含全部二级影片）/专题/合集/女优/标签、
搜索（视频/合集/用户+排序）、播放（VIP 拦截/试看截断/播放量/实时人数）、收藏/历史、
钻石充值（模拟支付）、视频VIP（5 档套餐+购片折扣）、付费视频/合集购买、
钱包流水、购买记录、消息中心（5 类+未读+全部已读）、客服留言、加盟申请、协议页、深浅色主题、
PC/H5 按浏览器 UA 自动适配。

管理端：仪表盘、视频管理（上传/编辑/上下架）、分类/女优/专题/合集管理、VIP套餐/充值档位、
广告位、首页面板排序、全站通知、用户管理（封禁/改钻石）、协议编辑、加盟申请处理、订单查询。

直播功能未开发（按需求剔除）。
# huangxiaojie
