<p align="center">
  <img src="screenshots/title.png" alt="세인트 세이야 황금전설 한글 타이틀 화면" width="512">
</p>

# 세인트 세이야 황금전설 한글 패치 v0.8

패미컴 일본판 **聖闘士星矢 黄金伝説**을 한국어로 즐길 수 있는 비공식 패치입니다. 한글 타이틀과 대사, 메뉴, 기술명을 담았습니다. **이어 하기**에서는 한글 16자로 진행 상황을 복원합니다.

**[한글 패치 ZIP 다운로드](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kr/releases/download/v0.8/Saint-Seiya-KR-v0.8-BPS.zip)** · [릴리스 안내](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kr/releases/tag/v0.8) · [상세 사용법](docs/guide.txt) · [해시 목록](docs/hashes.txt)

압축 파일에 BPS 패치 2종과 오프라인 암호 도우미, 사용 안내서가 들어 있습니다. 게임 ROM은 포함하지 않습니다.

## 패치 선택과 적용

| 사용 환경 | 패치 | 저장할 파일명 |
| --- | --- | --- |
| 일반 EverDrive N8용 · MMC5 | [SEIYA5.bps](patches/SEIYA5.bps) | `SEIYA5.nes` |
| 매퍼 24 지원 호환팩용 · VRC6 | [SEIYA24.bps](patches/SEIYA24.bps) | `SEIYA24.nes` |

1. 보유한 일본판 원본의 크기와 해시를 아래 표에서 확인하세요.
2. Floating IPS 등 BPS를 지원하는 패처에서 기기에 맞는 패치 **하나만** 골라 일본판 원본에 적용하세요.
3. 결과를 새 파일로 저장하고 패치 후 해시가 일치하는지 확인하세요. 에뮬레이터로 열거나 팩의 SD 카드에 복사하면 됩니다.

## 패치 전후 해시

16바이트 iNES 헤더를 포함한 파일 전체를 기준으로 계산했습니다. [전체 해시 목록](docs/hashes.txt)에서 MD5, SHA-1과 패치 파일의 해시도 확인할 수 있습니다.

| 구분 | 파일 | 크기(바이트) | CRC32 |
| --- | --- | ---: | --- |
| 패치 전 | `Saint Seiya - Ougon Densetsu (Japan).nes` | 262,160 | `74641D58` |
| 패치 후 · MMC5 | `SEIYA5.nes` | 786,448 | `BC809AFE` |
| 패치 후 · VRC6 | `SEIYA24.nes` | 524,304 | `780C5730` |

**SHA-256**

```text
Saint Seiya - Ougon Densetsu (Japan).nes
4a455c581737c16335a8d83fc9fc623d9f6fe0933b887df1169655f307d66a3c

SEIYA5.nes
8d1082b29203a4d8e095bbcd58a80fbc98ba03ed1dedd0169450422dbbd5c009

SEIYA24.nes
38554bdee6bbd61e32f072d56c53ecb7d9bcdc0b9740ef3d29b72dfaaa4ff6e4
```

## 게임 화면

<table>
<tr>
  <td align="center"><a href="screenshots/birth.png"><img src="screenshots/birth.png" alt="생년월일과 별자리" width="384"></a><br>생년월일과 별자리</td>
  <td align="center"><a href="screenshots/field.png"><img src="screenshots/field.png" alt="성역의 시작 지점" width="384"></a><br>성역의 시작 지점</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/dialogue.png"><img src="screenshots/dialogue.png" alt="세이야와 카시오스의 대결" width="384"></a><br>세이야와 카시오스의 대결</td>
  <td align="center"><a href="screenshots/training.png"><img src="screenshots/training.png" alt="마린의 특훈" width="384"></a><br>마린의 특훈</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/menu.png"><img src="screenshots/menu.png" alt="필드 메뉴" width="384"></a><br>필드 메뉴</td>
  <td align="center"><a href="screenshots/equipment.png"><img src="screenshots/equipment.png" alt="능력치와 골드 크로스" width="384"></a><br>능력치와 골드 크로스</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/power.png"><img src="screenshots/power.png" alt="코스모 파워 배분" width="384"></a><br>코스모 파워 배분</td>
  <td align="center"><a href="screenshots/stats.png"><img src="screenshots/stats.png" alt="상대 능력치 확인" width="384"></a><br>상대 능력치 확인</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/meteor.png"><img src="screenshots/meteor.png" alt="페가수스 유성권" width="384"></a><br>페가수스 유성권</td>
  <td align="center"><a href="screenshots/comet.png"><img src="screenshots/comet.png" alt="페가수스 혜성권" width="384"></a><br>페가수스 혜성권</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/save.png"><img src="screenshots/save.png" alt="한글 암호 16자" width="384"></a><br>한글 암호 16자</td>
  <td align="center"><a href="screenshots/continue.png"><img src="screenshots/continue.png" alt="한글 암호로 이어 하기" width="384"></a><br>한글 암호로 이어 하기</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/versus.png"><img src="screenshots/versus.png" alt="대전 모드 2P 입력" width="384"></a><br>대전 모드 2P 입력</td>
  <td align="center"><a href="screenshots/duel.png"><img src="screenshots/duel.png" alt="선공 선택" width="384"></a><br>선공 선택</td>
</tr>
</table>

## 16자 한글 암호로 이어 하기

필드 메뉴의 **암호**를 선택하면 한 줄에 여덟 글자씩 표시됩니다. 두 줄이 한 개의 암호입니다. 화면을 사진으로 찍어 두면 편합니다.

1. 타이틀에서 SELECT로 **이어 하기**를 고르고 START를 누르세요.
2. 위쪽 줄부터 왼쪽에서 오른쪽으로 한 글자씩 입력하세요. 좌우 방향키로 자음과 모음을 고르고 A로 확정합니다. ‘달’은 **ㄷ → ㅏ → ㄹ** 순서입니다.
3. 받침이 없는데 받침을 물으면 **−**를 고르세요. 빈칸은 자동으로 들어갑니다. 16번째 글자를 입력하면 게임이 암호를 확인합니다.

B는 한 단계 취소, 위아래 방향키는 글자 이동입니다. **다시 입력**이 뜨면 틀린 글자를 고친 뒤 16자를 모두 채운 상태에서 START를 누르세요.

ZIP에 든 `암호 도우미.html`을 브라우저로 열면 글자별 패드 조작을 볼 수 있습니다. 인터넷 연결 없이 쓸 수 있습니다. 일본판과 이전 시험판의 암호는 [상세 사용법](docs/guide.txt)을 참고하세요. 두 패치의 16자 암호는 서로 호환됩니다.

## 확인한 범위

- 두 패치에서 각각 대사 화면 520개를 출력해 번역 데이터와 대조했습니다.
- FCEUmm, Mesen, Nestopia에서 암호 생성과 복원, 수정, 대전 모드를 확인했습니다.
- 실제 패미컴과 카트리지에서의 동작, 처음부터 엔딩까지의 연속 플레이는 아직 확인하지 못했습니다.

글꼴은 갈무리11 Condensed를 바탕으로 제작했습니다. [갈무리 글꼴 라이선스](docs/Galmuri-OFL.txt) · [오류 제보](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kr/issues)
