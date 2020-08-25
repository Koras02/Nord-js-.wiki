a=1; 
console.log(a);

= 대입연산자 왼쪽에는 변수가옴 오른쪽의 숫자1 은 상수

변수의 변자는 변할수있다 상수의 상자는 언제나1

1 = 2; 하면 에러남 숫자1은 언제나 항상 1이기 때문에 2를 대입하니까 에러가남 

// 두번치면 없는거로 침 이런것을 주석 (comment) 

좋은습관은 앞에 a 앞에 var를 붙여주는 게 좋음 

앞펭 var 붙여주면 그다음에는 var을 안붙여도 됨 

7-2 변수의 활용 

varriable2.js라는파일생성후 Lorem...이런 문자를 생성한후 nod syntax/varriable2.js하면 문자들이 나오는데 만약에 여기있는 
문자들이 1억개다 하면 어떤데이터를 갖고있는지 모르는데 바로 이때 쓰는 도구 변수 변수의 의미는 여러가지있지만 
그중에 하나는 데이터의 이름을 붙임 
console.log 위에 var letter =  밑에 console.log 에 문자를 cut 해서 var letter 에붙여넣고 
console.log(); 괄호안에 letter 라고 해주면 결과는 똑같지만 코드가 훨씬더 가독성이 높아짐 

중복을 제거 하면 자연스럽게 좋은 프로그램이됨 

ver letter = " 여기 에  eging 코드를 여러개 가 중복되어 있다면 문제가 발생함  1.데이터가 엄청많아짐 2.각각의 텍스트들이 서로 같은 내용을 판단할때

1억줄정도면 불가능 3.수정할때 4개의 중복ㅇ 발생할때 한두개를 바꾸면 안된다.

예를들어 
'Dear '+name+' Lorem ipsum dolor sit amet, consectetur adipisicing elit,sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. '+name+' Ut enim ad minim veniam,uis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. '+name;

이런긴문장을 +name+이라는 코드에 넣고싶다하면

var name = "문장"
var letter= 에 중간 중간 마다 'name'하면된다.

실행시켯을때 결과는 완전히 똑같지만 우리의 코드는 훨씬더 좋은 코드가됨 

1.+name이란 부분이 중복되있고 1억개의 코드라면  어마어마하게 많은 코드를 절약할수있음

2.+name 이라는 변수처리된 값들은 반드시 같다라는 것을 확신할수있음 .즉 가독성이 높아짐 
예를 들어 var name = k99 라고 바꾸면 1억개의 name 이 k99로 바뀌는 효과를 낼수있음 
