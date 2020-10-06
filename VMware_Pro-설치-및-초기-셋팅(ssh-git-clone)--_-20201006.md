### VMWare 네트워크 문제 때문에 VMWarePro 한달 버전을 설치
- 기존의 워크스테이션 모두 삭제 후
- vmware Pro를 설치

## Pro의 Edit 상단 탭메뉴 -> virtual network editor 로 들어가서 restore default 를 해줬다.

### JY_WORK2 의 워크스테이션의 터미널을 연 후 아래의 명령어 입력
- ssh 설치 명령어  : yum -y install openssh-server openssh-clients openssh-askpass
- ssh 설정파일 수정 : vim /etc/ssh/sshd_config  들어가서 #PORT 22  부분의 주석처리를 삭제 > PORT 22 로 변경
- ssh 서비스 구동 : systemctl start sshd.service
- 방화벽 PORT 열기 : firewall-cmd --zone=public --add-port=22/tcp --permanent  >> firewall-cmd --reload

## RSA 방식으로 ssh Key 생성 
- ssh-keygen -t rsa   명령어 입력 (묻는부분들 다 그냥 엔터)
- cd .ssh 로 이동한 뒤에 ll 로 id_rsa 가 존재하는지 확인.

## git 설치
- yum install git 명령어를 사용해서 git 설치
- git config --global user.email pjy0427@stclab.com 으로 이메일 이름을 등록해놔도됨

## Github에 jy_work2 에 있는 ssh.pub 키를 복사해서 추가함
- cat id_rsa.pub 를 복사한 뒤에 git hub에 추가
- git의 설정으로 가서 SSH and GPG keys 로 가서 new ssh key 버튼을 클릭 후 추가 

### liba2xx 라이브러리들을 클론 : git clone git@github.com:AimToG/liba2xx.git 

## liba2xx 를 설치함?
- ./autogen.sh  >> 이 명령어를 실행시키면 configure  실행파일이 생성됨
- ./configure >> 이 명령어를 실행시키면 make install 을 할 수가 있게됨?
- make install 

### netfunnel3 클론 : git clone git@github.com:AimToG/netfunnel3.git 

## netfunnel3 (appinsightor) 설치
- ./autogen.sh
- sh lib/mongoc_install.sh 실행
- sh lib/mongoc_local_install.sh 실행
- ./configure
- make



 


