# Selenium 웹 자동화 매크로

Python과 Selenium으로 브라우저 조작을 자동화해 본 개인 학습 프로젝트입니다. (2023)

## 기능

| 함수 | 내용 |
|---|---|
| `run_ex1` | 반응 속도 측정 페이지에서 버튼을 반복 클릭 |
| `run_ex2` | 스도쿠 사이트의 문제를 네트워크 응답에서 읽어 와 풀고, 정답을 화면에 입력 |
| `run_main` | 예약 페이지에서 날짜·시간·옵션을 차례로 선택하고 제출 |

## 구현 포인트

- **이미 열린 브라우저에 붙기**: Chrome을 `--remote-debugging-port`로 띄우고 Selenium이 `debuggerAddress`로 연결해, 로그인된 세션을 그대로 씀
- **화면 대신 네트워크에서 데이터 읽기**: Chrome 성능 로그(`goog:loggingPrefs` performance)에서 문제 API 응답을 찾아 보드 데이터를 얻음. 앞서 browsermob-proxy로 HAR을 잡는 방식도 시도
- **백트래킹 스도쿠 풀이**: 빈 칸에 1~9를 넣어 보고 행·열·3×3 칸 규칙에 맞지 않으면 되돌리는 재귀 풀이(`sudokuSolver.py`)
- **대기 처리**: `WebDriverWait` + `expected_conditions`로 페이지 로딩을 기다린 뒤 조작
- 접속 주소·예약 시각 같은 값은 `macro_config.py`로 분리

## 실행

```bash
pip install selenium webdriver-manager requests browsermob-proxy
```

1. `main.py`의 Chrome 경로를 내 환경에 맞게 고친다
2. `macro_config.py`에 주소와 시각을 넣는다(계정 값은 예시로만 두었다)
3. `main.py` 아래쪽에서 실행할 함수의 주석을 풀고 `python main.py`

## 기술

Python 3 · Selenium 4 · webdriver-manager · Chrome DevTools 성능 로그 · browsermob-proxy

> 학습용 코드입니다. 실제 사이트에 쓸 때는 그 사이트의 이용약관을 따라야 합니다.
