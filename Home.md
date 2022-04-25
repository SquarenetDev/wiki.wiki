=SmartQ 서비스=

==SmartQ 서비스 설명==

SmartQ 서비스는 대학교 대상으로 운영하는 학생/교수/교직원 서비스 이다.

==SmartQ 서비스 구성==

===SmartQ 서버===

Tomcat 서버 와 전자정부프레임워크(eFrame)서버 로 구성되어 있다.

===SmartQ 클라이언드===

Android 웹뷰클라이언트(Webview) 와 iOS 웹뷰클라이언트(WKWebview) 로 구성되어 있다.

==SmartQ 서비스 유지보수==

===SmartQ 서비스 유지보수 모니터링 ===

====SmartQ 서비스 유지보수 서비스====

전체서비스 모니터링 :

https://smartq.squarenet.co.kr/

서버 응답속도 그래프 :

https://smartq.squarenet.co.kr/chart

===SmartQ 서비스 유지보수 기술===

====SmartQ 서비스 톰캣 실행 계정 확인====

윈도우 :

리눅스 :

    ps -ef | grep tomcat

====SmartQ 서비스 실행 포트확인====

윈도우 :

    netstat -ano | findstr 80

리눅스 :

    lsof -i:80


====SmartQ 서비스 프로세스 죽이기====

윈도우 :

리눅스 :

    kill -9 {PID}

====SmartQ 서비스 프로세스 찾기====

윈도우 :

리눅스 :

     ls -al /proc/{PID}


====SmartQ 서비스 특정문자열 찾기====

윈도우 :

    findstr /N /S "hello" *.txt

https://4lugin.tistory.com/17

리눅스 :

     grep -r --exclude-dir='log' "foobar" ./


====SmartQ 서비스 특정파일 찾기====

윈도우 :

리눅스 :

    find . -name "FILE"

====SmartQ 서비스 리눅스 버전확인====

윈도우 :

리눅스 :

    grep . /etc/*-release

====SmartQ 서비스 리눅스 언어확인====

윈도우 :

리눅스 :

    locale

====SmartQ 서비스 리눅스 언어변경====

윈도우 :

리눅스 :

    localectl set-locale LANG=ko_KR.UTF-8


====SmartQ 서비스 로그설정====

log4j :

    nano 프로젝트/WEB-INF/classes/log4j.xml

log4j2 :

    nano 프로젝트/WEB-INF/classes/log4j2.xml

====SmartQ 서비스 로그보기====

윈도우 :

리눅스 :

    tail -100f catalina.out | grep "특정문자"

====SmartQ 서비스 로그보기(error)====

윈도우 :

리눅스 :

    tail -f catalina.out | grep -i 'exception,error'

====SmartQ 서비스 로그삭제====

윈도우 :

리눅스 :

    find ./ -name "*.log*" -exec rm {} \;

====SmartQ 서비스 메모리 사용률 구하기====

윈도우 :

리눅스 :

 echo "438 3383" | awk '{printf "%.1f\n", $1/($1+$2)*100}'

https://xinet.kr/?p=1528

====SmartQ 서비스 백업하기====

윈도우 :

리눅스 :

    cp -pr {원본디렉토리} {사본디렉토리_YYYYMMDD}

====SmartQ 변경된 Github 푸시하기====

    - 기존 git 계정정보 삭제
    - Authtoken 방식으로 git push
    - 변경된 git 계정정보 저장 

1. 기존 git 계정정보 삭제
    git config  --unset credential.helper

2. AuthToken 방식으로 git push

    git push 

    아이디 : squarenet.dev@gmail.com
    비밀번호 : XXXXXXXXXXXX (AuthToken)

3. 변경된 git 계정정보 저장 

    git config credential.helper store 

====SmartQ 톰캣 실시간 사용자 구하기====

윈도우 :

    netstat -ano | find /c "80"

https://lookingfor.tistory.com/entry/window-netstat


리눅스 :

    netstat -an | grep :8008 | wc -l

https://m.blog.naver.com/writer0713/221980014331


<references />
