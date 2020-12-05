네트워크 종료 
```
# nmcli networking off
```

네트워크 시작
```
# nmcli networking on
```

네트워크 설정 확인
```
# nmcli con show
```

네트워드 연결 생성
```
# nmcli con add con-name <name> type ethernet ifname <name>
```

네트워크 연결 삭제
```
# nmcli con del <name>
```

네트워크 연결 활성화
```
# nmcli con up <name>
```

네트워크 연결 비활성화
```
# nmcli con down <name>
```

네트워크 인터페이스 비활성화
```
# nmcli device disconnect <device>
```