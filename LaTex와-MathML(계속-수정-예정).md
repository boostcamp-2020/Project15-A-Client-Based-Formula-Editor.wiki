### 레퍼런스
  - [LaTex 위키백과](https://ko.wikipedia.org/wiki/LaTeX)
  - [LaTex 간단한 실습](https://www.youtube.com/watch?v=HDqO2dz1GFw&t=2167s&ab_channel=%EA%B6%8C%ED%98%84%EC%9A%B0)
### 👎 Tex
 - 누구든지 적당한 노력을 들이면 고품질의 서적을 생산할 수 있게 하기위해서 만든 시스템입니다.
 - **가상의 평면에 어떤 object들(주로 박스로 이루어진 문자, 그림 등)을 배치하는 것을 '조판(typesetting)이라고 합니다.'**
 - 장점
   - 버전에 대해서 똑같은 기능이 유지가 됩니다.(ex. 한글 2002->2017 사용 가능합니다.)
   - 수식조판할 때, 최고의 솔루션
   - 다국어조판
   - 무료 조판프로그램
 - 단점
   - 배우는 그자리에서 한 문장이라도 제대로 만드는데 워드프로세서보다 시간이 많이 걸립니다.
   - 제대로 output을 만들어도 어떻게 만들어낸 건지 이해가 안됩니다. 
   - 워드처럼 직관적이지 않습니다.

### 👍 LaTex
 - 문서 조판에 사용되는 프로그램입니다.
 - 도널드 커누스가 만든 Tex를 쉽게 사용하기 위하여 만든 매크로입니다.
 - 문서구조
     ```
      \documentation{article}
      \usepackage{graphicx}
      \begin{document}
      // \begin{document} 이전까지를 preamble(전언)이라 부릅니다.
      // \begin{document}부터 \end{document}안의 내용은 실제 문서에서 출력될 부분입니다.
     ```
 - 설치 (texworks mac os)
 - [다운로드링크](https://www.tug.org/mactex/)
 - 문법
   - \documentclass{article}
     - 클래스란?
     - 문서의 형식을 결정한다. ex) article.cls은 \chapter 명령어가 없는 일반 글이지만, book.cls은 \chapter 명령어가 있는 '책'을 위한 클래스 파일입니다.
   - \usepackage{graphicx}
     - 스타일이란?
     - 라텍스 커널이 제공하는 기본 기능을 확장하거나 사용자의 명령을 모아놓은 일종의 명령의 집합
     - 그림을 넣는 것은 graphicx 패키지를 불러야 합니다.
### 👎 Tex vs 👍 LaTex
 - Tex를 이용해서 조판을 하려면 Tex 언어의 세부까지 알아야 하고, 객체에 대해서 하나하나 명령을 지시해야합니다.
 - LaTex를 이용해서 미리 정의된 매크로를 이용하여 조판 작업을 손쉽게 할 수 있습니다.
 
### 📁 변환되는 파일 포맷과 프로그램
 - 컴파일 과정 
    - tex 혹은 latex 엔진에 의해서 컴파일 과정에서 파일이 변환되어서 생성이 됩니다.
 <img width="410" alt="스크린샷 2020-11-17 오전 12 15 25" src="https://user-images.githubusercontent.com/22065725/99270790-0d512c00-286a-11eb-8cf0-7cf8904366b8.png">

### LaTex 수식 참고
 - 수식이라고 찾기 누르면 밑에 나옵니다.. 너무 많아서 정리 못했어요.. 만약 수식 관련 문법이 필요하면 참고하면 좋을 것 같습니다.
 - [LaTex의 바이블](http://wiki.ktug.org/wiki/wiki.php/KTUGExtDocArchive?action=download&value=essential-kr.pdf)

### 리액트와 관련 라이브러리
 - https://www.npmjs.com/package/react-latex

