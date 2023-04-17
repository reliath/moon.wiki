# C++17 컴파일러 설치

### Windows
VS2022 를 설치한다.

### centos
* `gcc 9.3` 을 설치한다.

```bash
yum install epel-release
yum install centos-release-scl-rh
yum install devtoolset-9-gcc devtoolset-9-gcc-c++
# 시작 시 자동으로 편하게 시작하려면 ~/.bashrc에 배치하면 됩니다.
source /opt/rh/devtoolset-9/enable
```

* `clang` 을 설치한다.

```bash
yum install centos-release-scl-rh
yum install llvm-toolset-7.0-clang-devel llvm-toolset-7.0-clang-libs llvm-toolset-7.0-clang-tools-extra
# 시작 시 자동으로 편하게 시작하려면 ~/.bashrc에 배치하면 됩니다.
source /opt/rh/llvm-toolset-7.0/enable
```
### mac osx

LLVM 버전 9.0 이상 설치하기.

MacOsX에서 Clang과 LLVM 버전 대응 https://en.wikipedia.org/wiki/Xcode#Xcode_7.0_-

# 편집

최신 premake5를 다운로드합니다. 클릭하여 해당 플랫폼용 실행 파일을 다운로드하고 premake5.lua와 동일한 디렉터리에 premake5 실행 파일을 배치합니다.

### windows
```bash
premake5.exe vs2022
# visual studio를 열어서 컴파일
```

### linux
```bash
# 기본적으로 gcc로 컴파일되며, 괄호는 선택 사항임을 나타냅니다: clang
./premake5 gmake [--cc=clang]
# 기본 디버그 버전, 괄호는 선택 사항: 릴리스 버전을 나타냅니다.
make clean [config=release]
make [config=release]
```

### macosx
```bash
# clang을 사용한 권장 컴파일
./premake5 gmake --cc=clang
# 기본 디버그 버전, 괄호는 선택 사항: 릴리스 버전을 나타냅니다.
make clean [config=release]
make [config=release]
```
