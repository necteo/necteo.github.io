---
title: 'Windows 11 노트북에 Nyarch Linux 듀얼부팅 설치'
published: 2026-11-28
description: 'IdeaPad 5 Pro에 Nyarch Linux를 Windows와 함께 설치하면서 겪은 문제와 해결, 명령어 정리'
author: 'necteo'
tags: ['Linux', 'Nyarch', 'Arch', 'Dual Boot', 'Windows']
category: 'Linux'
draft: false
---

거의 안 쓰던 노트북(Lenovo IdeaPad 5 Pro 14ITL6)에 **Nyarch Linux**를 깔아 봤다. Windows를 완전히 지울까 고민했지만, 처음이라 안전하게 **듀얼부팅**으로 결정했다.

## Nyarch Linux란?

- **Arch Linux 기반** 배포판
- GNOME 데스크톱에 애니메이션 감성 테마가 기본 적용
- Arch 기반이라 **롤링 릴리스**: 업데이트가 잦고, 가끔 직접 손봐야 할 때가 있다

## 노트북 사양 체크

| 항목 | 내용 |
|---|---|
| CPU | Intel 11세대 (Tiger Lake) |
| SSD | 512GB (C: 약 476GB) |
| Wi-Fi | Intel 칩이면 리눅스에서 기본 드라이버로 동작 |

와이파이 칩은 라이브 USB로 부팅한 뒤 아래 명령으로 확인할 수 있다. `Intel`이 보이면 걱정할 필요 없다.

```bash
lspci | grep -i network
```

## 1. Windows에서 준비하기

### BitLocker(장치 암호화) 확인

암호화가 켜진 상태에서 파티션이나 BIOS를 건드리면 **48자리 복구 키**를 요구할 수 있다. Windows 11 **Home**에는 "BitLocker" 메뉴가 없고 **설정 → 개인 정보 및 보안 → 장치 암호화**로 나온다.

가장 확실한 확인 방법은 관리자 터미널에서:

```bash
manage-bde -status C:
```

`보호 해제(Protection Off)`면 신경 쓸 필요 없다. 켜져 있다면 `aka.ms/myrecoverykey`에서 복구 키를 저장해 두고 끄는 게 안전하다.

### 빠른 시작 끄기

제어판 → 전원 옵션 → **전원 단추 작동 설정** → **현재 사용할 수 없는 설정 변경** → **빠른 시작 켜기** 체크 해제

### 최대 절전 모드 끄기

```bash
powercfg /h off
```

듀얼부팅에서는 계속 꺼 두는 게 안전하다.

## 2. C 드라이브 축소 실패: `$Mft` 문제

디스크 관리에서 C:를 150GB 줄이려 했는데 이런 메시지가 떴다.

> 이동할 수 없는 파일이 있는 지점을 벗어나 볼륨을 축소할 수 없습니다.
> 사용할 수 있는 축소 공간 크기(MB): 13913

이벤트 뷰어 → Windows 로그 → 응용 프로그램에서 **이벤트 ID 259**를 필터링하면 막고 있는 파일이 나온다. 내 경우는 `\$Mft::$DATA`였다.

| 막는 파일 | 해결 |
|---|---|
| `hiberfil.sys` | `powercfg /h off` |
| `pagefile.sys` | 가상 메모리 잠시 끄기 |
| `System Volume Information` | 시스템 보호(복원 지점) 잠시 끄기 |
| `$Mft` 등 `$` 시작 파일 | **Windows 안에서는 못 옮김** |

`defrag C: /X`로 빈 공간 모으기도 해 봤지만 `$Mft`는 움직이지 않아 그대로였다. 결국 **리눅스 쪽 도구로 줄이기로** 했다.

## 3. 설치 USB 만들기

- 8GB 이상 USB (**안의 내용은 전부 지워진다**)
- Nyarch 공식 사이트에서 ISO 다운로드
- **Rufus** 설정

| 항목 | 선택 |
|---|---|
| 파티션 구성 | GPT |
| 대상 시스템 | UEFI (CSM 아님) |
| 모드 선택 창 | **DD 이미지 모드** |

> 처음 쓰려던 USB는 파일을 백업하다 손으로 못 잡을 만큼 뜨거워져서 포기했다. 설치나 파티션 작업 도중 USB가 멈추면 위험하니, 상태가 의심스러운 USB는 쓰지 말자.

### BIOS 설정과 부팅

- **F2**: BIOS 진입 → Security → **Secure Boot 끄기**
- **F12**: 부팅 장치 선택 → USB
- 키가 안 먹히면 측면의 **Novo 버튼**(작은 구멍)을 클립으로 누른다

## 4. 설치: "함께 설치"로 해결

라이브 부팅 후 설치 프로그램(Calamares)의 파티션 단계에서 **"함께 설치(Install alongside)"**를 선택했다. 설치 프로그램이 NTFS 파티션을 **직접 줄여 주기 때문에** Windows에서 막혔던 `$Mft` 문제를 그대로 넘어갈 수 있었다. GParted를 따로 쓸 필요도 없었다.

요약 화면에서 확인한 내용:

- C:(nvme0n1p3) 475GB → **325GB로 크기만 조정** (포맷이나 삭제 없음)
- 새 파티션 `boot` 2GB, `root` 약 149GB (ext4)
- EFI 파티션(100MB)은 **포맷 없이 공유**
- `/boot`가 별도 파티션이라 EFI 100MB가 작아도 문제없음

**요약 화면에서 NTFS 파티션에 "포맷"이나 "삭제"가 붙어 있다면 절대 진행하면 안 된다.**

## 5. 설치 후 할 일

### Windows 디스크 검사

리눅스로 NTFS 크기를 줄이면 "검사 필요" 표시가 남는다. 볼륨 축소를 다시 눌러 보니 "볼륨이 손상된 것 같다"는 메시지가 떴는데, 실제 손상이 아니라 이 표시 때문이다.

```bash
chkdsk C: /f
```

`Y`를 입력하고 재부팅하면 부팅 중에 검사가 돈다. 이때 부팅 메뉴에서 **Windows**를 골라야 한다.

### 되돌려 둘 설정

- 페이지 파일: 가상 메모리 **자동 관리** 다시 체크
- 시스템 복원: **시스템 보호 사용** 다시 켜기
- 최대 절전 모드: **꺼 둔 채로 유지**
- Secure Boot: **꺼 둔 채로 유지** (켜면 Nyarch가 부팅 안 될 수 있음)

### Windows와 시간 맞추기

듀얼부팅하면 시계가 9시간쯤 틀어질 수 있다.

```bash
sudo timedatectl set-local-rtc 1
```

### 와이파이 비밀번호를 매번 물어볼 때

비밀번호가 사용자 키링에 저장돼 있어서, CLI 부팅이나 자동 로그인 상황에서는 잠긴 키링을 못 열어 생기는 문제다. 시스템 전체에 저장하면 해결된다.

```bash
nmcli connection show
sudo nmcli connection modify "와이파이이름" wifi-sec.psk-flags 0 connection.permissions ""
sudo nmtui
```

`nmtui` 메뉴에서 비밀번호를 다시 넣으면 터미널 기록에 비밀번호가 남지 않는다.

## 6. 첫 업데이트에서 만난 의존성 오류

`sudo pacman -Syu`를 했더니 이런 오류가 났다.

```
installing boost-libs (...) breaks dependency 'libboost_...' required by dwarfs
```

**의미**: boost를 새 버전으로 올리면, 옛 boost에 맞춰 만들어진 `dwarfs`가 깨진다.

원인을 추적해 보니:

```bash
pacman -Qi dwarfs | grep -E "Required By"   # → gearlever
pacman -Si dwarfs                            # → not found (AUR 패키지)
```

AUR 패키지라 boost 업데이트를 따라가지 못한 것이었다. 해결:

```bash
sudo pacman -Rdd dwarfs      # 의존성 무시하고 dwarfs만 삭제
sudo pacman -Syu             # 전체 업데이트
yay -Ss dwarfs               # 대체 패키지 검색
sudo pacman -S dwarfs-bin    # nyarch-repo의 미리 빌드된 버전 설치
pacman -Dk                   # 의존성 검사 → 오류 없음
```

검색 결과에서 **`nyarch-repo/dwarfs-bin`**을 골랐다. Nyarch 공식 저장소 패키지라 AUR보다 관리가 잘 되고, 컴파일 없이 바로 설치된다.

### 교훈

- 업데이트는 항상 **`sudo pacman -Syu`** 또는 **`yay`**로 전체 업데이트
- `sudo pacman -Sy 패키지`처럼 **일부만 업데이트하지 말 것**
- 오류가 나면 **"required by" 뒤의 패키지 이름**부터 확인
- 같은 프로그램이 공식 저장소에 있으면 AUR보다 그쪽을 쓰기
- 큰 업데이트 전에는 archlinux.org 첫 화면의 **뉴스** 확인

## 명령어 정리

### pacman

| 명령어 | 뜻 |
|---|---|
| `sudo pacman -Syu` | 시스템 전체 업데이트 |
| `sudo pacman -S 이름` | 설치 |
| `sudo pacman -R 이름` | 삭제 |
| `sudo pacman -Rdd 이름` | 의존성 무시하고 강제 삭제 (주의) |
| `pacman -Q` | 설치된 패키지 목록 |
| `pacman -Qi 이름` | 설치된 패키지 상세 정보 |
| `pacman -Si 이름` | 저장소 패키지 정보 |
| `pacman -Dk` | 의존성 깨진 곳 검사 |
| `--ignore 이름` | 업데이트에서 특정 패키지 제외 |

옵션 글자: `S` 저장소에서 가져오기, `y` 목록 새로 받기, `u` 업그레이드, `R` 삭제, `Q` 설치된 것 조회, `i` 상세 정보, `d` 의존성 검사 건너뛰기

### yay (AUR 도우미)

| 명령어 | 뜻 |
|---|---|
| `yay` | 공식 + AUR 전체 업데이트 |
| `yay -S 이름` | 설치 |
| `yay -Ss 단어` | 검색 |

패키지 이름 뒤 `-bin`은 미리 빌드된 버전, `-git`은 개발 중인 최신 버전이다.

### 자주 쓰는 것

| 명령어 | 뜻 |
|---|---|
| `sudo` | 관리자 권한으로 실행 |
| `\|` | 앞 명령 결과를 뒤 명령으로 넘기기 |
| `grep 단어` | 그 단어가 들어간 줄만 보기 |
| `which 이름` | 프로그램 설치 여부와 위치 |
| `man 이름` | 명령어 설명서 |

### 시스템 설정

| 명령어 | 뜻 |
|---|---|
| `sudo systemctl set-default multi-user.target` | 부팅 시 CLI로 |
| `sudo systemctl set-default graphical.target` | 부팅 시 그래픽으로 |
| `sudo systemctl start gdm` | 지금 그래픽 화면 켜기 |
| `Ctrl + Alt + F3` / `F1` | CLI 화면 ↔ 그래픽 화면 전환 |

### Windows

| 명령어 | 뜻 |
|---|---|
| `manage-bde -status C:` | BitLocker 상태 확인 |
| `powercfg /h off` | 최대 절전 모드 끄기 |
| `defrag C: /X` | 빈 공간 모으기 |
| `chkdsk C: /f` | 디스크 오류 검사 및 수정 |

## 마무리

Windows 안에서 C 드라이브가 안 줄어서 막혔을 때 꽤 당황했는데, 결국 설치 프로그램의 "함께 설치"가 다 해결해 줬다. Arch 계열은 업데이트하다 가끔 깨지지만, 오류 메시지에서 **"required by" 뒤의 패키지 이름**만 잘 읽으면 대부분 원인을 찾을 수 있다.
