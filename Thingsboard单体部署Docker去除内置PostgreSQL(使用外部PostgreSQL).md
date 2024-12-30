# 问题：
想将Thingsboard用Docker进行单体部署，但发现官方源码提供的单体部署的image，竟然把PostgreSQL也内置进去了。  
而我想使用外部的PostgreSQL，比如阿里云上的PostgreSQL。
所以我就需要对Thingsboard的源码进行修改，重新build image
![image](https://github.com/user-attachments/assets/eb66303c-3811-47d2-8000-a6c351aa33f3)

# 源码修改 
（本文假设你已经知道Thingsboard源码如何用maven和docker打包，不会细节说这部分）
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
2. 删除docker文件夹下项目启动脚本有关数据库的部分
![image](https://github.com/user-attachments/assets/269dafc7-1782-4da0-aac4-3b34cd813caa)
3. 修改tb文件夹下的pom.xml
这样重新打包下，就会用docker-cs文件夹下dockerfile打包出无内置数据库的image
![image](https://github.com/user-attachments/assets/bedb6973-f1ac-4842-861a-c32a623680a7)  
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.thingsboard</groupId>
        <version>3.8.1</version>
        <artifactId>msa</artifactId>
    </parent>
    <groupId>org.thingsboard.msa</groupId>
    <artifactId>tb</artifactId>
    <packaging>pom</packaging>

    <name>ThingsBoard Docker Images</name>
    <url>https://thingsboard.io</url>
    <description>ThingsBoard Docker Images</description>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <main.dir>${basedir}/../..</main.dir>
        <pkg.name>thingsboard</pkg.name>
        <tb-postgres.docker.name>tb-ce</tb-postgres.docker.name>
        <pkg.installFolder>/usr/share/${pkg.name}</pkg.installFolder>
        <pkg.upgradeVersion>3.8.1</pkg.upgradeVersion>
        <dockerfile.skip>false</dockerfile.skip>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.thingsboard</groupId>
            <artifactId>application</artifactId>
            <version>${project.version}</version>
            <classifier>deb</classifier>
            <type>deb</type>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <executions>
                    <execution>
                        <id>copy-tb-postgres-deb</id>
                        <phase>package</phase>
                        <goals>
                            <goal>copy</goal>
                        </goals>
                        <configuration>
                            <artifactItems>
                                <artifactItem>
                                    <groupId>org.thingsboard</groupId>
                                    <artifactId>application</artifactId>
                                    <classifier>deb</classifier>
                                    <type>deb</type>
                                    <destFileName>${pkg.name}.deb</destFileName>
                                    <outputDirectory>${project.build.directory}/docker-ce</outputDirectory>
                                </artifactItem>
                            </artifactItems>
                        </configuration>
                    </execution>
                    <execution>
                        <id>copy-tb-cassandra-deb</id>
                        <phase>package</phase>
                        <goals>
                            <goal>copy</goal>
                        </goals>
                        <configuration>
                            <artifactItems>
                                <artifactItem>
                                    <groupId>org.thingsboard</groupId>
                                    <artifactId>application</artifactId>
                                    <classifier>deb</classifier>
                                    <type>deb</type>
                                    <destFileName>${pkg.name}.deb</destFileName>
                                    <outputDirectory>${project.build.directory}/docker-cassandra</outputDirectory>
                                </artifactItem>
                            </artifactItems>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-resources-plugin</artifactId>
                <executions>
                   <execution>
                        <id>copy-docker-tb-postgres-config</id>
                        <phase>process-resources</phase>
                        <goals>
                            <goal>copy-resources</goal>
                        </goals>
                        <configuration>
                            <outputDirectory>${project.build.directory}/docker-ce</outputDirectory>
                            <resources>
                                <resource>
                                    <directory>docker</directory>
                                    <filtering>true</filtering>
                                </resource>
                                <resource>
                                    <directory>docker-ce</directory>
                                    <filtering>true</filtering>
                                </resource>
                            </resources>
                        </configuration>
                    </execution>
                    <execution>
                        <id>copy-docker-tb-cassandra-config</id>
                        <phase>process-resources</phase>
                        <goals>
                            <goal>copy-resources</goal>
                        </goals>
                        <configuration>
                            <outputDirectory>${project.build.directory}/docker-cassandra</outputDirectory>
                            <resources>
                                <resource>
                                    <directory>docker</directory>
                                    <filtering>true</filtering>
                                </resource>
                                <resource>
                                    <directory>docker-cassandra</directory>
                                    <filtering>true</filtering>
                                </resource>
                            </resources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>dockerfile-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <id>build-docker-tb-postgres-image</id>
                        <phase>pre-integration-test</phase>
                        <goals>
                            <goal>build</goal>
                        </goals>
                        <configuration>
                            <skip>${dockerfile.skip}</skip>
                            <repository>${docker.repo}/${tb-postgres.docker.name}</repository>
                            <verbose>true</verbose>
                            <googleContainerRegistryEnabled>false</googleContainerRegistryEnabled>
                            <contextDirectory>${project.build.directory}/docker-ce</contextDirectory>
                            <noCache>true</noCache>
                        </configuration>
                    </execution>
                    <execution>
                        <id>tag-docker-tb-postgres-image</id>
                        <phase>pre-integration-test</phase>
                        <goals>
                            <goal>tag</goal>
                        </goals>
                        <configuration>
                            <skip>${dockerfile.skip}</skip>
                            <repository>${docker.repo}/${tb-postgres.docker.name}</repository>
                            <tag>${project.version}</tag>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
    <profiles>
        <profile>
            <id>push-docker-image</id>
            <activation>
                <property>
                    <name>push-docker-image</name>
                </property>
            </activation>
            <build>
                <plugins>
                    <plugin>
                        <groupId>com.spotify</groupId>
                        <artifactId>dockerfile-maven-plugin</artifactId>
                        <executions>
                            <execution>
                                <id>push-latest-docker-tb-postgres-image</id>
                                <phase>pre-integration-test</phase>
                                <goals>
                                    <goal>push</goal>
                                </goals>
                                <configuration>
                                    <tag>latest</tag>
                                    <repository>${docker.repo}/${tb-postgres.docker.name}</repository>
                                </configuration>
                            </execution>
                            <execution>
                                <id>push-version-docker-tb-postgres-image</id>
                                <phase>pre-integration-test</phase>
                                <goals>
                                    <goal>push</goal>
                                </goals>
                                <configuration>
                                    <tag>${project.version}</tag>
                                    <repository>${docker.repo}/${tb-postgres.docker.name}</repository>
                                </configuration>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
        <profile>
            <id>push-docker-amd-arm-images</id>
            <activation>
                <property>
                    <name>push-docker-amd-arm-images</name>
                </property>
            </activation>
            <build>
                <plugins>
                    <plugin>
                        <groupId>org.codehaus.mojo</groupId>
                        <artifactId>exec-maven-plugin</artifactId>
                        <executions>
                            <execution>
                                <id>push-latest-docker-amd-arm-tb-postgres-images</id>
                                <phase>pre-integration-test</phase>
                                <goals>
                                    <goal>exec</goal>
                                </goals>
                                <configuration>
                                    <executable>docker</executable>
                                    <workingDirectory>${project.build.directory}/docker-ce</workingDirectory>
                                    <arguments>
                                        <argument>buildx</argument>
                                        <argument>build</argument>
                                        <argument>-t</argument>
                                        <argument>${docker.repo}/${tb-postgres.docker.name}:latest</argument>
                                        <argument>--platform=linux/amd64,linux/arm64</argument>
                                        <argument>-o</argument>
                                        <argument>type=registry</argument>
                                        <argument>.</argument>
                                    </arguments>
                                </configuration>
                            </execution>
                            <execution>
                                <id>push-version-docker-amd-arm-tb-postgres-images</id>
                                <phase>pre-integration-test</phase>
                                <goals>
                                    <goal>exec</goal>
                                </goals>
                                <configuration>
                                    <executable>docker</executable>
                                    <workingDirectory>${project.build.directory}/docker-ce</workingDirectory>
                                    <arguments>
                                        <argument>buildx</argument>
                                        <argument>build</argument>
                                        <argument>-t</argument>
                                        <argument>${docker.repo}/${tb-postgres.docker.name}:${project.version}</argument>
                                        <argument>--platform=linux/amd64,linux/arm64</argument>
                                        <argument>-o</argument>
                                        <argument>type=registry</argument>
                                        <argument>.</argument>
                                    </arguments>
                                </configuration>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
    </profiles>
    <repositories>
        <repository>
            <id>jenkins</id>
            <name>Jenkins Repository</name>
            <url>https://repo.jenkins-ci.org/releases</url>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </repository>
    </repositories>
</project>

```
4.测试
打包成功后，能看见新的image  
![image](https://github.com/user-attachments/assets/fdc7e907-9c5b-4aea-b586-c5a5ec9f6cfe)  
然后用下面命令就可以run起来，然后访问 http://localhost:8080/login  
`docker run -it -p 8080:9090 -p 1883:1883 --name tbCe --user root thingsboard/tb-ce`

# 额外源码解释
## 也可以在pom.xml里面进行数据库url修改
我上面教程的第一步是在thingsboard.yml里面对数据库url默认值进行了修改，然后重新maven打包，但你可以直接在Dockerfile里面进行覆盖（如下图原始的dockerfile的这几个参数，就是和thingsboard.yml的参数一致，这里配置了就可以覆盖）  
我目前保持在thingsboard.yml里修改数据库的一个原因是，我是在本地单独启动的application项目，连接阿里云的Postgresql，对其进行数据库初始化
![image](https://github.com/user-attachments/assets/fc5a223e-ed80-4d8b-b37c-b060c05822fb)
## pom.xml是根据application下打包出来的deb文件，进而打包出docker image的
![image](https://github.com/user-attachments/assets/d3298763-2063-4900-a39c-fbaff1686a9c)

# 优化讨论
我目前发现上面的pom.xml build一次要10分钟，有点慢，不知道是不是可以优化下
包括其他发现可以优化的地方，欢迎分享下
[欢迎讨论区留言](https://github.com/codeHui/IoT-Thingsboard-architecture-and-source-code-analysis/discussions)



