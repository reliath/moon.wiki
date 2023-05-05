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

## 전체 예제

```bash
 moon redis_example.lua 1
```

redis_example.lua

```lua
---__init__
if _G["__init__"] then
    local arg = ...
    return {
        thread = 16,
        enable_stdout = true,
        logfile = string.format("log/moon-%s-%s.log", arg[1], os.date("%Y-%m-%d-%H-%M-%S")),
        loglevel = 'DEBUG',
    }
end

-- Define lua module search dir, all services use same lua search path
local path = table.concat({
    "./?.lua",
    "moon/lualib/?.lua"
    -- Append your lua search path
},";")

package.path = path .. ";"

local moon = require("moon")
moon.set_env("PATH", string.format("package.path='%s'", package.path))

--- command line args
local arg = load(moon.get_env("ARG"))()

---write your logic bellow---

local services = {
        {
            unique = true,
            name = "redis",
            file = "../service/redisd.lua",
            host = "127.0.0.1",
            port = 6379,
            timeout = 1000,
            poolsize = 4,
            threadid = 1,
        },
        {
            unique = true,
            name = "call_redis_service",
            file = "start_by_config/call_redis_service.lua"
            threadid = 2
        }
}

local addrs = {}
moon.async(function()
    for _, conf in ipairs(services) do
        local addr = moon.new_service(conf)
        --- if create service failed, we should terminate process
        if 0 == addr then
            moon.exit(-1)
            return
        end
        table.insert(addrs, addr)
    end
end)

---register process exit handle function
moon.shutdown(function()
    moon.async(function()
        for _, addr in ipairs(addrs) do
            moon.remove_service(addr)
        end
        moon.quit()
    end)
end)
``` 