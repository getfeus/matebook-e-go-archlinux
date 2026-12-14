# 설치 후 장치 점검과 패치 기록

[원본 linux-gaokun 지원표](https://github.com/right-0903/linux-gaokun)에서 USB, USB-PD, USB-C DisplayPort Alt Mode는 작동으로 분류합니다. DP 항목에는 UCSI PPM 초기화 문제도 언급돼 있습니다. 아래는 GK-W7X (BIOS 2.18)와 로컬 커널에서 관찰한 결과입니다. 포트, 플러그 방향, 연결 순서에 따라 결과가 달랐습니다.

## 남은 리눅스 이슈와 우선순위

2026-12-14 기준으로 외부 화면의 첫 연결 실패와 연결 후 영상 복구 실패를 따로 추적합니다. 두 번째 현상은 진단 커널에서 관찰했으며 기본 커널 `venusrail1`에서 재현 여부를 확인할 예정입니다. GNOME의 자동 회전과 입력 등은 아래 데스크톱 점검표에 따로 기록했습니다. 오른쪽 USB2 전원을 L4B로 되돌린 구성에서는 깨어 있는 상태의 DP 전환 전후 USB 응답, LG 실제 영상, 분리 후 USB 3 저장장치 읽기까지 확인했습니다. [기준 커널 변경과 제출 추적표](PATCHES.ko.md)

| 우선순위 | 조사 항목 | 다음 실기 확인 |
| --- | --- | --- |
| 1 · 높음 | USB-C 외부 화면을 처음 꽂으면 간혹 인식하지 못함 | UCSI 변경을 적용한 로컬 시험에서도 첫 연결에 Type-C 파트너가 등록되지 않은 회차가 있었습니다. `venusrail1`에서 같은 방향으로 케이블을 꽂아 모니터가 켜져 있을 때와 대기 중일 때를 비교합니다. 파트너 등록, HPD, EDID, 실제 영상 중 어디까지 진행하는지 확인합니다. |
| 2 · 중간 | 본체 화면을 먼저 깨운 뒤 LG를 켜면 DP 영상이 돌아오지 않음 | 케이블을 유지한 채 본체와 LG를 깨우는 순서를 바꿔 비교합니다. HPD가 다시 올라온 뒤 Mutter의 출력 설정 요청과 커널의 링크 재훈련 여부를 대조합니다. [관측 결과와 임시 복구 방법](#lg-전원을-다시-켠-뒤-dp-무신호) |
| 3 · 낮음 | 부팅 초기에 저장한 내장 화면 밝기를 복원하지 못함 | 화면을 켜면 같은 값의 복원과 물리 밝기 키 조절 모두 정상입니다. 다음 확인은 패널이 준비된 뒤 저장값을 적용하면 첫 화면에 반영되는지입니다. [밝기 복원 실기 기록](#부팅-시-내장-화면-밝기-복원) |
| 4 · 낮음 | Chrome Stable 복귀 가능성 확인 (선택 사항) | 평소에는 Venus 영상 가속을 확인한 Chromium을 사용합니다. 복귀를 검토할 때는 별도 프로필의 Chrome Stable에서 같은 720p H.264 영상을 재생해 Venus 장치 사용과 72프레임 완주 여부를 확인합니다. [기존 Chromium 실기 결과](#chromium에서-확인한-venus-영상-가속) |

### LG 전원을 다시 켠 뒤 DP 무신호

12월 14일 진단 커널 `c2hdmi1`에서 한 차례 관찰했습니다. 오른쪽 USB-C→DP 케이블을 연결한 채 LG를 끄고, MateBook 화면을 먼저 깨운 뒤 LG를 켰습니다. DP 링크 훈련이 실패한 후 HPD high와 EDID 256바이트가 돌아왔습니다. KMS는 DP-2를 활성 상태로 표시했지만 링크 클럭 카운트는 0이었고 LG에 영상이 나오지 않았습니다. Mutter의 DisplayConfig 조회에는 응답이 있었습니다.

**임시 복구 방법**　LG를 켜 둔 채 `Super+L`로 잠그고 내장 화면이 꺼진 뒤 `Shift`로 깨우자 링크 재훈련에 성공해 4K 60Hz 영상이 돌아왔습니다. 케이블은 그대로 유지했습니다.

**원인 미확정**　Mutter가 출력 재설정을 요청했는지, MSM DRM/DP 드라이버가 링크를 다시 훈련했는지 같은 시각대의 기록으로 확인합니다. 기존 Mutter !5504에서 다룬 분리 후 내장 화면 멈춤과는 별도 과제로 추적합니다.

### 조건이 갖춰지면 다시 확인할 항목

- **절전 복귀 뒤 xHCI 시간 초과·Wi-Fi 소실**은 이전 구성에서 함께 관찰됐습니다. `venusrail1`에서 재발하면 재부팅 전에 xHCI와 PCIe·MHI·QMI 로그를 함께 확보합니다.

### GNOME 데스크톱 점검 결과

| 기능 | 상태 | 실기 근거와 남은 일 |
| --- | --- | --- |
| 화면 자동 회전 | Arch를 데스크톱으로 사용해 조사 보류 | 가로 표시와 터치 좌표는 실기 확인했습니다. 12월 11일 `venusrail1`에서는 IIO에 PMIC ADC만 보였고 가속도 축이 없었습니다. `iio-sensor-proxy`는 센서 레지스트리를 찾지 못해 재시도한 뒤 부팅 약 399초에 센서 없음으로 종료했습니다. |
| 분리형 물리 키보드·터치패드 | 빠른 설정 버튼 검증 완료 | 버튼으로 두 장치를 끄고, 본체 터치로 버튼을 다시 눌러 복구되는 것을 확인했습니다. |
| 화면 키보드·터치 전용 UI | Android 사용으로 과제 종료 | 사용자는 터치·태블릿 작업에 Android를 사용하기로 했습니다. Arch에서는 GNOME 설정·GTK 입력란과 ARM64 시험 브라우저에서 화면 키보드 표시를 확인했습니다. 당시 배포판 Chromium `158.0.8127.88-1`에서는 표시되지 않았습니다. |
| 로그인 화면의 AC 자동 절전 | 설정 적용 확인 | 11월 17일에는 GDM이 충전 중에도 15분 뒤 절전을 요청했습니다. 12월 11일 실제 로그인 화면 세션에서 AC 유휴 동작은 `nothing`, 배터리는 15분 뒤 `suspend`였습니다. 이번 부팅에는 자동 절전 진입 기록이 없었습니다. |

**제조사 특수 키.** Assistant·Manager 키는 이벤트가 들어왔고 기본 동작은 없었습니다. Wi-Fi·비행기 모드 키는 이벤트 경로가 미확인입니다. [특수 키 기록](install.ko.md#설치-뒤-장치별로-검증한-순서)

### Chromium에서 확인한 Venus 영상 가속

11월 28일 `venustouch1`에서 Google Chrome stable은 작은 H.264 영상을 `FFmpegVideoDecoder`로 재생했고, 가속 플래그를 넣은 시험에서도 VA-API 초기화가 실패했습니다. Google Chrome을 제거하고 같은 버전의 Arch Linux ARM Chromium `158.0.8127.88-1`을 설치한 뒤, `~/.config/chromium-flags.conf`에 `--enable-features=AcceleratedVideoDecoder`를 설정했습니다.

GNOME 앱 메뉴와 같은 실행 경로에서 720p H.264를 재생하자 `V4L2VideoDecoder`와 `kIsPlatformVideoDecoder=true`가 기록됐습니다. Chromium 프로세스가 Venus 장치 `/dev/video0`을 열었고 72프레임을 끝까지 재생했습니다. Chromium도 320×240 영상에는 소프트웨어 디코딩을 사용했습니다.

12월 11일 `venusrail1`에서 같은 Chromium 패키지와 설정, Venus 장치 등록을 확인했습니다. 720p 재생 검증 기록은 `venustouch1`에서 얻은 것입니다. 별도 커널 `venusdec2`의 FFmpeg 시험에는 240프레임 완주와 16프레임 뒤 오류 종료가 모두 기록돼 있습니다(기기의 `~/venusdecode-test/venusdec2-realtime2.log`, `venusdec2-decode-4.log`).

## 부팅 시 내장 화면 밝기 복원

12월 11일 `venusrail1`에서 `systemd-backlight@backlight:ae96000.dsi.0.service`가 부팅 약 1.91~1.97초에 밝기 쓰기를 다섯 번 시도했고, 매번 `EINVAL`로 실패했습니다. 저장값은 `1256`, 장치의 최대값은 `4095`였습니다. MSM이 DSI에 연결된 시각은 2.199초, MSM DRM 초기화는 2.254초였습니다. 11월 17일의 DRM 상세 로그에서도 마지막 실패(2.705초) 뒤에 DSI 호스트가 처음 켜졌습니다(2.747초).

| 같은 부팅에서 확인한 조건 | 결과 |
| --- | --- |
| 내장 화면 꺼짐(DPMS Off) | 현재 값과 같은 `1256`을 다시 써도 `EINVAL`이 반환됐습니다. |
| 내장 화면 켜짐(DPMS On) | 동일한 `systemd-backlight load` 명령이 저장값 `1256`으로 성공했습니다. `1256 → 1338 → 1256` 쓰기도 성공하고 원래 값으로 돌아왔습니다. |
| 사용자가 화면을 깨우고 밝기 키를 조작 | 실제 화면이 밝아졌다가 키 조작에 따라 돌아오는 것을 확인했습니다. |

현재 증거는 백라이트 장치가 먼저 등록되고 DSI 호스트가 밝기 명령을 받을 수 있게 되기 전에 복원 요청이 들어오는 순서와 일치합니다. 이 커널의 MSM DSI 전송 함수는 호스트 전원이 꺼져 있으면 `-EINVAL`을 반환합니다. 실패 순간의 정확한 반환 지점은 직접 추적하지 않았습니다. Himax 드라이버는 패널의 밝기를 다시 읽는 콜백을 제공하지 않아 `actual_brightness`도 소프트웨어 요청값을 보여 줍니다. 사용 중 동작은 키 조작에 따른 실제 화면 변화로 확인했습니다.

화면이 켜진 뒤 이 부팅에서는 서비스가 성공 상태가 됐습니다. 다음 수정의 검증 기준은 저장한 밝기가 새 부팅에서 첫 화면에 반영되고, 화면을 껐다 켠 뒤에도 밝기 키가 동작하는 것입니다. [systemd 밝기 저장·복원 설명](https://www.freedesktop.org/software/systemd/man/latest/systemd-backlight@.service.html)

## 먼저 기록할 것

커널 릴리스와 적용한 DTS/DTB, 좌우 포트, 플러그 방향, 충전기 연결 여부를 기록합니다. 아래 명령은 USB 속도 및 드라이버, 디스크 등록, Type‑C 파트너, DRM 연결 및 EDID, 커널 이벤트 시각을 확인합니다. 마지막 명령을 실행한 뒤 연결과 분리를 각각 기록하고 Ctrl+C로 끝냅니다. 장치가 없으면 해당 sysfs 패턴은 결과가 없을 수 있습니다.

~~~sh
uname -r
lsusb -t
lsblk -o NAME,TRAN,MODEL,SIZE,MOUNTPOINTS
ls -l /sys/class/typec/
grep -H . /sys/class/drm/card*-DP-*/status
wc -c /sys/class/drm/card*-DP-*/edid
sudo journalctl -kf -o short-monotonic
~~~

## 증상별 확인

| 관찰 | 다음에 확인할 것 |
| --- | --- |
| USB 저장장치가 잠깐 잡혔다 사라짐 | `lsusb -t`의 480M/5000M 표기와 `lsblk`를 비교합니다. 로그에서 재열거, 리셋, `HC died`를 구분합니다. USB 장치가 등록되어도 디스크 읽기가 되는지 별도로 확인합니다. |
| HDMI를 꽂아도 Type‑C 파트너가 생기지 않음 | 같은 포트에서 빈 USB‑A 어댑터가 인식되는지 비교합니다. 실패 회차에서는 분리 알림이 왔는데 재연결 알림이 없거나, 직접 UCSI 상태 조회도 미연결을 반환한 경우가 있었습니다. |
| 파트너는 생기지만 EDID가 비어 있음 | EC의 오른쪽 상태와 HPD high가 도착했는지 확인합니다. 충전기를 뺐을 때 이미 꽂힌 HDMI의 갱신과 영상이 돌아온 사례가 있지만, 같은 조작으로 돌아오지 않은 회차도 있었습니다. |
| EDID는 읽히지만 LG가 무신호 | AUX 레인 상태와 링크 훈련 오류(`-110`), EC 방향과 QMP 방향을 비교합니다. EC가 `REVERSE`, QMP가 `NORMAL`이었던 실패와 동일 방향 재연결에서 두 값이 일치해 출력된 회차를 기록했습니다. |
| HDMI를 뺀 뒤 연결 기록이 남음 | Type‑C 파트너 해제, HPD low, EDID 0바이트를 각각 확인합니다. 이들이 정상이어도 USB 장치가 남을 수 있으니 `lsusb -t`도 비교합니다. |

첫 연결과 같은 방향 재연결을 따로 기록한 뒤, 180도 뒤집어 반복합니다. DP 경로는 **Type‑C 연결 → EC의 DP 상태 → HPD → AUX/EDID → 링크 훈련 → 실제 영상** 순으로 대조합니다. 실패 직후 여러 케이블을 동시에 움직이면 어느 변화가 영향을 줬는지 구분하기 어렵습니다.

## 관련 패치

- **프로젝트 PR #9 · 병합** — 왼쪽 USB0 HS PHY의 PLL 전원 `vdda-pll-supply`를 L6D에서 L9D로 수정했습니다. 대조 시험에서 L6D는 xHCI가 응답을 잃었고, L9D는 한 회차에서 480 Mbps 재열거 후 32 KiB 직접 읽기를 통과했습니다. L9D에서도 첫 연결은 한 번 끊겼습니다. 메인라인 DTS에는 당시 이미 L9D가 있었습니다. 사용 중인 DTB가 어느 소스에서 빌드됐는지 먼저 확인하세요. [PR #9](https://github.com/right-0903/linux-gaokun/pull/9)
- **Linux xHCI RFC** — `USB3_ONLY` 전환 뒤 컨트롤러가 응답을 잃는 문제의 계측 결과와 후속 조사 질문을 보냈습니다. [RFC](https://lore.kernel.org/r/CA+m4KrAQZeEUL68dwJnVpO_ftJSS1ed86_XgnbW1g=EN=xKRcA@mail.gmail.com/)
- **Linux 커널 A/B/C v1 · 발송, 병합 미확인** — A는 짧은 EC I²C 전송과 잘못된 PAN ACK 비트 인덱스를 처리합니다. B는 빈 EC 갱신과 오류를 구분하고 커넥터별 재처리를 다룹니다. C는 물리 분리 시 HPD low 전달과 DP 전환 전 방향 적용 순서를 수정합니다. 이 변경을 반영한 로컬 시험에서도 Type‑C 파트너가 처음부터 안 잡히는 경우는 남았습니다. [A](https://lore.kernel.org/r/CA+m4KrC5=QzYthdWOyeJy68OrgTCrKdYFRovD3vRC+V26NkqGw@mail.gmail.com/) · [B](https://lore.kernel.org/r/CA+m4KrA14J-3ovbau1EGjvwc1R4Maya3wzqD+n-_khotDhcRFQ@mail.gmail.com/) · [C](https://lore.kernel.org/r/CA+m4KrCtvNdz8o0abjKONb0Ys78VPk54egzCDydpvgyZs0pWuQ@mail.gmail.com/)

## 화면 방향은 정상인데 터치가 모서리로 몰릴 때

Himax SPI 터치의 좌표 범위가 화면 배치와 별개로 잘못될 수 있습니다. `venusdec2` 시험 부팅에서 DTB를 다시 빌드하면서 기존 좌표 보정이 빠졌고, 터치가 오른쪽 아래로 쏠렸습니다. 실행 중 DT의 X/Y 크기는 `25600/16000`, `evtest`의 멀티터치 축 최대값은 `15999/25599`였습니다.

- `grep -i -A8 himax /proc/bus/input/devices`로 실제 터치 이벤트 장치를 찾고, `sudo evtest /dev/input/eventN`에서 `ABS_MT_POSITION_X/Y` 범위를 확인합니다. 이벤트 번호는 부팅마다 달라질 수 있습니다.
- 이 기기의 검증된 DTB는 Himax SPI 노드의 `touchscreen-size-x = <2560>`, `touchscreen-size-y = <1600>`을 사용합니다. 축 교환·반전 속성은 유지합니다. 기대 최대값은 축 교환 뒤 `1599/2559`입니다.
- DTB를 새로 빌드할 때 두 값을 다시 확인하고, 시험 부팅에서 화면 네 모서리의 터치 위치를 검증합니다. 출력 방향 자체가 달라지는 증상은 그때 GDM과 사용자 세션의 화면 배치를 확인합니다.

이 범위는 저희 Arch 시험 커널과 Ubuntu 기반 easy-for-gaokun에서 사용한 Himax SPI 드라이버 기준입니다. 원본 linux-gaokun의 DKMS 드라이버는 자체 좌표 범위 `25600 × 16000`을 사용합니다. 실행 중 드라이버의 모듈은 `readlink -f /sys/bus/spi/devices/spi0.0/driver/module`로 확인할 수 있습니다(모듈로 빌드한 경우). 두 조합의 차이를 확인해 DTS 단독 수정 PR을 닫았습니다. [Original driver change](https://github.com/right-0903/linux-gaokun/commit/de126d3a886d9a790dc18c0f54d690b3a4607137) · [PR #10](https://github.com/right-0903/linux-gaokun/pull/10)
