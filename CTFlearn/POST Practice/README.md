# POST Practice

## Deskripsi

Challenge ini memberi halaman:

```text
http://web.ctflearn.com/post.php
```

Halaman bilang situs butuh data yang dikirim lewat POST.

## Penyelesaian

Buka halamannya dan cek source HTML. Ada kredensial:

```html
<!-- username: admin | password: 71urlkufpsdnlkadsf -->
```

Kirim keduanya lewat POST:

```bash
curl -sS -X POST https://web.ctflearn.com/post.php \
  -d "username=admin&password=71urlkufpsdnlkadsf"
```

Response menampilkan flag:

```text
flag{p0st_d4t4_4ll_d4y}
```

## Pembahasan

Request GET biasa cuma menampilkan pesan di halaman. Data form harus dikirim
di body request dengan method `POST`, memakai parameter `username` dan
`password`.
