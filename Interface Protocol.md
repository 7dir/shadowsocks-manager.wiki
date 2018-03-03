# Overview

`ssmgr` uses the shadowsocks manager API to work with python and libev versions. Suppose there are n servers, each server need to install shadowsocks, and then start a `ssmgr` configuration file type column filled s, on behalf of this is shadowsocks front system, and then open a plugin, you can Management of these n servers shadowsocks, as shown below:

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

shadowsocks manager API can refer to [official document] (https://github.com/shadowsocks/shadowsocks/wiki/Manage-Multiple-Users), using UDP protocol, the command is relatively simple to
```
command [: JSON data]
```
Send the order form, can add the port, delete the port, return the flow information. Because of this interface design is too simple, so you need to run a front-end system for more complex, fault-tolerant design.

# ssmgr API

ssmgr way to use TCP socket communication, the interface protocol is as follows:

Send: `[2 bytes message length] [6 bytes time stamp] [instruction] [4 bytes check code]`
Returns: `[2 bytes message length] [instruction]`

## List the port and password on the server

```
send:
{
  command: 'list'
}
return:
[
  {port: 1234, password: '5678'},
  {port: 1235, password: '5678'}
]
```

## Add port

```
send:
{
  command: 'add',
  port: 1234,
  password: 'qwer'
}
return
{
  port: 1234,
  password: 'qwer'
}
```

## delete port

```
send:
{
  command: 'del',
  port: '1234
}
return:
{
  port: '1234
}
```

## change Password

```
send:
{
  command: 'pwd'
  port: 1234,
  password: 'asdfgh'
}
return:
{
  port: 1234,
  password: 'asdfgh'
}
```

## query traffic

```
send:
{
  command: 'flow',
  port: 1234,
  options: {
    startTime: 1489137503258,
    endTime: 1489137603258,
    clear: true
  }
}
return:
[
  {port: 1234, sumFlow: 1234},
  {port: 1235, sumFlow: 1234}
]
```

## query version number

```
send:
{
  command: 'version'
}
return:
{
  version: 0.9.0
}
```

## query connection IP

```
send:
{
  command: 'ip',
  port: 1234
}
return:
[
  '1.1.1.1',
  '2.2.2.2'
]
```