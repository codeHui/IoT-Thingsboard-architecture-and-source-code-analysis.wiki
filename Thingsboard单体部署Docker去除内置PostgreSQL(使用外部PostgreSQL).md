# 问题：
想将Thingsboard用Docker进行单体部署，但发现官方源码提供的单体部署的image，竟然把PostgreSQL也内置进去了。  
而我想使用外部的PostgreSQL，比如阿里云上的PostgreSQL。
所以我就需要对Thingsboard的源码进行修改，重新build image
![image](https://github.com/user-attachments/assets/eb66303c-3811-47d2-8000-a6c351aa33f3)

# 源码修改 （本文假设你已经知道Thingsboard源码如何用maven和docker打包，不会细节说这部分）
## 1. 修改thingsboard.yml,将默认PostgreSQL的配置改为外部的PostgreSQL
1. 我这边将PostgreSQL改成了timescale（PostgreSQL上的一个时序数据库插件），你可以选择不改
![image](https://github.com/user-attachments/assets/24da627c-110c-4957-b271-0b3481f2ae44)
1. 将PostgreSQL的url改成外部阿里云PostgreSQL的url
![image](https://github.com/user-attachments/assets/3d22abcc-ce57-4a0f-b1ca-1e065cc68092)

## 2. 修改docker build部分的源码
如下图 msa -> tb -> docker-postgres 的就是默认的单体部署Docker配置  
1. 我首先新建了一个docker-cs文件夹，用来取代docker-postgres文件夹  
![image](https://github.com/user-attachments/assets/c2fc5e5d-5d1e-4b77-af2d-e7aa88b16175)  
docker-cs下的dockerfile文件会删除和数据库（PostgreSQL）相关的部分
```
FROM thingsboard/openjdk17:bookworm-slim


ENV HTTP_BIND_PORT=9090


COPY logback.xml ${pkg.name}.conf start-tb.sh upgrade-tb.sh install-tb.sh ${pkg.name}.deb /tmp/

# added dos2unix (converts the line endings of the mvnw file from DOS/Windows format (CRLF) to Unix/Linux format (LF)), without this, docker build on windows will fail.
RUN apt-get update \
    && apt-get install -y --no-install-recommends wget gnupg2 dos2unix \
    && apt-get update \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get purge -y --auto-remove \
    && dos2unix /tmp/*.sh \
    && dos2unix /tmp/${pkg.name}.conf \
    && chmod a+x /tmp/*.sh \
    && mv /tmp/start-tb.sh /usr/bin \
    && mv /tmp/upgrade-tb.sh /usr/bin \
    && mv /tmp/install-tb.sh /usr/bin \
    && dpkg -i /tmp/${pkg.name}.deb \
    && rm /tmp/${pkg.name}.deb \
    && (systemctl --no-reload disable --now ${pkg.name}.service > /dev/null 2>&1 || :) \
    && mv /tmp/logback.xml ${pkg.installFolder}/conf \
    && mv /tmp/${pkg.name}.conf ${pkg.installFolder}/conf \
    && mkdir -p /data \
    && chown -R ${pkg.user}:${pkg.user} /data \
    && chown -R ${pkg.user}:${pkg.user} /var/log/${pkg.name} \
    && chmod 555 ${pkg.installFolder}/bin/${pkg.name}.jar

USER ${pkg.user}

EXPOSE 9090
EXPOSE 1883
EXPOSE 5683/udp
EXPOSE 5685/udp
EXPOSE 5686/udp

VOLUME ["/data"]

CMD ["start-tb.sh"]
```
