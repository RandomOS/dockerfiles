## randomos/rocky-nginx

#### What is this?
It is a custom nginx image.

#### Compile options

| Component | Version |
| --- | --- |
| nginx | 1.31.10 |
| LibreSSL | 4.3.5 |
| PCRE2 | 10.49 |
| zlib | 1.3.2 |
| njs | 1.0.2 |
| nchan | 1.3.8 |
| ngx-fancyindex | 0.6.0 |
| echo-nginx-module | 0.66 |
| headers-more-nginx-module | 0.42 |
| ngx_devel_kit | 0.3.4 |
| set-misc-nginx-module | 0.34 |
| encrypted-session-nginx-module | 0.11 |
| nginx-module-vts | 0.2.7 |
| QuickJS | Unpinned |

```bash
./configure \
    --with-cpu-opt=generic \
    --with-cc-opt='-O2 -fstack-protector -I /tmp/build/quickjs' \
    --with-ld-opt='-Wl,-Bsymbolic-functions -Wl,-z,relro -no-pie -static -L /tmp/build/quickjs' \
    --prefix=/usr/local \
    --conf-path=/etc/nginx/nginx.conf \
    --modules-path=/usr/lib/nginx/modules \
    --http-log-path=/var/log/nginx/access.log \
    --error-log-path=/var/log/nginx/error.log \
    --lock-path=/var/lock/nginx.lock \
    --pid-path=/var/run/nginx.pid \
    --http-client-body-temp-path=/var/lib/nginx/body \
    --http-fastcgi-temp-path=/var/lib/nginx/fastcgi \
    --http-proxy-temp-path=/var/lib/nginx/proxy \
    --http-scgi-temp-path=/var/lib/nginx/scgi \
    --http-uwsgi-temp-path=/var/lib/nginx/uwsgi \
    --with-compat \
    --with-threads \
    --with-file-aio \
    --with-pcre-jit \
    --with-select_module \
    --with-poll_module \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_v3_module \
    --with-http_realip_module \
    --with-http_addition_module \
    --with-http_sub_module \
    --with-http_dav_module \
    --with-http_flv_module \
    --with-http_mp4_module \
    --with-http_gunzip_module \
    --with-http_gzip_static_module \
    --with-http_auth_request_module \
    --with-http_random_index_module \
    --with-http_secure_link_module \
    --with-http_degradation_module \
    --with-http_slice_module \
    --with-http_stub_status_module \
    --with-mail \
    --with-mail_ssl_module \
    --with-stream \
    --with-stream_ssl_module \
    --with-stream_realip_module \
    --with-stream_ssl_preread_module \
    --with-openssl=/tmp/build/libressl-${LIBRESSL_VERSION} \
    --with-pcre=/tmp/build/pcre2-${PCRE2_VERSION} \
    --with-zlib=/tmp/build/zlib-${ZLIB_VERSION} \
    --add-module=/tmp/build/ngx-fancyindex-${NGX_FANCYINDEX_VERION} \
    --add-module=/tmp/build/echo-nginx-module-${NGX_MODULE_ECHO_VERSION} \
    --add-module=/tmp/build/headers-more-nginx-module-${NGX_MODULE_HEADERSMORE_VERSION} \
    --add-module=/tmp/build/ngx_devel_kit-${NGX_MODULE_DEVEL_KIT_VERSION} \
    --add-module=/tmp/build/set-misc-nginx-module-${NGX_MODULE_SET_MISC_VERSION} \
    --add-module=/tmp/build/encrypted-session-nginx-module-${NGX_MODULE_ENCRYPTED_SESSION_VERSION} \
    --add-module=/tmp/build/nginx-module-vts-${NGX_MODULE_VTS_VERSION} \
    --add-module=/tmp/build/njs-${NJS_VERSION}/nginx \
    --add-module=/tmp/build/nchan-${NCHAN_VERSION}
```
