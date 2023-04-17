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

