# 梓晨流量掘金系统

这是一个基于ThinkPHP框架开发的流量掘金系统。

## 项目结构

```
.
├── 77br.cn/              # 主项目目录
│   ├── application/      # 应用程序代码
│   ├── config/          # 配置文件
│   ├── extend/          # 扩展功能
│   ├── template/        # 模板文件
│   └── thinkphp/        # ThinkPHP框架核心
└── README.md
```

## 功能模块

- 分销系统 (fenxiao)
- 子站管理 (substation)
- 群组管理 (group)
- 支付回调处理 (notify)
- 网站后台管理 (website)

## 技术栈

- PHP
- ThinkPHP 框架
- 支持多种支付方式（微信、支付宝等）
- 二维码生成功能

## 安装说明

1. 配置Web服务器指向 `77br.cn` 目录
2. 导入数据库文件
3. 修改 `config/database.php` 中的数据库配置
4. 设置目录权限
