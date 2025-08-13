# 智能财报评估系统

## 项目概述
基于同花顺金融大数据和Hithink大模型的智能财报评估系统

## 团队成员
- LHW: 项目管理 & 架构设计
- NHN: 数据采集 & 爬虫开发  
- ZYS: AI算法 & 模型开发
- LGQ: 后端开发 & 系统集成
- RPY: 前端开发 & UI设计

## 项目结构
intelligent-financial-system/
├── backend/                 # 后端API服务
├── frontend/               # 前端React应用
├── data-crawler/          # 数据爬虫模块
├── ai-models/             # AI算法模块
├── docs/                  # 项目文档
├── config/                # 配置文件
├── scripts/               # 部署脚本
└── tests/                 # 测试代码
## 快速开始
```bash
# 克隆项目
git clone https://github.com/你的用户名/intelligent-financial-system.git
cd intelligent-financial-system

# 安装依赖
pip install -r requirements.txt

# 启动服务
docker-compose up -d
## 第一次提交代码

### 1. 添加文件到暂存区
1. 在PyCharm中，右键项目根目录
2. 选择 `Git` → `Add to VCS`
3. 或者使用快捷键：`Ctrl+Alt+A`（Windows）/ `Cmd+Alt+A`（Mac）

### 2. 提交代码
1. 快捷键：`Ctrl+K`（Windows）/ `Cmd+K`（Mac）
2. 或者：`VCS` → `Commit...`
3. 在提交窗口中：
   - 选择要提交的文件（通常全选）
   - 输入提交信息：`Initial project setup with directory structure`
   - 点击 `Commit`

### 3. 推送到远程仓库
1. 快捷键：`Ctrl+Shift+K`（Windows）/ `Cmd+Shift+K`（Mac）
2. 或者：`VCS` → `Git` → `Push...`
3. 在推送窗口中点击 `Push`

## PyCharm Git操作界面说明

### 1. Version Control工具窗口
- 位置：PyCharm底部的 `Version Control` 标签
- 功能：查看提交历史、分支管理、文件变更

### 2. 常用Git操作快捷键
Ctrl+K / Cmd+K          提交代码
Ctrl+Shift+K / Cmd+Shift+K   推送代码
Ctrl+T / Cmd+T          拉取代码
Ctrl+Alt+A / Cmd+Alt+A   添加到VCS
Ctrl+Alt+Z / Cmd+Alt+Z   回滚更改
### 3. 分支操作
1. 点击PyCharm右下角的分支名称
2. 选择：
   - `New Branch...` 创建新分支
   - `Checkout...` 切换分支
   - `Merge...` 合并分支

## 团队协作设置

### 1. 邀请团队成员
1. 在GitHub/GitLab仓库页面
2. 点击 `Settings` → `Collaborators`
3. 添加团队成员的用户名或邮箱

### 2. 设置分支保护规则
1. `Settings` → `Branches`
2. 添加分支保护规则：
   - 分支名：`main` 或 `master`
   - 勾选：`Require pull request reviews before merging`

### 3. 创建开发分支
```bash
# 在Terminal中执行
git checkout -b develop
git push -u origin develop

# 为每个成员创建feature分支
git checkout -b feature/nhn-crawler
git checkout -b feature/zys-ai  
git checkout -b feature/lgq-backend
git checkout -b feature/rpy-frontend
问题排查
1. Git未安装
错误提示：Cannot run program "git"
解决方法：

Windows: 下载安装 Git for Windows
Mac: 安装 Xcode Command Line Tools 或使用 Homebrew
Linux: sudo apt-get install git

2. 权限问题
错误提示：Permission denied (publickey)
解决方法：

生成SSH密钥：ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
添加公钥到GitHub/GitLab账户

3. 分支冲突
解决方法：

VCS → Git → Resolve Conflicts...
在冲突解决窗口中手动合并
标记为已解决并提交

最佳实践建议
1. 提交信息规范
feat: 添加新功能
fix: 修复bug
docs: 更新文档
style: 代码格式调整
refactor: 代码重构
test: 添加测试
chore: 构建或辅助工具的变动
2. 文件组织

每个模块放在独立文件夹
配置文件统一放在config/
文档放在docs/
测试代码放在tests/

3. 定期同步

每天开始工作前：git pull origin main
功能开发完成后：创建Pull Request
定期合并主分支到功能分支.
