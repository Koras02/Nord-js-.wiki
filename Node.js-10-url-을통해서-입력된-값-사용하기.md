
main.js를 열고 

var http = require('http');
var fs = require('fs');
var app = http.createServer(function(request,response){
    var url = request.url;
    if(request.url == '/'){
      url = '/index.html';
    }
    if(request.url == '/favicon.ico'){
      return response.writeHead(404);
    }
    response.writeHead(200);
    response.end(fs.readFileSync(__dirname + url));

});
app.listen(3000);

requst.url을 url 로 바꾸고 우리에게 필요한것은 주소의 querysting을 main.js라는 node.js 애플리케이션에서 이값을 알아내는 방법 

이값은 누구에게 반영되냐면 request.url에 들어감 console.log(url); 하고 cmd node main.js 하면 에러가 낮지만 /?id=HTML 이 url 이란 변수의 값이라는것 

그럼 만약 /?id = 가 css라면 html에 css가 나왔을것 즉 우리는 이 url 안에 들어있는 값을 추출 하는것에 통해서 원하는 값을 얻어낼수있음

그전에 우리가 url을 분석해서 데이터를 추출해야됨. 여기서 우리가 query data가 나오는데 query data 에 다시 리로드했을때

{id; HTML}로나옴 저렇게 화면에출력된다는것은 querydata 에담겨진값이 객체라는것인데 대신에 log querydat.id 해주고 재접속하면 

다시 HTML이 나옴 만약에 여기있는 id값이 name 이라면 queryData.id를 queryData.name 으로 바꿔주는것을 통해서 똑같은 결과를 얻을수있음 

그러면 id 값을 얻어냇는데   response.end(fs.readFileSync(__dirname + _url));이부분은 사용자가 접속한 url에따라서 하위폴더 html을 읽어주는 코드가 바로 

지금선택한 부분  그럼 (fs.readFileSync(__dirname + _url)) 이부분을 지워주고  (queryData.id);하고 다시 접속해보면 

undefined 
HTML	이런식으로 나오는것을 볼수있음  그리고 id=CSS 로 바꾸면 

CSS
undefined 로나오늘것을 볼수있음 

Node.js-11 .App 제작-동적인 웹페이지 만들기 부터보면됨...

