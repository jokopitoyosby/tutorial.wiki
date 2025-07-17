Install NATS Using go

# Setup Golang from source code
```
$wget -c https://go.dev/dl/go1.24.5.linux-amd64.tar.gz
$rm -rf /usr/local/go && tar -C /usr/local -xzf go1.24.5.linux-amd64.tar.gz
$export PATH=$PATH:/usr/local/go/bin

agar tidak melakukan export setiap kali login, tambahkan PATH=$PATH:/usr/local/go/bin pada bagian bawah di file $HOME/.profile 
```


# Install NATS using go

```
$go install github.com/nats-io/nats-server/v2@main

default akan install ke ~/go/bin, kemudian jalankan perintah export seperti dibawah ini

$export PATH=$PATH:~/go/bin`

atau tambahkan export path ke $HOME/.profile
```

# Setup SystemD
agar aplikasi jalan otomatis saat aplikasi restart, buat systemd service seperti dibawah ini

buat file nats-server.service

$sudo nano /etc/systemd/system/nats-server.service
masukkan data dibawah ini ke file nats-server.service

```
[Unit]
Description=NATS Server
After=network-online.target ntp.service

[Service]
PrivateTmp=true
Type=simple
ExecStart=/usr/sbin/nats-server -c /etc/nats-server/nats-server.conf
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s SIGUSR2 $MAINPID
TimeoutStopSec=150
Restart=on-failure
User=nats
Group=nats

[Install]
WantedBy=multi-user.target
```

# Copy nats-server

karena konfigurasi sistemd disetting mengarah ke /usr/sbin/nats-server, maka copy file nats-server dari ~/go/bin/nats-server ke /usr/sbin/nats-server
jalankan perintah:
$sudo cp ~/go/bin/nats-server /usr/sbin/nats-server

# Setup User dan folder untuk menyimpan data jetstream
```
$sudo groupadd nats
$sudo useradd -g nats -s /bin/false -d /var/lib/nats -M nats
$sudo mkdir -p /var/lib/nats
$sudo chown -R nats:nats /var/lib/nats
```

# Buat file nats-server.conf

kemudian buat file config di /etc/nats-server/nats-server.conf, kemudian masukkan contoh config seperti dibawah ini
```
jetstream {
    store_dir = "/var/lib/nats"
    max_memory = 1G
    max_storage = 10G
}

#contoh single user
authorization: {
    user: joko,
    password: rahasia
}

#contoh multiple user
#authorization: {
#    users: [
#        {user: a, password: b},
#        {user: b, password: a}
#    ]
#}

#password juga bisa diganti dengan bcrypt
#anda harus buat bcrypt password dengan nats cli
#install nats cli
#go install github.com/nats-io/natscli/nats@latest

#jalankan perintah dibawah ini
#nats server password

#atau anda bisa generate bcrypt password melalui online seperti pada alamat ini https://bcrypt-generator.com/
```

# Jalakan SystemD service

karena semua konfigurasi sudah dibuat, maka bagian akhir adalah menjalankan service

$sudo systemctl daemon-reload
$sudo systemctl enable nats-server
$sudo systemctl start nats-server

sudo systemctl status nats-server

pastikan keterangan service berjalan dengan baik tanpa ada error
