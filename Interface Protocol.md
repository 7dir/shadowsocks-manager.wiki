# 概览

`ssmgr` 利用 shadowsocks 的 manager API 工作，支持 python 和 libev 版本。假设有 n 台服务器，每台服务器上均需要安装 shadowsocks，然后启动一个`ssmgr`，配置文件里的 type 一栏填上 s，代表这是 shadowsocks 的前置系统，然后再开启一个 plugin，即可管理这 n 台服务器上的 shadowsocks 了，如下图所示：

```
+-------------+    +-------------+       +------+
| Shadowsocks |    | Shadowsocks |  ...  |      |
| manager API |    | manager API |       |      |
+-------------+    +-------------+       +------+
       |                 |                  |
       |                 |                  |
+-------------+    +-------------+       +------+
| ssmgr       |    | ssmgr       |  ...  |      |
| with type s |    | with type s |       |      |
+-------------+    +-------------+       +------+
       |                 |                  |
       +------------+----+--------  ...  ---+
                    |
                    |
             +---------------+
             | ssmgr plugins |
             |  with type m  |
             +---------------+
```

# Shadowsocks manager API

shadowsocks 的 manager API 可以参考[官方文档](https://github.com/shadowsocks/shadowsocks/wiki/Manage-Multiple-Users)，采用 UDP 协议，指令比较简单，以
```
command[: JSON data]
```
的格式发送指令，即可添加端口、删除端口、返回流量信息。由于这个接口设计过于简单，所以需要运行一个前置系统用于更加复杂、容错的设计。

# ssmgr API

ssmgr 之间采用 TCP socket 的方式通讯，接口协议如下：

发送：`[2字节 消息长度][6字节时间戳][指令][4字节 校验码]`  
返回：`[2字节 消息长度][指令]`

## 列出服务器上的端口和密码

```
发送：
{
  command: 'list'
}
返回：
[
  { port: 1234, password: '5678'},
  { port: 1235, password: '5678'}
]
```

## 添加端口

```
发送：
{
  command: 'add',
  port: 1234,
  password: 'qwer'
}
返回
{
  port: 1234,
  password: 'qwer'
}
```

## 删除端口

```
发送：
{
  command: 'del',
  port: '1234
}
返回：
{
  port: '1234
}
```

## 修改密码

```
发送：
{
  command: 'pwd'
  port: 1234,
  password: 'asdfgh'
}
返回：
{
  port: 1234,
  password: 'asdfgh'
}
```

## 查询流量

```
发送：
{
  command: 'flow',
  port: 1234,
  options: {
    startTime: 1489137503258,
    endTime: 1489137603258,
    clear: true
  }
}
返回：
[
  { port: 1234, sumFlow: 1234 },
  { port: 1235, sumFlow: 1234 }
]
```

## 查询版本号

```
发送：
{
  command: 'version'
}
返回：
{
  version: 0.9.0
}
```

## 查询连接IP

```
发送：
{
  command: 'ip',
  port: 1234
}
返回：
[
  '1.1.1.1',
  '2.2.2.2'
]
```