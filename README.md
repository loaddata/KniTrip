# Wool Road — live config

Android 게임 **Wool Road**가 실행할 때 읽어가는 설정 파일을 서빙하는 저장소다.
게임 소스는 여기에 없다.

```
live/remote_config.json   ← 설치된 앱이 읽는 파일
```

https://loaddata.github.io/wool_road/live/remote_config.json

## 왜 공개인가

전 세계 설치본이 주소 하나로 읽어가야 하므로 공개여야 한다. GitHub Pages는
공개 저장소에서만 무료로 동작한다.

## 직접 고치지 말 것

이 파일의 정본은 게임 저장소에 있고, 발행 스크립트가 여기로 덮어쓴다.
여기서 고친 내용은 다음 발행 때 사라진다.

## 여기에 절대 들어가지 않는 것

- AdMob 앱 ID / 광고 단위 ID
- GameAnalytics 게임 키 / 시크릿 키
- 키스토어, 비밀번호, 토큰, 서명 정보
- 게임 소스, 레벨 데이터, 밸런스 수치
- 개인·회사 이메일 주소나 실명

여기 올라가는 것은 **기능 스위치(true/false)와 광고 빈도 숫자뿐**이다.
공개돼도 악용할 수 없는 값만 둔다.

## 문의

savedatawayapp@gmail.com
