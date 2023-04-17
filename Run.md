# Run Command

```bash
moon script.lua [args]
```

run 을 프로세스로 구동하기 : 스크립트 파일 디렉토리로 워킹 디렉토리를 변경해야 합니다:

## Run Options
프로세스를 시작하기 위한 몇가지 옵션이 있습니다:
* thread: 워커 쓰레드 넘버, 기본 값은 다음 함수의 결과값이다 `std::thread::hardware_concurrency()`
* enable_stdout : 콘솔 로그를 볼지를 결정, 기본 값은 `true`
