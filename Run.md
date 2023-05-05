# Run Command

```bash
moon script.lua [args]
```

run 을 프로세스로 구동하기 : 스크립트 파일 디렉토리로 워킹 디렉토리를 변경해야 합니다:

## Run Options
프로세스를 시작하기 위한 몇가지 옵션이 있습니다:
* thread: 워커 쓰레드 넘버, 기본 값은 다음 함수의 결과값이다 `std::thread::hardware_concurrency()`
* enable_stdout : 콘솔 로그를 볼지를 결정, 기본 값은 `true`
* logfile: 로그 파일 경로 이름, 기본 값은 비어있으며, 로그를 작성하지 않는다.
* loglevel: 로그 수준, 기본 값은 `DEBUG`. 추가 옵션으로 `DEBUG`,`INFO`,`WARN`,`ERROR`

실행 옵션을 설정하려면, 스크립트 파일의 시작 부분에 다음과 같이 코드를 작성합니다:

```lua
---__init__
if _G["__init__"] then
    local arg = ... --- 명령어 라인 매개변수
    return {
        thread = 16,
        enable_stdout = true,
        logfile = string.format("log/moon-%s-%s.log", arg[1], os.date("%Y-%m-%d-%H-%M-%S")),
        loglevel = 'DEBUG',
    }
end
```