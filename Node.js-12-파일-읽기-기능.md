Node.js 12 파일 읽기 기능 

CRUD: Create Read Update Delete 

가장중요한것은 Create 

Read 정보시스템에서 알아야되는것은 이바닥에서 생성과 읽기는 어떻게하는가를 알아보는것이 중요 

파일을 어떻게 하면 node.js 로 읽을수있는가 그리고 뒤에서 생성수정삭제를 하는방법 

nodjs라는 폴더생성후 

fileread.js 와 sample.txt 라는 파일 생성 그리고 sample.txt 에 Lorem ipsum. 아무텍스트..쓰고 

cmd에 nodejs/fileread.js 쓰고 엔터 그리고 var fs = require('fs'); 그러면 fs라는 변수를 이용해 node.js 파일을 다룰수있음 

그리고 밑에 fs.readfile('sample.txt', function(err, data) {
  console.log(data);
})); 하고 

node node.js/fileread.js 하면 아무것도안나옴 undifined 가 뜨는데 왜냐 

우리가 node 에게 node.js 밑에있는 fileread.js 실행시켰는데 우리가지금 filerea.js sample.txt에 있는 같은 디렉도리에 있지만 우리에 node는 

현재 nodejs 상위 폴더에서 실행되서 우리가 여기서 실행하면 이디렉토리에 sample.txt 찾게되는데 가없기 때문에 그런거임 

그러면 어떻게하냐 cd nodejs 하면 nodejs 폴더로 이동함 그리고 여기서 다시 node fileread.js 를 실행하면됨 그러면 여러가시 숫자가나오는 

이유는 우리가 처리할수없는 형태를 출력해서 그런데  js파일에다 utf8 코드를 추가한다음 실행을 시키면 원하는 결과 

그리고 이상태에서 이전상태 현재 디렉에 상위 로 갈라면 cd .. 엔터치면 됨 
