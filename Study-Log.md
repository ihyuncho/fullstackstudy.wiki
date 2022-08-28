# 2022/08/14

## Build app:  
`#heroku create`  
-> make new URL and git repo  
`#git push heroku main`  
-> push change and build automatically (only main/master branch)  
`#heroku open`  
-> open the browser with the URL we built  

# 2022/08/17
passport: [passportjs.org](https://www.passportjs.org/packages/)    
google dev: [console.cloud.google.com](https://console.cloud.google.com/)

# 2022/08/18
### redirect URI 
security 목적으로 google dev center에 지정되어 있음. 만약 URL의 redirectURI가 지정된 주소와 다르다면 에러 발생 - 후킹 방지   
![image](https://user-images.githubusercontent.com/82439363/185433813-dc4e1589-9a8a-4c4e-aa52-14feeaa38cdd.png)

### auth 후 code와 함께 Redirect 됨  
http://localhost:5000/auth/google/callback?code=4%2F0AdQt8qipL1evk3MQWyiVBDVQeDeD198ByeNxJlVPXYzYdabbf8xuX_0h3Ez7Ayce-_vPRQ&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+openid&authuser=0&prompt=consent

### Nodemon: dev 모드로 index.js를 수정할 때마다 새로 빌드해줌
* package.json의 script의 "dev" 섹션에 추가해줌
* `#npm run dev`

# 2022/08/20  
Cookie based authentication: json 토큰 같은 대체방법도 많음  
google profile: google이 유저에 부여한 불변의 ID가 있음-> 이걸 구별자로 이용하기 위해 저장해야함  

### Mongo DB
* DB instance > collections > records (distinguished)   
* SQL같은 DB와는 다르게 각각 다른 properties/key 를 가질 수 있음   
* With Mongoose: Model Class <-> Collection, Model Instance <-> one individual record  
mongodb+srv://IhyunCho:<password>@cluster0.ihnfnwy.mongodb.net/?retryWrites=true&w=majority   
* mongodb: https://cloud.mongodb.com/v2/63008c4948ff9e2b3a831c78#security/database/users  

### 문법  
const Schema = mongoose.Schema;  
const ( Schema } = mongoose; //exactly same with uppers: take schema object from mongoose  

### add user
![image](https://user-images.githubusercontent.com/82439363/185736016-dfea6cf9-2e6e-47be-9e0c-5ef2dad05561.png)

![image](https://user-images.githubusercontent.com/82439363/185735996-4943b4bc-d080-4878-b1a8-7efcd9504edb.png)  

### cookie session
* skip a lecture for deep dive between cookie and passport..  

### heroku
* env: heroku.com > app > config vars => match with env in prod.js
* proxy problem: "proxy: true" 옵션을 googlestrategy 에 추가함
![image](https://user-images.githubusercontent.com/82439363/185802089-1d097a33-16cd-402f-908f-c71bf9574424.png)


# 2022/08/21  
* create react app: https://github.com/facebook/create-react-app   
* prod때는 create react app을 안쓰고 public assets을 씀.. (configuration에 신경쓰지 않아도 됨)

# 2022/08/24  
fetch request : destination "https://rallycoding.herokuapp.com/api/music_albums" didn't work   

`
function fetchAlbums() {
    fetch('https://rallycoding.herokuapp.com/api/music_albums')
    .then(res => res.json())
    .then(json => console.log(json));
}

fetchAlbums();
`   
Use async & await  
`
async function fetchAlbums() {
    const res = await fetch('https://rallycoding.herokuapp.com/api/music_albums')
    const json = await res.json()

    console.log(json);
}
fetchAlbums();
`  

* 2nd arg of render function : from public/index.html >> id 부분  
`ReactDOM.render(<App />, document.querySelector('#root'));`  
![image](https://user-images.githubusercontent.com/82439363/186362266-cff48d6b-263e-46d8-988e-0f5c4200e724.png)  

* Route search: 기본적으로는 포함되어있는지 여부를 파악함  
`<Route path = "/" component={Landing} />`  
"/surveys" 의 경우, "/"를 포함하고 있기 때문에 Landing component까지 화면에 보여지게 됨.  
-> use "exact" 옵션 `<Route exact={true} path = "/" component={Landing} />` or 그냥 "exact" 사용해도 true로 간주됨  

* materialize:   
https://materializecss.com/  
https://mui.com/  

# 08/26  

payload > data  
![image](https://user-images.githubusercontent.com/82439363/186905448-a33e3a3c-7f3d-48c6-b34d-61cbf5742182.png)

* stripe API  
Dashboard > developer mode > API keys   
* Checkout for react : https://github.com/azmenak/react-stripe-checkout  
* stripe key 관련 문제: frontend에서는 config 폴더를 사용할 수 없음. frontend는 ES2015 이라서(?import 사용) <-> server는 common js module(require 사용)  
https://github.com/facebook/create-react-app/blob/main/docusaurus/docs/adding-custom-environment-variables.md  

* environment variable  
Devtool > sources > bundle.js > stripekey가 실제 값으로 바뀌어있음  
![image](https://user-images.githubusercontent.com/82439363/186945472-97a6af0b-09a7-401d-bf55-044b8362f0e6.png)  

* Network error check  
Devtool > Network > Filter XHR  
![image](https://user-images.githubusercontent.com/82439363/186950074-ec93f953-943e-4be7-b147-18568bd8cd5c.png)  

-> Create Charge: https://stripe.com/docs/api/charges/create?lang=node  
![image](https://user-images.githubusercontent.com/82439363/186952468-071d8a00-e3e0-46a9-b945-dfad4b2414bd.png)  

* body-parser to parse 'req': https://www.npmjs.com/package/body-parser  
* File naming convention: starting with capital -exported as a file(?) / starting with lowercase - exported as a function or class


# 8/27  
* Public assets : used in production mode, instead of create-react-app in dev mode  
`
npm run build // executed in client folder
`  
* Express server & react router: 어디에 router가 정의되어 있는지가 좌우함.. (eg. /api/stripe <-> /surverys)  
* heroku deployment-client build 포함: https://devcenter.heroku.com/articles/nodejs-support#customizing-the-build-process  

# 8/28
### arch of collection  
* collections vs sub docu  
![image](https://user-images.githubusercontent.com/82439363/187065094-52fb182f-25cc-43af-be98-190120af7ce6.png)  
-> size limit of single record! (4MB): 보통 이메일 주소 하나가 20B 정도임 - 200,000 개가 되면 4MB
-> user > survey > recipients 구조인 nested collection이 되면, user 별로 20만개 밖에 못보냄
=> user - survey > recipients로 하나의 survey를 하나의 record로 독립시키는 구조를 사용
