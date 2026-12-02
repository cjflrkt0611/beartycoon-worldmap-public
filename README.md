# 베어타이쿤 월드맵 (W07)

마인크래프트 **Java 26.2**용 6000×6000 판타지 월드맵입니다. 팀 로컬 개발 서버에 넣어 쓰는 작업본입니다.

## 받기
[Releases](../../releases/latest)에서 최신 zip을 받습니다. 2026-12-02 판은 `BearTycoon_W07_Worldmap_20261202.zip`(약 272MB)입니다.

SHA256: `ddc58daf24e76330ddafce998a4cf9720bc11804470a8bae6b29668a6dc340d7`

## 서버에 설치 (권장)
1. **서버를 끕니다.** 기존 세계 폴더(기본 이름 `world`)는 따로 복사해 백업합니다.
2. zip을 풀어 나온 `BearTycoon_W07_Worldmap` 폴더를 **서버 폴더**에 넣습니다. `server.properties`와 같은 위치입니다.
3. `server.properties`를 다음처럼 고칩니다.
   ```
   level-name=BearTycoon_W07_Worldmap
   gamemode=creative
   ```
   (`gamemode=creative`는 맵 작업용일 때 권장. 줄 끝에 주석을 붙이면 값으로 읽히니 붙이지 마세요.)
4. 서버를 켭니다. 로그에 `Preparing level "BearTycoon_W07_Worldmap"`가 찍히고 바로 `Done`이 나오면 정상입니다.
   - 아래 경고 3줄은 원래 만든 PC의 모드 흔적입니다. 무시해도 됩니다.
     ```
     Missing data pack essential_commands
     Missing data pack fabric-convention-tags-v2
     Missing data pack server_translations_api
     ```
   - `/datapack list enabled`를 치면 `twilight_autumn`, `beartycoon_boundary`, `bt_place` 세 개가 보여야 합니다.
5. 처음 들어가면 맵 정보가 바뀌지 않도록 OP가 `/gamemode creative`로 바꿔 작업합니다.

**확인된 것:** 26.2 **바닐라 전용 서버**(Java 25)에서 위 순서대로 열어 봤습니다. 세계 열림, 데이터팩 3개 켜짐, 설치 도구의 보관 차원과 점수판까지 정상이었습니다.

**확인 안 된 것:**
- Paper·Spigot 계열 서버에서는 시험하지 않았습니다. 이 계열은 지옥·엔드 세계 폴더를 따로 나누므로, 꼭 사본에서 먼저 열어 보세요.
- 여러 명이 동시에 접속한 상태는 시험하지 않았습니다.

## 싱글플레이에서 보기
`BearTycoon_W07_Worldmap` 폴더를 `%APPDATA%\.minecraft\saves\`에 넣습니다. Mac은 `~/Library/Application Support/minecraft/saves/`입니다. 26.2 싱글플레이 목록에서 **"W07 건축배치 (작업용)"**을 엽니다.

## 들어 있는 것
- **지역:** 로비 마을, 엘프 숲(고목), 화산 폐마을, 바다 네 섬, 바람 고원(폭포 동굴), 사막, 늪, 툰드라 설산, 황혼의 숲, 그리고 지역 사이 접경 지형.
- **데이터팩(세계 폴더 안 `datapacks/`에 이미 들어 있음):**
  - `bt_place`: 게임 안 건축물 설치 도구입니다. 치트 권한 없이 `/trigger`로 동작합니다.
    - **G 키**(조작 설정의 '빠른 동작'), 또는 ESC 화면의 **[건축물 설치]** 버튼으로 엽니다.
    - 위 방법이 안 되면 채팅에 `/trigger bt_p set 1`을 칩니다.
    - **주의:** 고른 건물과 미리보기 자리를 서버 전체가 하나로 같이 씁니다. 여러 명이 동시에 쓰면 서로 섞이니, **한 번에 한 사람만** 쓰세요.
  - `twilight_autumn`: 황혼의 숲 단풍 바이옴입니다.
  - `beartycoon_boundary`: 맵 경계입니다.

## 알아 둘 것
- 아직 작업 중인 판입니다. 길·다리, 나무, 강·해안은 뒤 단계에서 바뀝니다.
- 지금 맵에는 일반 나무와 흙길이 없습니다. 건축 배치 작업을 위해 걷어 낸 상태이고, 큰 고목은 남아 있습니다.
- 사용 조건은 제작자에게 문의해 주세요. 별도 라이선스를 정하지 않았습니다.
