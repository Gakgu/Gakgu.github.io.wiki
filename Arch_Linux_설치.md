## 1. 파티션 설정
### 파티션 생성
fdisk를 사용해 3개의 파티션을 생성한다.  
`> fdisk /dev/sdx` (sdx의 x는 디스크에 따라 달라진다.)

|type      |directory|size     |describe    |
|----------|------   |------   |---------   |
|EFI System|/boot   |51bMIB   |부트 파티션   |
|Linux swap|none     |512MIB   |스왑 파티션   |
|Linux root|/        |Remainder|루트 파티션|

### 파티션 포맷
```
mkfs.ext2 /dev/sdx1
mkswap /dev/sdx2
mkfs.ext4 /dev/sdx3
```

### 파티션 마운트
```
mount /dev/sdx3 /mnt/
mount /dev/sdx1 /mnt/boot/
```

### 스왑 파티션 활성화
```
swapon /dev/sdx2
```


## 설치
### 미러 설정
`/etc/pacman.d/mirrorlist`에서 자신의 지역에 해당되는 서버를 맨 위로 올린다.

### 기본 패키지 설치

## 부팅 설정
### 자동 마운트
### 부트로더 설치