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

