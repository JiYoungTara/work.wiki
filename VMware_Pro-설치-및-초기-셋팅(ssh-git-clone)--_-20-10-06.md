### VMWare 네트워크 문제 때문에 VMWarePro 한달 버전을 설치
- 기존의 워크스테이션 모두 삭제 후
- vmware Pro를 설치

## Pro의 Edit 상단 탭메뉴 -> virtual network editor 로 들어가서 restore default 를 해줬다.

### JY_WORK2 의 워크스테이션의 터미널을 연 후 아래의 명령어 입력
- ssh 설치 명령어  : yum -y install openssh-server openssh-clients openssh-askpass
- ssh 설정파일 수정 : vim /etc/ssh/sshd_config  들어가서 #PORT 22  부분의 주석처리를 삭제 > PORT 22 로 변경
- ssh 서비스 구동 : systemctl start sshd.service
- 방화벽 PORT 열기 : firewall-cmd --zone=public --add-port=22/tcp --permanent  >> firewall-cmd --reload

## Github에 jy_work2 에 있는 ssh.pub 키를 복사해서 추가함
- cat ssh_host_rsa_key.pub >>  내용 복사
- git의 설정으로 가서 SSH and GPG keys 로 가서 new ssh key 버튼을 클릭 후 추가 





