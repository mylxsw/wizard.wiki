
使用 `docker-compose up` 启动后，如果报错

![](https://raw.githubusercontent.com/mylxsw/gallery/main/assets/2021/07/14/164130-631798e857fbd2c085933d08f341a22d-20210714164128.png)

这是因为PHP项目的依赖下载失败导致的，可以通过手动解压依赖包 [vendor.zip](https://github.com/mylxsw/wizard/releases/download/1.2.7/vendor.zip) 都项目根目录下来解决这个问题。

解压缩之后，项目根目录下会出现 `vendor` 目录，然后重启 `docker-compose up`，启动后需要等一段时间，composer 还是会检查依赖，不过不会再重新下载了，直到出现

![](https://raw.githubusercontent.com/mylxsw/gallery/main/assets/2021/07/14/164524-64cdfeff88993d7b6e40cd604a20d3e4-20210714164523.png)

此时再去访问 http://localhost:8080 就可以了。