zypper -n in git libdw-devel gcc13-c++ fmt-devel libreproc14 libreproc++14 reproc-devel libmariadb3 libmariadb-devel libzip-devel jemalloc-devel boost-devel libnghttp2-devel libcurl-devel yakuake qgit okteta nginx make cmake bison sysstat wireshark yakuake mold

#set gcc13 as the default
 ```
update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 99
update-alternatives --install /usr/bin/gcc^Ccc /usr/bin/gcc-13 99
```

zypper install wget php8 php8-APCu php8-iconv php8-exif php8-bcmath php8-ctype php8-dom php8-imagick php8-fpm php-composer2 php8-opcache php8-mbstring php8-fileinfo php8-curl php8-mysql php8-soap php8-shmop php8-tidy php8-intl php8-gd php8-gettext php8-gmp

Install VSCode
`https://code.visualstudio.com/docs/setup/linux`

Than install qt
`https://www.qt.io/download-qt-installer-oss`
