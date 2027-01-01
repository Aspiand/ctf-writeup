# Calculat3 M3

## Deskripsi

Challenge ini memberi website kalkulator:

```text
http://web.ctflearn.com/web7/
```

Clue-nya bilang, "I forget how we were doing those calculations".

## Penyelesaian

Coba kalkulator seperti biasa: tekan `1`, `+`, `1`, lalu `=`. Di masing- masing
menambahkan spasi, jadi nilai yang dikirim adalah `expression=1 + 1`.
Server menghitungnya jadi `2`. Form mengirim nilai itu lewat parameter
`expression` dengan method `POST`.

Kalau dikirim lewat curl tanpa spasi, `expression=1+1`:

```bash
curl -sS -X POST "https://web.ctflearn.com/web7/" \
  --data-urlencode "expression=1+1"
```

Response-nya malah `1+1`. Ini karena server memecah input berdasarkan spasi,
mirip perintah `expr`.

Lalu utak-atik nilai `expression` di request. Kirim `;ls`:

```bash
curl -sS -X POST "https://web.ctflearn.com/web7/" \
  --data-urlencode "expression=;ls"
```

Response-nya menampilkan daftar file di server, termasuk flag:

```text
ctf{watch_0ut_f0r_th3_m0ng00s3}
```

## Pembahasan

Server menjalankan `expression` sebagai perintah shell, kemungkinan lewat
`expr <expression>`. Dengan spasi, `expr 1 + 1` menghasilkan `2`. Tanpa
spasi, `expr 1+1` dianggap satu argumen dan dicetak apa adanya menjadi `1+1`.

Tanda `;` memisahkan perintah shell, jadi `ls` ikut dijalankan. Kolom
`readonly` di kalkulator cuma membatasi tampilan browser, request POST tetap
bisa diubah. Ini command injection.
