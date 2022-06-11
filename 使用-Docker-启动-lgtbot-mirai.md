# 使用 Docker 启动 lgtbot-mirai

## 1 名词解释

- [mirai](https://github.com/mamoe/mirai)：一个在全平台下运行，提供 QQ Android 协议支持的高效率机器人库
- [mirai-console-loader(mcl)](https://github.com/iTXTech/mirai-console-loader)：一个模块化、轻量级且支持完全自定义的 mirai 加载器
- [mirai-api-http](https://github.com/project-mirai/mirai-api-http)：提供 HTTP API 供所有语言使用 mirai 的 mcl 插件
- [mirai-cpp](https://github.com/cyanray/mirai-cpp)：实现了 mirai-api-http 定义的 HTTP API 的 C++ SDK，用于和 mirai-api-http 进行通信。

总体来说，mirai 只是一个机器人协议库。mcl 在 mirai 基础上做了一层封装，让开发者可以实现插件，控制机器人行为。

而 mirai-api-http 是 mcl 的其中一个插件，它支持通过 http 的方式，让远程客户端可以和 mirai-api-http 服务端通信，以控制机器人行为。无论何种编程语言，只要实现了 mirai-api-http 定义的 HTTP API，即可与 mirai-api-http 服务端交互，摆脱了对特定语言的依赖。

本项目所基于的 mirai-cpp，就是一种使用 C++ 语言编写的 SDK。

## 2 准备流程

*这部分工作，**只需要执行一次即可**。第二次尝试启动 lgtbot-mirai 时，不需要执行本章步骤。*

### 2.1 Docker 的安装

**步骤一：安装 Docker**

[这篇文章](https://yeasy.gitbook.io/docker_practice/install) 介绍了各种环境下的 Docker 安装方式，本文将不再赘述。

如果遇到困难，您也可以参考 [Docker 官方安装指南](https://docs.docker.com/get-docker/)。

### 2.2 Docker 镜像下载

**步骤二：执行 `docker pull slontia/mirai-mcl-http:latest slontia/lgtbot-mirai:latest`**

lgbot-mirai 项目依赖于两个 Docker 镜像，您可以在控制台通过如下方式安装：

其中，`mirai-mcl-http` 是 mirai-api-http 服务端容器，`lgtbot-mirai` 是 lgtbot-mirai 客户端容器。

### 2.3 新建虚拟网络

**步骤三：执行 `docker network create -d bridge mirai-net`**

新建一个名称为 `mirai-net` 的网络，用于两个 Docker 镜像之间通信。

执行结果：

```
$ docker network create -d bridge mirai-net
Emulate Docker CLI using podman. Create /etc/containers/nodocker to quiet msg.
mirai-net
```

如果您之前曾创建过名称为 `mirai-net` 的网络，可能会报如下错误，忽略即可：

```
$ docker network create -d bridge mirai-net
Error response from daemon: network with name mirai-net already exists
```

## 3 启动流程

### 3.1 启动 `mirai-mcl-http` 容器

#### 3.1.1 启动容器

**步骤一：执行 `docker run -it --rm --name mirai --network mirai-net slontia/mirai-mcl-http:latest`**

其中，`--name mirai` 将容器命名为 `mirai`，同时它也代表着这个容器的网络 IP；`--network mirai-net` 将容器和 `mirai-net` 网络绑定到了一起。

#### 3.1.2 配置 host

启动后，会进入到这个配置界面中：

``` yml
## 配置文件中的值，全为默认值                                                                                           
                                                                                                                                                    
## 启用的 adapter, 内置有 http, ws, reverse-ws, webhook                                                                 
adapters:                                                                                                               
  - http                                                                                                                
  - ws                                                                                                                  
                                                                                                                        
## 是否开启认证流程, 若为 true 则建立连接时需要验证 verifyKey                                                           
## 建议公网连接时开启                                                                                                   
enableVerify: true                                                                                                      
verifyKey: 052c35514                                                                                                   
                                                                                                                        
## 开启一些调式信息                                                                                                     
debug: false                                                                                                            
                                                                                                                        
## 是否开启单 session 模式, 若为 true，则自动创建 session 绑定 console 中登录的 bot                                     
## 开启后，接口中任何 sessionKey 不需要传递参数                                                                         
## 若 console 中有多个 bot 登录，则行为未定义                                                                           
## 确保 console 中只有一个 bot 登陆时启用                                                                               
singleMode: false                                                                                                       
                                                                                                                        
## 历史消息的缓存大小                                                                                                   
## 同时，也是 http adapter 的消息队列容量                                                                               
cacheSize: 4096                                                                                                         
                                                                                                                        
## adapter 的单独配置，键名与 adapters 项配置相同                                                                       
adapterSettings:                                                                                                        
  ## 详情看 http adapter 使用说明 配置                                                                                  
  http:                                                                                                                 
    host: localhost                                                                                                     
    port: 8080                                                                                                          
    cors: ["*"]                                                                                                         
                                                                                                                        
  ## 详情看 websocket adapter 使用说明 配置                                                                             
  ws:                                                                                                                   
    host: localhost                                                                                                     
    port: 8080                                                                                                          
    reservedSyncId: -1
```

这里只有一个配置项，是您必须要修改的，它就是 host。为了能够和外部的 `lgtbot-mira` 容器通信，您需要把 `localhost` 改为 `host`。

**步骤二：按 `:` 键后，会弹出命令输入栏，此时执行 `%s/localhost/mirai/g` 即可完成修改**

修改后，下面的配置项变为了：

``` yml
## adapter 的单独配置，键名与 adapters 项配置相同                                                                       
adapterSettings:                                                                                                        
  ## 详情看 http adapter 使用说明 配置                                                                                  
  http:                                                                                                                 
    host: mirai                                                                                                         
    port: 8080                                                                                                          
    cors: ["*"]                                                                                                         
                                                                                                                        
  ## 详情看 websocket adapter 使用说明 配置                                                                             
  ws:                                                                                                                      
    host: mirai                                                                                                                                     
    port: 8080                                                                                                             
    reservedSyncId: -1 
```

如果您对 mirai-http-api 有一些了解，您也可以尝试继续修改其他的配置项。

配置完成后，退出配置界面。

**步骤三：按 `:` 键后，会弹出命令输入栏，此时执行 `wq` 即可退出**

#### 3.1.3 启动成功

随后，mirai-http-api 服务端开始启动，当输出如下信息时，说明启动成功：

```
2022-06-11 06:49:13 I/Mirai HTTP API: ********************************************************
2022-06-11 06:49:13 I/http adapter: >>> [http adapter] is listening at http://mirai:8080
2022-06-11 06:49:13 I/ws adapter: >>> [ws adapter] is listening at ws://mirai:8080
2022-06-11 06:49:13 I/Mirai HTTP API: Http api server is running with verifyKey: 052c35514
2022-06-11 06:49:13 I/Mirai HTTP API: adaptors: [http,ws]
2022-06-11 06:49:13 I/Mirai HTTP API: ********************************************************
```

### 3.2 登录 QQ 账号

**步骤四：执行 `login [QQ号] [密码]`，并完成验证。** 例如：`login 7966120954 unv67hUVr78VFT`（这里的 QQ 账号和密码都是我瞎编的）

执行之后，有一定概率，会触发登录验证。笔者在登录时，遇到过「滑块解锁」和「登录验证」两种验证需求，需要结合日志提示做不同的判断。

#### 3.2.1 滑块解锁

输出 **「Captcha link: xxxxxx」** 的内容，说明需要进行 **「滑块解锁」**。

```
> login 7966120954 unv67hUVr78VFT
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] ???????, ?????????????????, ???????? ticket
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] Slider captcha required. Please solve the captcha with following link. Type ticket here after completion.
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] @see https://github.com/project-mirai/mirai-login-solver-selenium
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] @see https://docs.mirai.mamoe.net/mirai-login-solver-selenium/
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] ???? TxCaptchaHelper ??? TxCaptchaHelper ???????
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] Or type `TxCaptchaHelper` to resolve slider captcha with TxCaptchaHelper.apk
2022-06-11 06:59:30 I/Bot.7966120954: [SliderCaptcha] Captcha link: https://ssl.captcha.qq.com/template/wireless_mqq_captcha.html?style=simple&aid=16&uin=7966120954&sid=7150689227404229970&cap_cd=b_1kKX6MFSLepeG8Z85xxoi5h0tPsG7Vxt97K2a2aeyi33qFFBt5lg**&clientype=1&apptype=2
06:59:30 LOGIN> 
LOGIN>  > 
```

解锁流程，需要依赖于您的智能手机，请准备好您的手机。[官方网站](https://docs.mirai.mamoe.net/mirai-login-solver-selenium/)针对 Android 和 iOS 两平台，提供了不同的解决方式，具体验证方式，本文不做赘述。

最终，您将会得到一串 ticket，如 `t03ENyc6FZq1JFFTotBW2D71Ojg_rYmDW_APegJDcYxb-2u4wDbxYDRRHB6bUT03qCsCA2atIgDMHMsWzZm1cWKegYRwObSvhRX5xdDxheA8LeVyIujABfkWx6U9NTJgLkx`。**将这个 ticket 拷贝到 `LOGIN>  >` 后面并回车，即可完成验证。**

#### 3.2.2 登录验证

输出 **「Account verification required by the server. Please open xxxxxx」** 的内容，说明需要进行 **「登录验证」**。

```
06:59:30 LOGIN>
LOGIN>  > t03ENyc6FZq1JFFTotBW2D71Ojg_rYmDW_APegJDcYxb-2u4wDbxYDRRHB6bUT03qCsCA2atIgDMHMsWzZm1cWKegYRwObSvhRX5xdDxheA8LeVyIujABfkWx6U9NTJgLkx
2022-06-11 07:01:51 I/Bot.7966120954: [SliderCaptcha] ?????...
2022-06-11 07:01:51 I/Bot.7966120954: [SliderCaptcha] Submitting...
2022-06-11 07:01:52 I/Bot.7966120954: [UnsafeLogin] ?????????????????????? QQ ????? https://ti.qq.com/safe/verify?_wv=2&_wwv=128&envfrom=device-lock&uin=7966120954&sig=48MRDo6OiCRrCHzJ7nQRRS8VyfCWhZNYn7csXYJD%2F6rwPPGCwA6sNC5cUJaD1Ru3x7vcg7722YDdAQcS9q91hk1D3AZbQnNMUpXBr8YufrN%2BuuHLIGXvndhW0qsXneoZ ?????????????
2022-06-11 07:01:52 I/Bot.7966120954: [UnsafeLogin] Account verification required by the server. Please open https://ti.qq.com/safe/verify?_wv=2&_wwv=128&envfrom=device-lock&uin=7966120954&sig=48MRDo6OiCRrCHzJ7nQRRS8VyfCWhZNYn7csXYJD%2F6rwPPGCwA6sNC5cUJaD1Ru3x7vcg7722YDdAQcS9q91hk1D3AZbQnNMUpXBr8YufrN%2BuuHLIGXvndhW0qsXneoZ in QQ browser and complete challenge, then type anything here to submit.
07:01:52 LOGIN> 
LOGIN>  > 
```

这个验证流程比较简单，访问提示的链接，随后您可以选择「扫描登录」或者「密码登录」，无论哪种都可以。在浏览器登录完成后，回到终端这边，**直接回车，即可完成验证**。

#### 3.2.3 登录成功

看到「Bot login successful.」的提示，即可认为登录成功。此时，您可以从屏幕上实时看到其他账号向该 QQ 账号发送的消息。

```
07:01:52 LOGIN> 
LOGIN>  > 
2022-06-11 07:02:50 I/Bot.7966120954: [UnsafeLogin] ?????...
2022-06-11 07:02:50 I/Bot.7966120954: [UnsafeLogin] Submitting...
2022-06-11 07:02:51 I/Bot.7966120954: Login successful
2022-06-11 07:02:51 I/Bot.7966120954: Saved account secrets to local cache for fast login.
2022-06-11 07:02:51 I/Bot.7966120954: Login successful.
2022-06-11 07:02:56 V/Bot.7966120954: Event: BotOnlineEvent(bot=Bot(7966120954))
2022-06-11 07:02:56 I/Bot.7966120954: Bot login successful.
```

到此为止，`mirai-mcl-http` 容器已经启动成功，您可以退出了。

**步骤五：先后按下 `<Ctrl+p>` 和 `<Ctrl+q>`，即可退出容器。**

退出后，您可以通过 `docker ps` 看到刚刚启动的容器：

```
$ docker ps
CONTAINER ID   IMAGE                           COMMAND                  CREATED             STATUS             PORTS     NAMES
8e46f5f65504   slontia/mirai-mcl-http:latest   "/bin/sh -c 'sed -i …"   About an hour ago   Up About an hour             mira
```

### 3.3 启动 `lgtbot-mirai` 容器

*注：这里所有用 `${...}` 包裹的内容，是需要您进行填充的。*

#### 3.3.1 创建数据文件

*如果您已经创建过文件（即已有 `${db_path}/lgtbot_data.db` 文件），则可以跳过该步骤。*

您需要决定一个路径 `${db_path}`，存放 lgtbot-mirai 的对战数据。这样一来，下次再启动机器人的时候，数据也不会丢失。笔者将数据目录放在 `/Users/slontia/` 目录。

**步骤六：执行 `touch ${db_path}/lgtbot_data.db`。** 即笔者执行的是 `touch /Users/slontia/lgtbot_data.db`。

执行完成后，可以看到 `${db_path}` 目录下多了一个 `lgtbot_data.db` 的空文件。

#### 3.3.2 启动容器

**步骤七：执行 `docker run -it --rm --name lgtbot --network mirai-net -v ${db_path}/lgtbot_data.db:/lgtbot_data.db slontia/lgtbot-mirai:latest --qq=${qq} --auth=${auth} --allow_temp=0 --ip=mirai --port=8080 --thread=1 --admins=${admin_qq_list} --db_path /lgtbot_data.db`。** 笔者实际执行的是 `docker run -it --rm --name lgtbot --network mirai-net -v /Users/liuchang/lgtbot_data.db:/lgtbot_data.db slontia/lgtbot-mirai:latest --qq=7966120954 --auth=052c35514 --allow_temp=0 --ip=mirai --port=8080 --thread=1 --admins=654867229,489103652 --db_path /lgtbot_data.db`

这个指令比较复杂，我们做一下拆分。需要您完成替换的部分，请留意：

- `-v ${db_path}/lgtbot_data.db:/lgtbot_data.db`：这里的含义是，将您刚刚创建的 `lgtbot_data.db` 文件「挂载」到容器中（`${db_path}` 就是存放 `lgtbot_data.db` 文件的路径）
- `--qq=${qq}`：机器人的 QQ 账号，就是「3.2 登录 QQ 账号」一节中您所登录的 QQ 账号
- `--auth=${auth}`：验证码，也就是「3.1.2 配置 host」一节中 `verifyKey` 字段内容，您也可以在「3.1.3 启动成功」一节的输出中看到这个验证码。
- `--admins=${admin_qq_list}`：这是个可选项，表示管理员 QQ 账号列表（管理员可以中断游戏，并查看所有玩家的战绩情况）。多个管理员 QQ 账号用 `,` 号分割，**不要**加空格。

#### 3.3.3 启动成功

当看到「Bot Working...」字样时，即说明 `lgtbot-mirai` 容器已经启动成功，您可以退出了。

**步骤八：先后按下 `<Ctrl+p>` 和 `<Ctrl+q>`，即可退出容器。**

退出后，您可以通过 `docker ps` 看到，又多了一个容器：

```
$ docker ps
CONTAINER ID   IMAGE                           COMMAND                  CREATED         STATUS         PORTS     NAMES
e0d0aa4e9006   slontia/lgtbot-mirai:latest     "./lgtbot-mirai --qq…"   5 seconds ago   Up 4 seconds             lgtbot
8e46f5f65504   slontia/mirai-mcl-http:latest   "/bin/sh -c 'sed -i …"   2 hours ago     Up 2 hours               mirai
```

## 4 结语

到此为止，lgtbot-mirai 的启动流程全部结束，感谢您对 LGTBot 项目的支持。

在启动过程中，您所遇到的任何问题，都可以通过 GitHub 的 issue 功能发布，我会尽快答复给您。我也同样欢迎您通过我的 QQ 账号（654867229）与我直接联系。