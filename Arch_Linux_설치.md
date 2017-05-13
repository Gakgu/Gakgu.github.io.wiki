## 1. 파티션 설정
### 파티션 생성
fdisk를 사용해 3개의 파티션을 생성한다.  
`> fdisk /dev/sdx` (sdx의 x는 디스크에 따라 달라진다.)

|partition type|directory|size     |describe    |
|----------    |------   |------   |---------   |
|EFI System    |/boot    |51bMiB   |부트 파티션   |
|Linux swap    |none     |512MiB   |스왑 파티션   |
|Linux root    |/        |Remainder|루트 파티션|

### 파티션 포맷
보통 ext4를 사용하지만 부트 파티션은 전통적으로 ext2를 사용한다고 한다. 다른 것으로 해도 상관은 없다.
```
mkfs.ext2 /dev/sdx1
mkswap /dev/sdx2
mkfs.ext4 /dev/sdx3
```

### 파티션 마운트
반드시 루트 파티션을 먼저 마운트 해야한다.
```
mount /dev/sdx3 /mnt/
mkdir /mnt/boot/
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
필요한 패키지를 설치한다. 그 중에서 intel-ucode는 인텔 cpu를 사용하는 경우에만 설치한다.
```
pacstrap /mnt base base-devel intel-ucode grub
```
### 자동 마운트
현재 디스크들의 마운트 상태를 저장한다.
```
genfstab -p /mnt >> /mnt/etc/fstab
```
### 부트로더 설치
```
이부분 까먹음ㅋ 설치 안하면 부팅이 안됨
```