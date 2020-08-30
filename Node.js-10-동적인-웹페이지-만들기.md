11.App 제작 -동적인 웹페이지 만들기 

querystring 에따라 완성된앱페이지 만들기 

1.html의 정적인 코드 카피 main.js 

var template = `복사한거 붙여넣기`;

제목부분 바꾸기 qureydata.id 값을 카피 해서 <title>web - ${qureydata.id}</title>

하고 reponse.end(template);로 바꾸면 1.html 의 내용이 나온다. 

클릭했으때 바꾸기 

<a href> 부분 들을  <a href="/?id=HTML">HTML 이렇게 바꿔주면 리로드했을 때 정상적으로 동작됨 그리고 

${querydata.id} 라는 저이름 저것보다는 title 이다 

var title 이란 변수를 만들고 = queryData.id  

querydata.id 부분 지우고 ${title}

그리고 우리가 web가장큰 제목을 클릭하면 홈페이지로 가는데 이거를 <a href = / 로 그래서 들어가면 /로가게 했는데 그러면 이제 

여기에 어디에걸리나면 if만약(_url이 == '/'){ 라면 
우리고 홈으로갔을때 _url = '/index.html'; 로간다고 약손되있는값

그래서 여기는 필요없기때문에 이부분을 지우고 title = 'welcome'하면 제목의 값이 welcome 으로됨 

지금 루트로 들어가면 _url= '/' 가 되고 title = "welcome" 이실행되고 그러면 이제부터 title 변수의 값이 welcome 이 되기떄문이고 

나머지를 클릭하면 그링크에 해당되는 querystring 이되는것 

그러면 하나만 바꿔도 전체가 바뀌는 효과가 된다.

또한 제목은 동적이지만 본문은 정적일때 

본문을 파일에다가 본문만을 저장했다가 요청이들어왔을때 파일의 본문만을 가져올수있다면