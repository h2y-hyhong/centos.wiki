### open-jdk 11 설치 
```
# dnf search jdk

# dnf install java-11-openjdk-devel.x86_64
```

### 버전 변경
```
# alternatives --config java
```

### 환경 변수 설정
```
-- 경로 확인
# which javac

# readlink -f /usr/bin/javac

-- 편집
# vi ~/.bash_profile
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-11.0.9.11-0.el8_2.x86_64
export PATH=$PATH:$JAVA_HOME/bin

-- 적용
# source ~/.bash_profile
```
