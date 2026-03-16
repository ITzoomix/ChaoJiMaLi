# CloudBase 部署指南

## 前置条件

1. ✅ CloudBase CLI 已安装 (v2.12.7)
2. ⏳ 需要登录 CloudBase 账号

## 部署步骤

### 1. 登录 CloudBase

在项目目录下执行：

```bash
cd c:\Users\RPA101\CodeBuddy\Claw
tcb login
```

这会打开浏览器进行登录授权。登录后选择或创建一个 CloudBase 环境。

### 2. 部署到静态网站托管

登录成功后，执行以下命令部署游戏：

```bash
cd c:\Users\RPA101\CodeBuddy\Claw
tcb hosting deploy index.html /
```

### 3. 部署完成后查看信息

```bash
tcb hosting detail
```

这会显示部署后的访问URL。

### 4. 更新 README.md

部署成功后，将访问URL添加到README.md中：

```markdown
## CloudBase 部署

游戏已部署到 CloudBase，访问地址：
- https://[你的环境ID].service.tcloudbase.com/
```

## 验证部署

访问部署后的URL，确保游戏可以正常运行。

## 常见问题

### Q: 提示未登录？
A: 执行 `tcb login` 重新登录

### Q: 提示环境不存在？
A: 登录后在 CloudBase 控制台创建一个环境，或者使用 `tcb env list` 查看已有环境

### Q: 如何查看部署的文件列表？
A: 执行 `tcb hosting list`

### Q: 如何删除部署的文件？
A: 执行 `tcb hosting delete /index.html`

## 其他有用命令

```bash
# 查看环境列表
tcb env list

# 查看当前环境信息
tcb env info

# 查看帮助
tcb hosting --help
```

## CloudBase 控制台

访问 CloudBase 控制台进行更多操作：
- https://tcb.cloud.tencent.com

在控制台中你可以：
- 查看静态网站托管详情
- 管理文件
- 配置域名
- 查看访问日志
- 配置CDN
