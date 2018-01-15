# MariaDB란?
데이터베이스 관리 시스템이다.

# 설치
```
$ pacman -S mariadb
```

# 사용법
- 서버 시작
```
$ mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
$ sudo systemctl start mariadb.service
$ sudo systemctl enable mariadb.service
```