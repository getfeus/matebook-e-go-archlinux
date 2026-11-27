# MateBook E Go Arch Linux ARM 설치 기록

검증 모델은 Snapdragon 8cx Gen 3 GK-W7X (`huawei,gaokun3`, BIOS 2.18)입니다. 터미널과 편집기를 사용할 수 있다고 가정합니다. 먼저 Windows 복구 미디어와 데이터 백업을 준비하고, BitLocker 사용 시 복구 키를 따로 보관합니다.

## 설치 환경 선택

보드용 ARM64 USB 환경에서 부팅과 입력, 내부 NVMe 접근이 안정적이면 USB에서 설치할 수 있습니다. 이 기기의 과거 USB 루트 시험에서는 I/O 오류와 ext4 저널 중단이 발생했습니다. USB만으로 설치를 완료하는 절차는 미검증입니다.

실제로는 **Windows에서 내부 SSD의 EFI 시스템 파티션(ESP)에 설치 로더를 준비**했습니다. Windows 파티션 뒤에 이미 미할당 공간이 있었으며, **새 Linux 루트 파티션의 생성과 ext4 포맷은 RAM Linux에서 수행**했습니다. WSL은 설치 파일 제작에 사용했습니다.

## 실제 설치 순서

1. **Windows PowerShell에서** `Get-Disk`와 `Get-Partition`으로 내장 SSD의 모델·용량, 기존 ESP와 Windows·복구 파티션을 확인합니다. 번호와 경계를 기록하면 설치 뒤 기존 파티션이 보존됐는지 대조할 수 있습니다.
2. 공식 Arch Linux ARM AArch64 rootfs와 기종용 커널·펌웨어의 출처 및 서명을 확인합니다. 커널과 일치하는 모듈로 initramfs를 만들고 NVMe 드라이버와 기종용 DTB를 확인합니다. NVMe 드라이버는 최초 부팅에서 내부 루트를 여는 데 필요합니다.
3. ESP를 백업하고 Linux 전용 경로에 커널·DTB·설치 initramfs를 담은 ARM64 EFI 로더를 배치합니다. 기록에서는 Windows 로더를 보존하고 다음 부팅에만 설치 로더를 선택했습니다.
4. **RAM Linux 콘솔에서** 아래 명령은 RAM 루트와 설치 대상 NVMe를 식별합니다. 실제 설치기는 기존 파티션 경계와 미할당 공간을 다시 확인하고, 새 파티션 하나만 ext4로 포맷해 rootfs를 풀었습니다. 새 루트 및 기존 ESP의 UUID로 `fstab`을 작성하고 Linux 전용 로더를 갱신했습니다. 당시 설치기는 해당 디스크에 맞춘 것으로, 이 초안에는 범용 설치기가 포함되어 있지 않습니다.

~~~sh
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,MODEL,SIZE,FSTYPE,PARTUUID,MOUNTPOINTS
~~~

## 최초 부팅과 복구

설치된 Linux에서 `findmnt -no SOURCE,FSTYPE,OPTIONS /`로 새 ext4 루트와 읽기·쓰기 상태를 확인하고, `uname -r`로 실행 중인 커널을 확인합니다. Windows로도 돌아가 부팅 가능한지 확인합니다. 영구 메뉴를 설정하기 전에는 실제 실행된 EFI 로더와 ESP를 식별하고 기존 파일과 메뉴를 백업합니다. 이 기기에서는 펌웨어 메뉴의 이름과 실제 로더가 달랐던 경우가 있습니다.
