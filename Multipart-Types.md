## Browser Compatible

```
POST / HTTP/1.1
Content-Length: 313
Content-Type: multipart/form-data; boundary=4gzd6246Ar7-0tL4z8wXxJFc3qeR8_GaSoQtF
Host: localhost:10101
User-Agent: Apache-HttpClient/4.3.5 (java 1.5)
Accept-Encoding: gzip,deflate

--4gzd6246Ar7-0tL4z8wXxJFc3qeR8_GaSoQtF
Content-Disposition: form-data; name="file-name"; filename="hello.txt"
Content-Type: text/plain; charset=UTF-8

Hello!

--4gzd6246Ar7-0tL4z8wXxJFc3qeR8_GaSoQtF
Content-Disposition: form-data; name="str-name"

Hello World
--4gzd6246Ar7-0tL4z8wXxJFc3qeR8_GaSoQtF--

```

## RFC 6532

```
POST / HTTP/1.1
Content-Length: 419
Content-Type: multipart/form-data; boundary=V3HaGwA4VZrYp3e7ZdD4-PImzeTEWmoflVLH
Host: localhost:10101
User-Agent: Apache-HttpClient/4.3.5 (java 1.5)
Accept-Encoding: gzip,deflate

--V3HaGwA4VZrYp3e7ZdD4-PImzeTEWmoflVLH
Content-Disposition: form-data; name="file-name"; filename="hello.txt"
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: binary

Hello!

--V3HaGwA4VZrYp3e7ZdD4-PImzeTEWmoflVLH
Content-Disposition: form-data; name="str-name"
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 8bit

Hello World
--V3HaGwA4VZrYp3e7ZdD4-PImzeTEWmoflVLH--

```

## Strict

```
POST / HTTP/1.1
Content-Length: 410
Content-Type: multipart/form-data; boundary=TzjAHDNboPxpE5EEvFgTwpRTE2QsSVRyu
Host: localhost:10101
User-Agent: Apache-HttpClient/4.3.5 (java 1.5)
Accept-Encoding: gzip,deflate

--TzjAHDNboPxpE5EEvFgTwpRTE2QsSVRyu
Content-Disposition: form-data; name="file-name"; filename="hello.txt"
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: binary

Hello!

--TzjAHDNboPxpE5EEvFgTwpRTE2QsSVRyu
Content-Disposition: form-data; name="str-name"
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 8bit

Hello World
--TzjAHDNboPxpE5EEvFgTwpRTE2QsSVRyu--

```