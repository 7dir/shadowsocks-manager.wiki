This article describes the basic usage of the webgui plug-in.

# Install

1. Install `shadowsocks-libev`

2. Install `Node.js` 6. *

    It is recommended to use the [nodesource] (https://github.com/nodesource/distributions) inside the installation

Install ssmgr

    `npm i -g shadowsocks-manager`

# Use

Suppose there are 3 VPS, ip address is:

`` `
1.1.1.1
2.2.2.2
3.3.3.3
`` `

1. On each machine to start `shadowsocks`, you need to specify the manager address, start monitoring this udp port:

    `ss-manager -m aes-256-cfb -u --manager-address 127.0.0.1: 4000`

2. In each machine `~ / .ssmgr` path to create a new configuration file` ss.yml`, as follows:

    `` `
    type: s

    shadowsocks:
      address: 127.0.0.1:4000
      # Here addresses and ports need to keep up with the --manager-address parameters consistent with the above udp port
    manager:
      address: 0.0.0.0:4001
      # The address parameter allows the program to listen to a tcp port for receiving control commands sent by webgui
      password: '123456'
    db: 'ss.sqlite'
    `` `

3. In each machine start `ssmgr`:

    `ssmgr -c ss.yml`

4. Then use the webgui plugin, this part can be one of the three machines running, you can run at other locations, this article assumes that the machine running on `1.1.1.1`, first in the path` ~ / .ssmgr `Add the configuration file` webgui.yml`:

    `` `
    type: m

    manager:
      address: 1.1.1.1:4001
      password: '123456'
      # This part of the port and password need to keep up with the manager parameters in the previous step to connect type s part of the listening tcp port
    plugins:
      flowSaver:
        use: true
      user:
        use: true
      account:
        use: true
      macAccount:
        use: true
      email:
        use: true
        type: 'smtp'
        username: 'username'
        password: 'password'
        host: 'smtp.your-email.com'
        # This part of the mailbox and password is used to send registration verification mail, reset password mail
      webgui:
        use: true
        host: '0.0.0.0'
        port: '80'
        site: 'http://yourwebsite.com'
        # cdn: 'http://xxx.com' # Static resource cdn address can be omitted
        # icon: 'icon.png' # Custom home page icon, the default path ~ / .ssmgr can be omitted
        # googleAnalytics: 'UA-xxxxxxxx-x' # Google Analytics ID can be omitted
        gcmSenderId: '456102641793'
        gcmAPIKey: 'AAAAGzzdqrE: XXXXXXXXXXXXXX'
      webgui_telegram: / / telegram robot configuration, can be omitted
        use: true
        token: '191374681: AAw6oaVPR4nnY7T4CtW78QX-Xy2Q5WD3wmZ'
      alipay:
        # If you do not use Alipay, this can be removed
        use: true
        appid: 2015012108272442
        notifyUrl: 'http://yourwebsite.com/api/user/alipay/callback'
        merchantPrivateKey: 'xxxxxxxxxxxx'
        alipayPublicKey: 'xxxxxxxxxxx'
        gatewayUrl: 'https://openapi.alipay.com/gateway.do'
      paypal:
        # If you do not use paypal, this can be removed
        use: true
        mode: 'live' # sandbox or live
        client_id: 'At9xcGd1t5L6OrICKNnp2g9'
        client_secret: 'EP40s6pQAZmqp_G_nrU9kKY4XaZph'

    db: 'webgui.sqlite'
    `` `

5. Then start a `ssmgr`, you can run webgui:

    `ssmgr -c webgui.yml`

6. If the above configuration everything is normal, open the `http: // yourwebsite.com` you can see the registration interface, register an account, the first registered account is the administrator

    ! [signup] (https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/signup.png)

7. After the administrator login, in the "server" menu already has a server named default, which is just the 1.1.1.1 ip configuration, the following two other servers also added to the port and password to follow the The manager in the two-step configuration file stays the same:

    ! [addServer] (https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/addServer.png)

8. After adding the server, in the "account" menu, you can add shadowsocks account, add three servers will take effect automatically:

    ! [addAccount] (https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/addAccount.png)

# Background process

If you need to run `ssmgr` in the background, you can use` pm2`, install pm2 first:

    `npm i -g pm2`

Use pm2 to run the program:

    `pm2 --name" yourname "-f start ssmgr -x - -c ss.yml`

Of course, you can also use `screen` or` tmux` tools.

# With nginx use

If port 80 is still occupied by another website or needs to be accessed by https (strongly recommended), you need to configure nginx server first:

1. Change the webgui section of the configuration file to:

   `` `
   webgui:
     use: true
     host: '127.0.0.1'
     port: '8080'
     site: 'http://yourwebsite.com'
   `` `

2. Add nginx configuration file:

  `` `
  server {
    listen 80
    server_name yourwebsite.com;
    rewrite ^ https: // $ server_name $ request_uri? permanent;
  }
  server {
    listen 443 ssl http2;
    server_name yourwebsite.com;
    ssl on;
    ssl_certificate /xxx/chained.pem;
    ssl_certificate_key /xxx/domain.key;
    location / {
        proxy_set_header X-Real-IP $ remote_addr;
        proxy_set_header Host $ http_host;
        proxy_pass http://127.0.0.1:8080;
    }
  }
  `` `

For https certificates, you can apply to websites such as [Let's Encrypt] (https://letsencrypt.org/). When using Google or Firefox to access sites through https, you can use the service worker function to speed up browsing , And support for offline browsing part of the content.

# Use MySQL

If you want to replace SQLite with MySQL, change the `db` section of the configuration file to:

  `` `
  db:
    host: '127.0.0.1'
    port: 3306
    user: 'abc'
    password: 'xxxxx'
    database: 'ooooo'
  `` `
Note that when using MySQL version 5.7 or later, you must turn off the `only_full_group_by` feature.

# Use Mailgun API

Replace the email part of the configuration file with the following format:

  `` `
  email:
    use: true
    type: 'mailgun'
    baseUrl: 'https://api.mailgun.net/v3/sandbox31d0f2c9c753a343f2e7c54da78ca89e.mailgun.org'
    apiKey: 'key-f1e6a7558c7c5a37a33fdba53a87ea82'
  `` `

# WebApp

Open with Chrome in Android system, or with Safari in iOS system, can be added to the main screen, so that you can browse and hide the address bar in full screen:

! [homeScreenChrome] (https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/homeScreenChrome.jpg)
! [homeScreenSafari] (https://github.com/shadowsocks/shadowsocks-manager/blob/master/wikiImage/homeScreenSafari.jpg)

# HTTPS

Some features must be enabled with https:

* service worker
* notification push

# Alipay

The use of Alipay plug-in, first need to apply for face to face interface, and then enter the [Business Center] (https://b.alipay.com/) "contract management. Then in the ant gold open platform "PID and public key management" open platform key your application generated key settings. The main steps are as follows:

1. Set RSA2 (SHA256) key, according to the official website prompts to complete the key upload

2. Put the `private key` in` rsa_private_key.pem` generated in step 1 into the merchantPrivateKey item

3. The merchant background "view Alipay public key" content to alipayPublicKey items

If you use the "RSA Signature Verification Tool" provided by Alipay to generate the application key, please note that the key format is PKCS1 (not applicable to JAVA). In addition, `merchantPrivateKey` and` alipayPublicKey` can also be used to read __fill file path _ key.
