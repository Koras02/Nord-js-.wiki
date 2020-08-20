목표는 Node.js 로 만든 웹사이트 그걸위해서 node.js 기능을 실행시켜야되는데 그 기능은 Javascript 언어 필요한 자바스크립트에 문법 

https://opentutorials.org/module/3549/21032 소스코드 다운받고 atom으로 옮기고 main.js 파일 생성 -> 복사한 소스코드 복붙 

localhost:3000 치고 들어간후 사이트가 뜨면 성공 안뜨면 cd로 폴더지정 

컨트롤 + alt + c 누르면 사이트 동작안됨. 

main.js __dirname 카피해서 위에 console.log(__dirname + url); 하고 다시 node main.js 하면 뜸 

그럼 아래에 디렉토리가 뜨는데 이게 화면에 출력된 이유는 console.log(__dirname + url); 가 1.html 이기 때문

그리고 왼쪽에 있는 폴더 부분은 실습할 main.js가 위치한 디렉토리고 오른쪽 1.html 이 나오는 것은 접근할때 사용자가 요청할때 1.html이 전달되었기 때문이다. 

그럼 1.html이뜨고 그후 css페이지를 클릭하면 값이 2.html로 바뀜 즉 사용자가 요청할때마다 자바스크립트를 통해서 (__dirname + url));를 통해서 우리가 읽어들여야 

될 파일을 만들게됨 그리고 그것을 readfisync 명령어로 주면 nord.js 는 그 경로의 있는 파일을 읽어서 가져오고 그것을 Response 괄호 안에다 위치시킴 

예를 들어 response.end('egoing ; '+url); 하고 node main.js를 하고 리로드하면 페이지가 열리고 C:\Users\wjdgh0727\Desktop\nodejs/index.html 주소가 뜬다

그이유는 바로 dir 코드가 index.html 이기 떄문이다. 왼쪽은 위치한 디렉토리고 /2.html이 나오는 것은 사용자가 요청할때 2.html로 전달되었기 떄문이다.

그리고 javascript로 바꿔보면 3.html이 나온다 즉 우리가 javascript 를 통해서 __dirname + url));을 통해서 우리가 읽어들여야될 파일을 만들게 되는것 그리고 그것을

readfilesync 명령어로 주면  node.js는 그경로에 파일을 읽어서 나타내고 그것을 response.end() 괄호에다 위치시킨다. 

예를들어 response.end('egoing : "+url;)하고 다시 ctrl + alt + c 로 종료 후 node main.js 하면 egoing: /3.html이 나온다 그리고 주소를 다시 1로하면 

1.html로 변경 즉 node.js('egoing: '+url;)이부분에다가 앞으로 우리가 여러가지를 배워서 어떤 코드를 넣냐에 따라 사용자에게 전송되는 데이터가 바뀐다.