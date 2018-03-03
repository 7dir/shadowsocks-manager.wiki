#### Automatically run ss-manager

When running `ssmgr` on s-side, just omit the` -r` argument to remove the `ss-manager` step and run it from` ssmgr`. Of course, the system first needs and installs The corresponding version of shadowsocks Caixing. The default is to run libev version, the encryption method aes-256-cfb:

`` `
ssmgr -c xxx.yml -r
ssmgr -c xxx.yml -r libev
ssmgr -c xxx.yml -r libev: aes-256-gcm
ssmgr -c xxx.yml -r python: aes-256-gcm
`` `

#### Quick Docker deployment using Docker

1. Install Docker
2. Create a configuration file, this assumes the path is / your / config / file / default.yml

    `` `
    type: s
    shadowsocks:
      address: 127.0.0.1:1234
    manager:
      address: 0.0.0.0:5678
      password: 'mypassword'
    db: 'db.sqlite'
    `` `

3. Run

    `` `
    docker run \
        --name ssmgr \
        -idt \
        --restart always \
        -v /your/config/file:/root/.ssmgr \
        --net = host \
        gyteng / ssmgr \
        ssmgr -r libev: aes-256-cfb -c default.yml
    `` `

4. Now you can add nodes in the Web side

#### Customize server display address

Sometimes, the actual address of s end is different from the address you want to display to the user. Assuming that it is `1.1.1.1` and wants to display` 2.2.2.2` to the user, just edit the server on the web and write the address as `1.1 .1.1: 2.2.2.2`, so that the actual communication address at the m-end is the part before the colon, and the part that follows the colon is shown to the user.

#### Use Port Offset

When editing a server, the default Port Offset value is 0, and when it is not 0 (which can be negative), this offset is added to all ports on that node. When you need a machine as two nodes, use this to be able to stagger the port number to avoid conflicts.

#### Custom Home Icon

Add the icon in the configuration file to specify the first page of the picture, you can use the absolute path or just fill in the file name (by default in `~ / .ssmgr`), the recommended image size is 256 x 256

`` `
webgui:
  use: true
  host: '0.0.0.0'
  port: '80'
  site: 'https://yourwebsite.com'
  icon: 'icon.png'
`` `

#### Forward smtp agreement

For some does not support smtp protocol VPS, proxy forwarding method can be transferred to a supported VPS above to send mail, plus a `proxy` parameter:

`` `
email:
  use: true
  type: 'smtp'
  username: 'username'
  password: 'password'
  host: 'smtp.your-email.com'
  proxy: 'socks: //127.0.0.1: 1234 /'
`` `

#### Use CDN

Firebase, for example, first create `firebase.json`:

`` `
{
  "database": {
    "rules": "database.rules.json"
  },
  "hosting": {
    "public": "cdn",
    "headers": [
      {
        "source": "** / *. *",
        "headers": [
          {
            "key": "Access-Control-Allow-Origin",
            "value": "*"
          }
        ]
      }
    ]
  }
}
`` `

Then the corresponding static file into the cdn folder:

`` `
--- firebase.json
\ - cdn --- libs
        \ - public --- views
`` `

Then deploy to firebase, the last in the configuration file with cdn the corresponding path can be:

`` `
webgui:
  use: true
  host: '0.0.0.0'
  port: '80'
  site: 'https://yourwebsite.com'
  cdn: 'https://xxx.xxx.com'
`` `

#### Use JSON format configuration file

If you do not want to use yaml format configuration file, or worry about indentation error, you can use JSON format, the first configuration file to `.json` end, s end like this:

`` `
{
  "type": "s",
  "shadowsocks": {
    "address": "127.0.0.1:4000"
  },
  "manager": {
    "address": "0.0.0.0:4001",
    "password": "123456"
  },
  "db": "ss.sqlite"
}
`` `