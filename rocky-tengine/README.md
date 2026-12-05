## randomos/rocky-tengine

#### What is this?
It is a custom tengine image.

#### Compile options

| Component | Version |
| --- | --- |
| Tengine | 3.2.0 |
| PCRE2 | 10.49 |
| zlib | 1.3.2 |
| ngx-fancyindex | 0.6.0 |
| headers-more-nginx-module | 0.42 |
| nginx-module-vts | 0.2.7 |
| Tongsuo | Unpinned |
| Xquic | Unpinned |

```bash
./configure \
    --with-cpu-opt=generic \
    --with-cc-opt='-O2 -fstack-protector -Wno-unterminated-string-initialization' \
    --with-ld-opt='-Wl,-Bsymbolic-functions -Wl,-z,relro -no-pie -static' \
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
    --with-stream_sni \
    --without-http_grpc_module \
    --with-openssl=${TENGINE_TONGSUO_SRC} \
    --with-openssl-opt="--api=1.1.1 enable-ntls no-tests" \
    --with-xquic-inc=${TENGINE_XQUIC_INC} \
    --with-xquic-lib=${TENGINE_XQUIC_LIB} \
    --with-pcre=/tmp/build/pcre2-${PCRE2_VERSION} \
    --with-zlib=/tmp/build/zlib-${ZLIB_VERSION} \
    --add-module=./modules/ngx_http_concat_module \
    --add-module=./modules/ngx_http_footer_filter_module \
    --add-module=./modules/ngx_http_proxy_connect_module \
    --add-module=./modules/ngx_http_reqstat_module \
    --add-module=./modules/ngx_http_slice_module \
    --add-module=./modules/ngx_http_trim_filter_module \
    --add-module=./modules/ngx_http_upstream_check_module \
    --add-module=./modules/ngx_http_upstream_consistent_hash_module \
    --add-module=./modules/ngx_http_upstream_dynamic_module \
    --add-module=./modules/ngx_http_upstream_dyups_module \
    --add-module=./modules/ngx_http_upstream_session_sticky_module \
    --add-module=./modules/ngx_http_upstream_iwrr_module \
    --add-module=./modules/ngx_http_upstream_vnswrr_module \
    --add-module=./modules/ngx_http_user_agent_module \
    --add-module=./modules/ngx_http_xquic_module \
    --add-module=./modules/ngx_multi_upstream_module \
    --add-module=./modules/ngx_debug_pool \
    --add-module=./modules/ngx_debug_timer \
    --add-module=./modules/ngx_debug_conn \
    --add-module=./modules/ngx_slab_stat \
    --add-module=./modules/ngx_tongsuo_ntls \
    --add-module=./modules/ngx_zstd \
    --add-module=/tmp/build/ngx-fancyindex-${NGX_FANCYINDEX_VERION} \
    --add-module=/tmp/build/headers-more-nginx-module-${NGX_MODULE_HEADERSMORE_VERSION} \
    --add-module=/tmp/build/nginx-module-vts-${NGX_MODULE_VTS_VERSION}
```
