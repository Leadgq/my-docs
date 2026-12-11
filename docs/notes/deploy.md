# 命令

## 压缩

```bash

tar --exclude=node_modules --exclude=dist --exclude=.env --exclude=.git -czf deploy-prisma.tar.gz backend frontend deploy README.md .npmrc

```

## 链接ssh

```bash
ssh -i "$env:USERPROFILE\.ssh\livekit_learning" root@8.153.182.126
```

## 创建目录

```bash
mkdir -p /www/wwwroot/my-project

```

## 检查端口

```bash
whoami
node -v
npm -v   // 这两个使用有？
// 检查这两个端口是否被占用、你需要看当前端口是否备用了
ss -lnt | grep -E ':(3001|8082)\b'
```

## 上传

``` bash
scp -i "$env:USERPROFILE\.ssh\livekit_learning" deploy-prisma.tar.gz root@8.153.182.126:/www/wwwroot/my-project/
```

含义: 使用个人密钥将这个tar文件进行传输，传入到8.153.182.126这个服务器的/www/wwwroot/my-project/文件夹下
deploy-prisma.tar.gz 这个可以改成任意名字

当然这个操作，你可以手动传入服务器，然后手动解压

## 解压

```bash
# 1. 进入压缩包所在的目录（把路径换成你的实际路径）
cd /www/wwwroot/my-project

# 2. 解压到当前目录
tar -xzf deploy-prisma.tar.gz

```

## 创建数据库

![创建数据库](/images/dataBase.png)

来到宝塔的数据库页面，添加这些必要的参数

## 下载依赖并测试项目是否可以运行

进入你的后端项目位置，例如

![创建数据库](/images/runBack.png) 点击终端

## 配置数据库连接地址

```bash

cd /www/wwwroot/my-project/backend
cp .env.example .env
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

## 打开配置文件

```bash
nano .env
```

## 修改配置

```yaml
HOST=127.0.0.1
PORT=3001
DATABASE_URL="mysql://刚才数据库添加名称:你的数据库密码@127.0.0.1:3306/那个数据库"
JWT_SECRET=刚才生成的随机字符串
```

```bash
# 先下载依赖
npm ci --include=dev --registry=https://registry.npmmirror.com --no-audit --no-fund
# 打包
npm run build

npm run start:prod
```

现在项目启动起来了，随后停止本项目的运行，去宝塔管理

![创建数据库](/images/PM2.png) 点击终端

 /www/wwwroot/deploy-prisma-learning/backend/dist/main.js  :启动文件指向你的dist

/www/wwwroot/deploy-prisma-learning/backend    运行目录指向你的后端
