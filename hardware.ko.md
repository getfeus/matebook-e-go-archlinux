# 설치 후 장치 점검과 패치 기록

[원본 linux-gaokun 지원표](https://github.com/right-0903/linux-gaokun)에서 USB, USB-PD, USB-C DisplayPort Alt Mode는 작동으로 분류합니다. DP 항목에는 UCSI PPM 초기화 문제도 언급돼 있습니다. 아래는 GK-W7X (BIOS 2.18)와 로컬 커널에서 관찰한 결과입니다. 포트, 플러그 방향, 연결 순서에 따라 결과가 달랐습니다.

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
