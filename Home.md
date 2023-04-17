# Moon 서버 프레임워크 소개


moon은 액터 모델을 기반으로 하는 경량 게임 서버 프레임워크로, 최대한 간략한 코어 코드를 기반으로 액터 스케줄링과 루아 레이어 API 캡슐화를 구현합니다. Moon의 주요 목표는 게임 서버 개발을 위한 발판을 제공하는 것입니다. 즉 게임 서버로 바로 동작하지는 않습니다. 게임 로직 등은 직접 작성해야 합니다. 여기에 [데모](https://github.com/sniper00/MoonDemo)를 참고하시기 바랍니다. 이 프레임워크를 기반으로 게임 서버를 구축할 수 있습니다.

## 소스코드 Directory 구조

* `common` 프레임워크 공통 소스 디렉토리
* `lualib-src` 루아 C 모듈 소스 코드 디렉토리
* `moon-src` 프레임워크 소스 디렉터리
* `third`  3rd party 라이브러리 디렉토리
* `example` 샘플 디렉토리
* `lualib` 프레임워크의 lua 계층 캡슐화 디렉토리
* `service` 프레임워크에서 제공하는 공통 서비스

# 프레임워크 디자인

하드웨어 성능을 고려하여 Moon의 설계 방향은 멀티 코어의 이점을 최대한 활용하고 단일 프로세스 멀티 스레드 모드를 활용하는 것에 중점을 두고 있습니다. 디자인을 단순화하기 위해 `Asio` 라이브러리는 네트워크 및 스레드 통신의 기본 구성 요소로 사용됩니다. `Asio` 는 이미 오랫동안 검증된 크로스 플랫폼 비동기 IO 라이브러리이므로 플랫폼 관련 세부 사항에 신경을 쓸 필요가 없으며 복잡성을 아주 효율적으로 제어할 수 있습니다. Moon은 `One Thread One IoContext`의 스레드 스케줄링 모델을 채택하고 Lua 서비스는 Actor의 캐리어로 사용되며, 각 스레드는 하나 이상의 Lua Service를 가질 수 있습니다. 이로인한 디자인적 장점은 독점 스레드 서비스 및 공유 스레드 서비스를 실현할 수 있다는 것입니다.

* `독점 스레드 서비스`는 게이트웨이, DB 프록시 등과 같은 런타임 상주 서비스를 나타낼 수 있습니다. 이러한 서비스는 전체 시스템의 핫스팟이 되기 쉬우므로 응답성을 개선하고 다른 서비스의 스케줄링에 영향을 받지 않도록 독점적으로 스레드화해야 합니다.

* `공유 스레드 서비스`는 플레이어, 팀간의 복사 시나리오 등과 같이 런타임 중에 동적으로 생성 및 소멸되는 서비스를 나타낼 수 있습니다. 이러한 서비스는 일반적으로 기능적으로 서로 독립적이며 자연스럽게 분리할 수 있으므로 멀티 스레드를 활용해 처리 능력을 높일 수 있습니다.

`moon`이 제공하는 핵심 기능은 서비스를 생성하고 프로세스 내에서 반복되지 않는 ID를 제공하고, 서비스는 서로 메시지를 보낼 수 있으며, 각 서비스는 메시지 콜백을 등록하여 전송된 메시지를 수신하고, 각 서비스는 메시지에 의해 구동되며, 타이머도 메시지입니다. 가능한 한 모든 서비스가 동일한 프로세스에 있고, 서로 다른 서비스가 함께 작동하여 게임 서버 전체를 구성하도록 만들어 서비스 간 통신에서 상대방이 살아있는지 여부 또는 통신 데이터가 올바르게 도착하는지 여부에 대해 지속적으로 걱정할 필요가 없도록 하는 것이 좋습니다. 프로세스 내의 모든 서비스는 함께 생사를 같이하며, 게임 비즈니스에서 실수는 치명적일 수 있으므로 불완전한 시스템은 더 큰 피해를 유발할 수 있으므로 문제를 숨길 필요가 없습니다. 프레임 워크는 로직 코드로 `Lua`를 사용하며, `C++`을 이용해서 소량의 핵심 라이브러리 개발을 작성하고, 스크립팅 언어로 `Lua`를 사용하여 `C++`개발의 낮은 효율성을 보완하고, 견고함을 유지하기 위해서 Lua샌드 박스를 사용함으로서 자연스럽게 로직 계층 버그를 격리 할 수 있습니다.

Lua의 API 래퍼는 `스카이넷`을 기반으로 하므로 `스카이넷`과 많은 유사점이 있으며, 가장 큰 차이점은 스케줄링 방식입니다. 스카이넷은 스케줄링 큐와 서비스 메시지 큐를 사용하여 대략 균형 잡힌 스케줄링을 달성하고 동일한 서비스가 다른 스레드 간에 전환될 수 있지만, 달에는 스레드 메시지 큐만 있으며 서비스는 독점 또는 공유될 수 있습니다. 스레드를 사용하는 경우, 독점 스레드가 있는 서비스는 응답성이 더 높을 수 있으며 다른 서비스의 영향을 받지 않습니다. 게임의 경우, 서비스의 처리 능력이 게임 서버의 상한선이 되는 대규모 맵 전투 시나리오와 같이 분할하기 어려운 인기 있는 서비스가 종종 있으며, 전용 스레드는 이러한 서비스의 성능을 극대화할 수 있습니다. 다른 스레드 간에 서비스를 전환하면 응답성이 저하되고 성능에 영향을 미치는 경우가 많습니다.

오늘날 게임은 단일 게임 서버 프로세스를 `노드`라고 할 수 있고 여러 `노드`가 `클러스터`를 형성 할 수 있으며 `클러스터 서비스`는 간단한 프로세스 간 통신 기능을 제공하며 기본적으로 요구 사항을 충족 할 수 있기 때문에 서비스간에 상호 작용해야하는 경우가 종종 있습니다.

# 메시지 디자인

서비스는 내부적으로 메시지를 사용하여 통신하는데, 일반적으로 메시지 포인터를 전달하여 프로세스 간 통신보다 훨씬 효율적입니다.

```cpp
class message{
    private:
        uint8_t type_ = 0;// 메시지 유형
        uint32_t sender_ = 0;//발신자 서비스 아이디
        uint32_t receiver_ = 0;//수신자 서비스 ID
        int32_t sessionid_ = 0;//세션
        std::shared_ptr<moon::buffer> data_;//메시지 데이터
}
```

메세지 형식은 서로 다른 소스의 메시지를 구분하고 각각에 대해 서로 다른 코딩 및 디코딩 규칙을 사용자 정의하는 데 사용됩니다. lua 객체 직렬화 형식을 사용하는 lua type 메시지는 일반적으로 내부 서버 통신에 사용됩니다.

네트워크 메시지의 경우 sender는 socket fd, 타이머 메시지의 경우 sender는 timerid, 브로드캐스트 메시지의 경우 sender=0, 그 외의 경우에는 발신자 서비스 id를 의미합니다.

메시지의 데이터는 메세지 형식에 따라 인코딩되며, 논리 계층은 일반적으로 루아 객체를 직렬화하는 방법인 루아 인코딩에 사용됩니다.

Session ID는 요청-응답 모드에서 동기 코드와 같은 비동기 코드 작성을 용이하게 하기 위해 사용됩니다. 때때로 메시지를 보내고 메시지 처리 결과를 얻고자 할 때, SessionID와 함께 메시지를 보내고 lua concurrent을 바인딩하면 상대방이 이를 수신하고 세션아이디를 다시 보내 lua concurrent resume을 트리거할 수 있습니다, 다음 코드와 같이 other_service_id로 표시되는 서비스가 func_add 함수를 제공한다고 가정합니다:

```lua
moon.async(function()
    local res,err = moon.call("lua",other_service_id,"func_add",1,2)
    res가 아니라면
        print(err)
    else
        print(res) --output 3
    end
end)
```

# 메시지 등록

1. lua 메세지 타입에 대한 핸들러 함수 등록하기

```lua
local command = {}

command.HELLO = function()
    return "world"
end

moon.dispatch("lua", function(sender, session, cmd, ...)
    local f = command[cmd]
    if f then
        f(...)
    else
        error(string.format("Unknown command %s", tostring(cmd)))
    end
end)

--- 기타 서비스
moon.send("lua", id, "HELLO", ...)
```
2. 사용자 지정 메시지 유형 등록

```lua
local PTYPE_CLIENT = 100 --기본 제공 정의와 충돌을 방지하려면 100 이상(1-255)을 권장합니다.

moon.register_protocol({
	name = "client",
	PTYPE = PTYPE_CLIENT,
	pack = function(...) --선택 사항으로, 메시지를 보낼 때 호출됩니다.(moon.send, moon.call)
		-- body
	end,
	unpack = function(sz, len) --선택 사항, 메시지 수신 시 호출
		-- body
	end,
	dispatch = function(sender, session, ...)

	end
})

---사용자 정의 구문 분석이 필요한 경우, 성능 관련 상황에서 자주 사용되는 israw = true로 설정합니다.
moon.register_protocol({
	name = "client",
	PTYPE = PTYPE_CLIENT,
    israw = true,
	dispatch = function(msg)
        ---메시지 관련 정보 얻기
        ---'S' message:sender()
        ---
        ---'R' message:receiver()
        ---
        ---'E' message:sessionid()
        ---
        ---'Z' message:bytes()
        ---
        ---'N' message:size()
        ---
        ---'B' message:buffer()
        ---
        ---'C' C-Pointer + size

        ---온디맨드 액세스
        print(moon.decode(msg,"C"))
	end
})
```

# 메시지 보내기 및 받기
1. 콜백 접근 방식
moon에서 서비스 간 통신을 위해서는 메시지를 보내야 하는데, 이는 일반적으로 로직을 처리하기 위해 콜백 함수를 등록하여 비동기 프로세스를 수행합니다:

```lua
--발신자
--결과 콜백 처리를 위해서 먼저 등록한다
local command = {}

command.ADDRESULT = function(sender, result)
    print(result)
end

--여기서는 콜백 등록 로직이 생략되었습니다.

--메세지 보내기
moon.send('lua', serviceid,"ADD",1,2)
```

```lua
--수신측
local command = {}

command.ADD = function(sender, a,b)
    --발신자에게 결과 반환
    moon.send('lua', sender,'ADDRESULT', a+b)
end
```

# 콜백 함수를 루아 concurrent로 대체하기
moon.call 과 moon.response의 조합

* 발신자: 고유 ID를 생성하고, 동시 프로세스를 생성하고, ID-공동 작업자 매핑을 저장합니다. 메시지를 보내고, 수신자에게 동시 ID를 전송하고, 동시 스레드를 중단합니다.
* 수신자: 메시지를 수신하고 로직을 처리한 후 결과와 수신한 동시 ID를 발신자에게 반환합니다.
* 발신자: 일반 콜백 함수를 등록하고 결과 데이터를 수신한 후 동시 프로세스 ID를 기준으로 동시 프로세스를 깨웁니다.

```lua
--발신자
--moon.async 실제로 동시 프로세스 생성
moon.async(function()
    --콜백 함수를 등록할 필요 없이 동시 프로세스를 사용하여 다른 서비스에 요청을 보내고 호출 결과를 기다립니다.
    local result = moon.call('lua', serviceid,"ADD",1,2)
    print(result)
end)
```

```lua
--수신측
local command = {}
--sessionid 호출자의 동시 프로세스 ID를 저장하는 데 사용됩니다.
command.ADD = function(sender,sessionid,a,b)
    --발신자에게 결과 반환
    moon.response('lua',sender,sessionid,a+b)
end
```

# 서비스
moon 단위의 서비스는 스레드 스케줄링의 가장 작은 단위이며, Lua 서비스는 LuaVM으로 표현되며 독점 또는 공유 스레드가 될 수 있습니다. 서로 다른 Lua 서비스는 서로 직접 액세스할 수 없으며 메시지 통신을 통해서만 상호 작용할 수 있습니다. 서비스는 고유 서비스와 일반 서비스로 나뉘며, 서비스를 생성하기 위한 달의 API는 `moon.new_service(sype, config)`입니다.

## 고유 서비스
게임 서버에는 Gate, Center, WorldMap, DB Proxy와 같은 런타임 상주 모듈이 있는 경우가 많습니다. 이러한 모듈에는 공통적인 특징이 있습니다:

* 프로세스가 종료될 때까지 장시간 실행됩니다.
* 다른 서비스에서 자주 액세스합니다.
* 현재 프로세스 노드의 필수 구성 요소이며 이 모듈이 없으면 작동할 수 없습니다.

이러한 모듈은 `고유 서비스 측면`에서 작성할 수 있으며, moon에서는 다음과 같은 특징이 있습니다.

* 고유 서비스는 일반적으로 매우 중요하기 때문에 시작에 실패하면 서버가 계속 실행되지 않아야 합니다.
* 이름은 고유하며, 다른 서비스에서 쉽게 액세스할 수 있도록 서비스 ID는 `moon.queriesservice(name)`를 사용하여 조회할 수 있습니다.
* 프로세스 종료 프로세스를 쉽게 제어하려면 고유 서비스의 종료를 직접 제어해야 합니다. 예를 들어 데이터베이스 연결 서비스는 마지막으로 종료되어야 합니다.
* 처리 및 응답성을 개선하기 위해 독점적으로 스레딩할 수 있습니다.

1. 고유 서비스 만들기

```lua
moon.async(function()
    local id = moon.new_service({
        name = "worldmap",
        file = "worldmap.lua",
        unique = true --고유 서비스 마크
    })
    assert(id>0,"create service failed")
end)
```

```lua
moon.async(function()
    local id = moon.new_service({
        name = "worldmap",
        file = "worldmap.lua",
        unique = true,
        threadid = 1, --id1의 스레드 독점 사용
    })
    assert(id>0,"create service failed")
end)
```

2. 하나의 서비스 output
* 우아한 종료

처리할 메시지를 등록하면 프로세스가 종료되면 bootstrap 서비스가 논리적 순서대로 다른 고유 서비스에 메시지를 보냅니다.

```lua
function CMD.Shutdown()
    moon.quit()
end
```

* 자동종료

```lua
---이 함수는 프로세스가 정상적으로 종료될 때 호출됩니다.
moon.shutdown(function()
    --- do something
    moon.quit()
end)
```

* 강제 탈퇴
```lua
--other service
moon.kill(id)
```

3. 고유 서비스 검색

```lua
local id = moon.queryservice("worldmap")
assert(id>0, "queryservice worldmap failed")
moon.send("lua", id, arg1, arg2, arg3, ...)
```

## 공통 서비스
일부 게임 모듈은 런타임에 동적으로 생성 및 삭제해야 하며 일반적으로 여러 인스턴스 간에 연결이 없습니다. 서버 부하를 증가시키는 멀티코어 기능을 활용하기 위해 이러한 모듈을 공통 서비스로 나타낼 수 있습니다. 예를 들어, 복제 시나리오, MOBA 게임용 방 등이 있습니다. 공통 서비스는 보통 로직으로 만들어지며 사용자가 직접 저장해야 하므로 moon.queryservice를 사용하여 서비스 ID를 쿼리할 수 없습니다.

```lua
local roomid = 0
local rooms = {}

moon.async(function()
    for i=1,100 do
        local addr = moon.new_service({
            name = "room",
            file = "room.lua",
        })

        roomid = roomid + 1
        rooms[roomid] = addr ---나만의 매핑 관계 저장
    end
end)
```

일반 서비스는 프로세스 종료 신호를 받으면 종료되므로 특정 명령줄 스크립트를 작성할 때 일부 코드를 간소화할 수 있는 이점이 있습니다. 일반 서비스의 종료를 제어해야 하는 경우 기본 종료 로직을 재정의하여 수동으로 관리할 수 있습니다.

```lua
moon.shutdown(function ()
    --do nothing
end)

--그런 다음 관리형 서비스에서 메시지를 전송하여 정상적으로 종료합니다.
```

서비스 생성 시 추가 매개변수를 전달할 수 있습니다.

```lua
moon.async(function()
    local id = moon.new_service({
        name = "worldmap",
        file = "worldmap.lua",
        unique = true,
        threadid = 1, --id1 의 스레드 독점 사용
        test_arg1 = 1001,
        test_arg2 = "hello",
        test_arg3 = {a=1,b=2,c=3}
    })
    assert(id>0,"create service failed")
end)
```

worldmap.lua

```lua
local moon = require("moon")
local conf = ...
print_r(conf) --위에서 전달한 서비스 구성을 인쇄합니다.
```