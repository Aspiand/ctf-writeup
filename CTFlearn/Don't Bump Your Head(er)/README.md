# Don't Bump Your Head(er)

## Deskripsi

Challenge ini memberi halaman:

```text
http://web.ctflearn.com/header.php
```

Tujuannya melewati pengecekan header di server.

## Penyelesaian

Saat halaman dibuka, server menolak request karena `User-Agent` tidak cocok.
Di source HTML ada komentar:

```html
<!-- Sup3rS3cr3tAg3nt -->
```

Itu nilai `User-Agent` yang diminta. Setelah dikirim, server bilang request
harus berasal dari `awesomesauce.com`. Atur header `Referer` juga:

```bash
curl -A "Sup3rS3cr3tAg3nt" \
  -e "awesomesauce.com" \
  https://web.ctflearn.com/header.php
```

Flag yang muncul:

```text
flag{did_this_m3ss_with_y0ur_h34d}
```

## Pembahasan

Server mengecek dua header: `User-Agent` dan `Referer`. Nilai header dikirim
oleh client, jadi bisa diubah lewat curl. Opsi `-A` mengatur `User-Agent`,
sedangkan `-e` mengatur `Referer`.
