Keyserver Info
---
Address: `192.241.239.122:8888`


Researching Solutions
---
Many different keyserver software is available for storing keys linked to user accounts.

We need a solution that meets our specifications:
- HKP protocol complaint
- User addition of keys
- Email authentication for registration
- User deletion of keys

Our initial tests were using the SKS software running on a Google Cloud Compute instance.
We found that the Google Cloud Platform to be limiting with networking and we need a better VPS solution.
We migrated the SKS server to Digital Ocean, which has proved to be a lot better for our networking needs.

At this point, we have deemed that email authentication of keys to be neccessary for the security of keys.
Upon further researching, we have found the [Mailvelope](https://www.mailvelope.com/en/) project.
The Mailvelope project has an implementation of a [keyserver](https://keys.mailvelope.com/ui.html) that allows for email authentication.

Configuration and Installation
---
Spin up a Ubuntu 16.04 droplet on DigitalOcean.

Install Node.js v8:
```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
apt install -y nodejs
```

Install MongoDB:
```
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927

echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list

apt update

apt install -y mongodb-org
```

Create a service file for MongoDB:
`/etc/systemd/system/mongodb.service`
```
[Unit]
Description=High-performance, schema-free document-oriented database
After=network.target

[Service]
User=mongodb
ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

[Install]
WantedBy=multi-user.target
```

Enable and start the MongoDB service:
```
systemctl enable mongodb

systemctl start mongodb
```

Create the database:
```
mongo

>use keyserver

>db.createUser({ user:"keyserver-user", pwd:"keyserver-password", roles:[{ role:"readWrite", db:"keyserver" }] })
```

Clone the keyserver:
```
cd /opt/
git clone https://github.com/mailvelope/keyserver.git
```

Configure environment variables:
`/opt/keyserver/config/development.js`
```
'use strict';

module.exports = {

  mongo: {
    uri: '127.0.0.1:27017/keyserver',
    user: 'keyserver-user',
    pass: 'keyserver-password'
  },

  email: {
    host: 'smtp.gmail.com',
    port: 465,
    tls: true,
    starttls: true,
    pgp: true,
    auth: {
      user: 'mail.cryptoid@gmail.com',
      pass: 'superdupersecret'
    },
    sender: {
      name: 'OpenPGP Key Server',
      email: 'mail.cryptoid@gmail.com'
    }
  }

};
```

Install dependencies and test:
```
npm install && npm test
```

Configure keyserver user and folder permissions
```
useradd -r -s /usr/sbin/nologin keyserver

chown -R keyserver:keyserver /opt/keyserver
```

Configure keyserver service:
`/etc/systemd/system/keyserver.service`
```
[Unit]
Description=Mailvelope Keyserver
After=network.target

[Service]
User=keyserver
ExecStart=/usr/bin/npm start --prefix /opt/keyserver

[Install]
WantedBy=multi-user.target
```

Enable and start the service:
```
systemctl enable keyserver

systemctl start keyserver
```

Working with Keyserver
---
The verification email that is sent to the user is encrypted by the keyserver with the user's public key.
You can decrypt the key with a utility like GPG, but the resulting text is still encoded in a format called _Quoted Printable_.
You can put that output into this [website](http://www.webatic.com/run/convert/qp.php) to decode the output to properly access the verification link.
From the addon's standpoint, we can decode the verification link with this code.
Make sure to preserve line breaks with either solution to decode.

Decoding _Quoted Printable_:
```javascript
import email, sys

with open(sys.argv[1]) as f:
        m = email.message_from_string(f.read())
        if m.is_multipart():
                for p in m.get_payload():
                        print(p.get_payload(decode = True).decode('utf8'))
        else:
                print(m.get_payload(decode = True).decode('utf8'))
```