# 수정 내역과 업스트림 제출 추적

기본 커널은 2026-11-30에 점검했습니다. 2026-12-05에는 RPMh v2 제출과 Gaokun PR #9 병합을, 2026-12-14에는 Gaokun C 1/2 후속 v3 발송과 자동 리뷰 결과를 확인했습니다. 2026-12-15에는 Qualcomm BCM 패치의 `char-misc-next` 병합을 확인했습니다. 같은 날 PAN ACK 문제는 Gaokun UCSI B v5에서 해결된 것을 확인했습니다. 2026-12-16에는 Ilpo Järvinen이 Huawei EC의 짧은 I²C 전송 수정(A 1/2 독립 v3)을 `review-ilpo-next`에 적용했습니다. 이 문서는 Huawei MateBook E Go GK-W7X에서 사용 중인 Arch Linux 커널의 변경과 관련 제출물을 추적합니다. 커널 업데이트 전에는 각 항목을 새 소스·설정·DTB와 대조해야 합니다.

현재 기본 항목은 `venusrail1`, 실행 버전은 `7.3.4-gaokun3-touchtest1-venusrail1`입니다. 이전 `venuspsci3`는 복구 항목입니다. `venusrail1`은 7.3.4 기준 커널을 다시 빌드하고 오른쪽 USB2 전원 참조를 바꾼 구성입니다. 화면과 터치는 실기 확인했습니다. 각 항목의 커널 본류 병합 여부는 아래 링크에서 재확인해야 합니다.

[남은 리눅스 이슈와 실기 조사 우선순위](hardware.ko.md#남은-리눅스-이슈와-우선순위)

## 기본 커널에서 확인한 변경

| 항목 | 현재 기준 상태와 확인 범위 | 추적 정보 |
| --- | --- | --- |
| 오른쪽 USB2 PHY PLL 전원 | `L4B`. 이전 `L6B`에서 우측 DP 방향 변경 뒤 USB가 응답하지 않던 조건을 `L4B`로 바꾼 계측 커널에서 확인했습니다. DP 전환 전후 USB 응답, 실제 영상, 분리 후 USB 3 읽기가 성공했습니다. 이 시험은 깨어 있는 상태의 한 회차입니다. | [Gaokun 기존 커밋 1ddd1bf](https://github.com/right-0903/linux-gaokun/commit/1ddd1bf08a20aece79b3132863ac03f5fbd24577) · [Linux 상류 최초 장치 트리](https://github.com/torvalds/linux/commit/1401ae5c28a259f684ccba7b460884b88f863596) |
| 왼쪽 USB0 PHY PLL 전원 | `L9D`. Gaokun 프로젝트 `main`에 병합 완료. | [PR #9](https://github.com/right-0903/linux-gaokun/pull/9) · [병합 커밋 c66411c](https://github.com/right-0903/linux-gaokun/commit/c66411c19082138fd83d82d2c9b63cb5eb3b6bea) |
| 터치스크린 GSI | SPI 드라이버의 `qcom,force-gsi-mode` 지원과 DTB의 속성이 존재합니다. | [프로젝트 커밋 f6b55e5](https://github.com/right-0903/linux-gaokun/commit/f6b55e5440ddc852846af062afc07d7230d8952a) |
| Himax 터치 좌표 | 현재 시험한 Himax 드라이버에서 2560 × 1600 좌표계를 사용합니다. 드라이버별 범위 차이에 유의해야 합니다. 화면·터치는 `venusrail1` 시험 부팅에서 확인했습니다. | [드라이버별 설명](hardware.ko.md) · [PR #10, 종료](https://github.com/right-0903/linux-gaokun/pull/10) |
| Venus 디코더 | 로컬 기준 커널에 활성화되어 있습니다. FFmpeg의 H.264 디코딩과 브라우저 사용은 각각 따로 검증해야 합니다. | [하드웨어 안내](hardware.ko.md) |
| 클러스터 s2idle | 소스에 Gaokun3와 PSCI 상태 `0x4100c344`를 식별하는 v3 방식이 있습니다. | [PSCI v3 메일](https://lkml.iu.edu/2611.3/14481.html) |
| RPMh 깨우기 시각 | `KTIME_MAX` 처리가 로컬 소스에 있습니다. 위 PSCI 실기 시험도 이 별도 보호를 포함했습니다. | [PSCI v3 시험 조건](https://lkml.iu.edu/2611.3/14481.html) |
| EC 짧은 I²C 전송 | 기본 소스는 I²C 메시지 두 건 중 0건 또는 1건만 완료되면 `-EIO`를 반환합니다. | [A 1/2 독립 v3](https://erol.kernel.org/platform-driver-x86/git/0/plain/m?id=2169426a353c30224c644d01ac2c3c6295957dae) |
| DP 분리와 방향 | 기본 UCSI 소스에 물리적 분리 시 HPD 처리와 DP 전환 전 방향 적용 경로가 있습니다. 실기에서 첫 연결을 감지하지 못한 회차도 있습니다. v3의 USB 전용 전환 처리는 기본 커널에 적용하지 않았습니다. | [HPD v3 검증 범위](#hpd-v3-검증-범위) · [분리 통지 v2](https://lore.kernel.org/linux-usb/20261213085321.1636-1-getfeus@gmail.com/) · [방향 설정 v2](https://lore.kernel.org/linux-usb/20261213114850.1707-1-getfeus@gmail.com/) |
| 로컬 PAN 복구 | 기본 EC/UCSI 소스에 왼쪽 최초 ACK 관련 경로가 있습니다. 제출 시리즈의 상태와 독립적으로 유지·검증합니다. | [장치 점검 기록](hardware.ko.md) |
| PAN ACK 범위 | 기본 소스는 `BITS_PER_BYTE`를 기준으로 인덱스를 검사하는 v1 방식입니다. 커널 업데이트 때는 UCSI에서 마스크를 검증하는 B v5 구현과 대조합니다. | [B v5 2/3 커밋 a054493debb6](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/usb/+/a054493debb6a7e674ceafbdde44265d7f50d669) |
| RPMh flush 오류 반환 | 11월 30일에 점검한 기본 소스에서는 한 배치의 쓰기가 실패해도 뒤 배치의 성공이 앞선 오류를 덮을 수 있습니다. | [v2 제출 상태](#커널-메일-제출과-병합-확인-대상) |
| Qualcomm 인터커넥트 오류 반환 | 현재 기준 소스의 `qcom_icc_set()`은 BCM commit 결과를 반환하지 않습니다. 제출한 오류 전달 패치는 현재 기본 소스에 적용된 것으로 표시하지 않습니다. | [제출 메일](https://lkml.iu.edu/2611.3/10735.html) |

## 커널 메일 제출과 병합 확인 대상

발송, 자동 리뷰, 유지보수자 트리 적용, 메인라인 병합을 구분합니다. A와 C의 1/2, 2/2는 각 시리즈의 최초 제출 번호입니다. C의 v3 두 건은 모두 C 1/2의 후속이며, C 2/2 방향 설정은 독립 v2로 추적합니다.

| 시리즈 또는 패치 | 추적 링크 | 목적과 반영 상태 |
| --- | --- | --- |
| A 1/2 · 짧은 I²C 전송 | [적용 커밋 3cb1dc4f0c3e](https://kernel.googlesource.com/pub/scm/linux/kernel/git/pdx86/platform-drivers-x86/+/3cb1dc4f0c3e71e200863661b0477ebb9411ea78) · [독립 v3 원문 · platform-driver-x86](https://erol.kernel.org/platform-driver-x86/git/0/plain/m?id=2169426a353c30224c644d01ac2c3c6295957dae) · [linux-kernel](https://erol.kernel.org/lkml/git/21/plain/m?id=e145deb5824db4abcd018259d5033636b2c7c2fe) | **`review-ilpo-next` 적용 완료 · 메인라인 병합 대기.** 2026-12-15에 Pengyu Luo의 `Reviewed-by`를 반영해 독립 v3를 발송했습니다. 두 목록의 원문을 각각 `git am`으로 적용해 발송 전과 동일한 소스 트리를 확인했습니다. 12월 16일 Ilpo Järvinen이 코드 변경 없이 적용하고 `Reviewed-by`와 `Signed-off-by`를 추가했습니다. |
| A 2/2 · PAN ACK 인덱스 | [Ilpo에게 보낸 답장](https://erol.kernel.org/platform-driver-x86/git/0/plain/m?id=7cd22d9c57eefd15172a935ee7a1ce051771b900) · [B v5 2/3 커밋 a054493debb6](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/usb/+/a054493debb6a7e674ceafbdde44265d7f50d669) | **B v5 2/3에서 해결 · 별도 제출 종료.** UCSI가 검증한 포트 마스크 또는 0을 EC에 전달해 음수 시프트를 방지합니다. 메인라인 병합은 아래 Gaokun UCSI v5 2/3에서 추적합니다. |
| A v2, 0/2 · 이전 제출 | [커버](https://lkml.indiana.edu/hypermail/linux/kernel/2611.3/13128.html) · [1/2 짧은 I²C 전송](https://lkml.iu.edu/2611.3/13129.html) · [2/2 PAN ACK 인덱스](https://lkml.iu.edu/hypermail/linux/kernel/2611.3/13130.html) | 공개 원문에서 두 패치의 `diff --git` 경로가 줄바꿈으로 분리돼 1/2만 독립 v3로 다시 보냈습니다. |
| Gaokun UCSI v5 1/3 | [제출 메일](https://patch.msgid.link/20261205002923.1370-2-getfeus@gmail.com) · [커밋 8613773c8155](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/usb/+/8613773c8155eb61eebe69c673712090c644bc2a) | **`usb-testing` 적용 완료 · 메인라인 병합 대기.** 갱신 함수가 커넥터 번호, 빈 갱신, 읽기 오류를 구분해 반환합니다. |
| Gaokun UCSI v5 2/3 | [제출 메일](https://patch.msgid.link/20261205002923.1370-3-getfeus@gmail.com) · [커밋 a054493debb6](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/usb/+/a054493debb6a7e674ceafbdde44265d7f50d669) | **`usb-testing` 적용 완료 · 메인라인 병합 대기.** EC에 ACK를 보내기 전에 포트 범위와 갱신 대상을 검증합니다. |
| Gaokun UCSI v5 3/3 | [제출 메일](https://patch.msgid.link/20261205002923.1370-4-getfeus@gmail.com) · [커밋 1bacb021a2ff](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/usb/+/1bacb021a2ffd1a1a1a660b4251d7ec0e13ab682) | **`usb-testing` 적용 완료 · 메인라인 병합 대기.** 누락된 USB 이벤트의 지연 처리를 커넥터별로 예약하고 취소합니다. |
| B v1, 0/2 (UCSI 초기 제출) | [커버](https://lore.kernel.org/r/CA+m4KrA14J-3ovbau1EGjvwc1R4Maya3wzqD+n-_khotDhcRFQ@mail.gmail.com/) · [1/2](https://lore.kernel.org/r/CA+m4KrCZLr77+p4afs28pKy11GOVTbLmKyqHmPOpD38Lvodsmw@mail.gmail.com/) · [2/2](https://lore.kernel.org/r/CA+m4KrBqx-_TmWWcoGrYVpGwspxkxWXZ8eOmrT4kfHZECN117A@mail.gmail.com/) | 후속 v5 세 건이 2026-12-11에 Greg Kroah-Hartman의 [`usb-testing` 브랜치](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/usb/+log/refs/heads/usb-testing)에 적용됐습니다. |
| C 1/2 후속 v3 · HPD 해제 통지 | [커버](https://lore.kernel.org/linux-usb/179720998844.513.1797595033302301904.gaokun-hpd-v3@gmail.com/) · [1/2 물리 분리](https://lore.kernel.org/linux-usb/179720998845.513.5825495359366609789.gaokun-hpd-v3-1@gmail.com/) · [2/2 USB 전용 전환](https://lore.kernel.org/linux-usb/179720998845.513.9107295685391571966.gaokun-hpd-v3-2@gmail.com/) | **2026-12-14 발송 완료 · 유지보수자 리뷰 대기.** [Sashiko 자동 리뷰](https://sashiko.dev/#/patchset/179720998844.513.1797595033302301904.gaokun-hpd-v3@gmail.com)에서 두 건 모두 추가 지적이 없었습니다. [검증 범위](#hpd-v3-검증-범위) |
| C 1/2 · 이전 독립 v2 | [linux-usb](https://lore.kernel.org/linux-usb/20261213085321.1636-1-getfeus@gmail.com/) · [linux-kernel](https://lore.kernel.org/lkml/20261213085321.1636-1-getfeus@gmail.com/) · [stable](https://lore.kernel.org/stable/20261213085321.1636-1-getfeus@gmail.com/) | 2026-12-13 발송. 물리 분리 수정은 v3 첫 패치에 그대로 포함됐습니다. |
| C 2/2 · DP 전환 전 방향 설정 | [linux-usb](https://lore.kernel.org/linux-usb/20261213114850.1707-1-getfeus@gmail.com/) · [linux-kernel](https://lore.kernel.org/lkml/20261213114850.1707-1-getfeus@gmail.com/) · [stable](https://lore.kernel.org/stable/20261213114850.1707-1-getfeus@gmail.com/) | **2026-12-13 독립 v2 발송 완료 · 리뷰 대기.** Gaokun 드라이버에서 EC가 보고한 플러그 방향을 DP mux 설정과 HPD 통지 전에 적용합니다. UCSI 코어는 변경하지 않습니다. |
| C v1, 0/2 | [커버](https://lore.kernel.org/r/CA+m4KrCtvNdz8o0abjKONb0Ys78VPk54egzCDydpvgyZs0pWuQ@mail.gmail.com/) · [1/2 HPD low](https://lore.kernel.org/r/CA+m4KrA8u1reEQ8w0i8OXytM5SMhfu8sj_zSVJc5j8NpGv92vA@mail.gmail.com/) · [2/2 방향 순서](https://lore.kernel.org/r/CA+m4KrDGFVFYJcCA0HYQJN2cg76Wk63C-0pr+Q-3KsfWoKBd1A@mail.gmail.com/) | 1/2와 2/2는 원래 시리즈의 번호입니다. 두 패치를 각각 독립 v2로 제출했고, 공개 원문을 어느 순서로 적용해도 같은 소스 트리가 되는 것을 확인했습니다. |
| Qualcomm RPMh v2 · 배치 쓰기 오류 | [v2 스레드](https://lore.kernel.org/r/20261205-rpmh-flush-batch-v2-7d613ac2dff0@gmail.com/) · [Konrad의 v2 리뷰](https://lkml.iu.edu/hypermail/linux/kernel/2612.2/08057.html) · [v1 제출](https://lkml.iu.edu/hypermail/linux/kernel/2611.3/10726.html) · [Konrad의 v1 리뷰](https://lkml.rescloud.iu.edu/2611.3/16243.html) | **Konrad Dybcio의 `Reviewed-by` 획득 · 메인테이너 적용 대기.** 2026-12-05에 v2를 발송했습니다. 12월 18일 Konrad는 실제 장치에서 이 오류가 발생할지는 불확실하다고 덧붙였습니다. 뒤의 독립 배치를 계속 처리하면서 첫 쓰기 오류를 보존해 다음 호출에서 재시도합니다. [linux-arm-msm 원문](https://erol.kernel.org/linux-arm-msm/git/1/plain/m?id=9e6875024a4385f0c9bab91a1e83be515430b2e4)과 [linux-kernel 원문](https://erol.kernel.org/lkml/git/21/plain/m?id=999f236d46013302278d8d2e51c615d78fd0b965)을 Qualcomm `drivers-for-7.5` 기준에 각각 적용해 발송 전 검증본과 같은 소스 트리를 확인했습니다. |
| Qualcomm 인터커넥트 · BCM 오류 전달 | [제출 메일](https://lkml.iu.edu/2611.3/10735.html) · [리뷰](https://lkml.iu.edu/2611.3/10750.html) · [적용 커밋 29087cfa60d2](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/char-misc/+/29087cfa60d2ecb03d52d82f007ab4e675797007) · [병합 커밋 72e9f5b1d67e](https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/char-misc/+/72e9f5b1d67e0b230086d6004925adaf56e26268) | **`char-misc-next` 병합 완료 · Linux 7.5 메인라인 병합 대기.** BCM 요청 실패를 호출자에 전달해 이전 대역폭 요청을 복원합니다. 2026-12-14에 Greg Kroah-Hartman이 `icc-7.5-rc1` 태그를 병합했습니다. [기존 linux-next 커밋 e7fd7dfa813c](https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next/+/e7fd7dfa813c672d43aea2a1d0d3f4af77ac4a59)과 코드는 같고 작성자 이름이 Lee Youngjoon으로 정정됐습니다. |
| PSCI v3 | [s2idle의 Gaokun3 클러스터 상태 제한](https://lkml.iu.edu/2611.3/14481.html) | 이 장치의 `0x4100c344` 상태를 시스템 절전 시 제한 |
| SC8280XP PCIe 브리지 D3 제한 · Alex Robinson | [패치 원문](https://patchwork.kernel.org/project/linux-pci/patch/20261208213516.3216-2-alex@ironrobin.net/) · [실기 검증 결과](#pcie-브리지-d3-제한-실기-검증) | **2026-12-18 절전 복귀 성공 · 기본 커널 미적용.** PSCI v3 우회 없이 클러스터 절전을 허용한 상태에서 같은 부팅으로 복귀했습니다. 12월 19일 Konrad에게 결과를 전달했습니다. |
| USB0 xHCI RFC | [문제 보고와 질문](https://lore.kernel.org/r/CA+m4KrAQZeEUL68dwJnVpO_ftJSS1ed86_XgnbW1g=EN=xKRcA@mail.gmail.com/) | USB3_ONLY 전환 뒤 호스트 무응답. 코드 패치가 아닌 조사 메일 |

### PCIe 브리지 D3 제한 실기 검증

12월 11일에 절전 복귀 중 재부팅됐던 `irqwake2`에 Alex Robinson의 패치만 추가해 `irqd3off1`을 빌드했습니다. 커널 설정과 DTB는 동일했습니다. 12월 18일 시험에서 MSM 그래픽 드라이버와 클러스터 절전 상태 `0x4100c344`를 모두 활성화했습니다.

- 전원 버튼으로 절전에 들어갔다가 약 68.5초 뒤 로그인 화면으로 복귀했습니다. 부팅 ID는 유지됐고, 클러스터 `S2idle`은 0에서 1로 증가했습니다. `Rejected`는 1029로 그대로였습니다.
- 절전 진입 시 커널은 두 PCIe 루트 포트를 `D0`, 하위 장치인 NVMe와 Wi-Fi를 `D3hot`으로 기록했습니다. 복귀 직후 네 장치 모두 `D0`였습니다.

패치 적용 시험은 1회였고, 이전 실패 때는 PCIe 전원 상태를 기록하지 못했습니다. 브리지의 D3 진입이 재부팅 원인이었는지는 아직 확인되지 않았습니다. 시험 후 기존 PSCI 우회가 있는 기본 커널 `venusrail1`로 복귀했습니다.

### HPD v3 검증 범위

- **1/2 · 물리 분리.** 본체 쪽 USB-C 케이블을 뽑으면 DP 식별자와 연결 신호가 동시에 사라질 수 있습니다. 이때도 직전에 연결을 알렸던 포트에서 해제를 한 번 전달합니다. 실기에서 확인한 v2 코드와 동일하며 독립 적용이 가능합니다.
- **2/2 · USB 전용 전환.** USB-C 연결을 유지한 채 방향이 유효하고 USB 전용 모드와 HPD low가 함께 보고되면 해제를 전달합니다. 뒤이어 같은 해제를 알리는 DP low는 생략합니다. 모의 입력 `09 19 → 05 09`에서 v2의 누락과 v3의 해제 통지를 확인했습니다. 실기에서 수집한 오른쪽 포트 갱신 21건 중 USB 전용 보고는 첫 DP 연결 전 한 번뿐이었습니다.
- **적용 검증.** 보낸편지함의 원문에서 두 패치를 추출해 적용한 드라이버가 ARM64 빌드에 사용한 소스와 일치했습니다. v3 링크는 발송한 Message-ID를 기준으로 작성했습니다. [LG 전원을 다시 켰을 때의 무신호](hardware.ko.md#lg-전원을-다시-켠-뒤-dp-무신호)는 별도 조사 과제입니다.

## 관련 프로젝트 제출

- **Gaokun 프로젝트 병합 완료.** 2026-11-21에 `right-0903/linux-gaokun`의 `main`에 왼쪽 USB0 PHY PLL 전원 참조를 `L6D`에서 `L9D`로 바꾼 수정이 들어갔습니다. 당시 Linux 메인라인 장치 트리는 이미 `L9D`를 사용했습니다. [PR #9](https://github.com/right-0903/linux-gaokun/pull/9) · [병합 커밋 c66411c](https://github.com/right-0903/linux-gaokun/commit/c66411c19082138fd83d82d2c9b63cb5eb3b6bea)
- [Gaokun PR #10](https://github.com/right-0903/linux-gaokun/pull/10)은 Himax 드라이버별 좌표 범위가 다르다는 사실을 확인한 뒤 병합 없이 종료했습니다.
- [GNOME Mutter MR !5504](https://gitlab.gnome.org/GNOME/mutter/-/merge_requests/5504)는 화면 갱신 멈춤 완화 관련 제출입니다. 최신 리뷰와 CI 및 병합 상태는 해당 MR에서 확인해야 합니다.

## 업데이트 때 확인할 사항

- 제출 중인 변경이 새 소스에 병합됐는지, 변경된 구현과 로컬 패치가 동등한지 각각 대조합니다.
- DTB와 드라이버를 한 조합으로 검사합니다. 같은 장치의 서로 다른 Himax 드라이버는 좌표 범위가 다를 수 있습니다.
- `venusrail1`의 오른쪽 USB 전원 한 줄은 Linux 상류 및 Gaokun 프로젝트에 이미 존재합니다. 전체 Gaokun 최신 커밋의 다른 전원·내부 USB 변경은 별도 실기 확인이 필요합니다.
- 실기 시험 기록은 조건과 결과를 함께 보관합니다. 미실시 항목을 성공으로 취급하지 않습니다.
- 기존 로컬 작업 기록과 11월 26일 기준 제출 추적 문서는 이 목록의 자료입니다. Gaokun 프로젝트 전체 패치에 대한 대조는 진행 중입니다.
