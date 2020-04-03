# 전에 지웠던 파일임에도(tmp경로 포함)  찾을 수 없다며 에러
* **cmd창에서 `git push heroku master`를 쓸 때 발생했는가?**
    1. 아래와 같은 명령어를 시도해볼 수 있다.
![image](https://user-images.githubusercontent.com/30483337/78393374-9a6daa80-7624-11ea-8fef-4d3feb6624e9.png)

    2. 아니면 혹시 `master-> master`이진 않는가?   
    거의 좌절하다가 브랜치 방향 `master-> master` 이 이상해서 찾아보니 (develop에서 push했음) cli에서 push 할 경우 현재 체크아웃돼있는 브랜치와 상관없이 무조건 `local의 master에서 push`되는 것 같다.
    > 에러로그  ![image](https://user-images.githubusercontent.com/30483337/78393532-fd5f4180-7624-11ea-8753-67b9c9dd77ee.png)
    > 찾아본DOC  ![image](https://user-images.githubusercontent.com/30483337/78393775-71014e80-7625-11ea-8a82-f76a190a2540.png)


# Procfile 위치, 네이밍
찾아본 DOC  
![image](https://user-images.githubusercontent.com/30483337/78374468-d42fb880-7606-11ea-810e-06168b6a7bcb.png)


# clearDB 설정 시퀀스
1. cleardb add-on (설명은 스킵. 대시보드 or CLI로 할 수 있음.)
2. db url, username, password 알아내기
3. `application.properties` db정보 수정

### url: CLI로 알아내기 `heroku config -a appname`
![image](https://user-images.githubusercontent.com/30483337/78395035-b0309f00-7627-11ea-942b-49c780b15f04.png)

### url: DashBoard에서 알아내기 `Setting -> Config Vars`  
처음봤을 땐 이렇게 돼있고 Reveal Config Vars 버튼 누르면  
![image](https://user-images.githubusercontent.com/30483337/78395358-45339800-7628-11ea-99fe-21735b40ae8d.png)

### 환경변수 추가: CLI (또는 대시보드. 대시보드는 간단해서 스킵.)
`heroku config:set EXAMPLE=xxx`


현재 앱의 환경변수 key, value가 나온다 _이걸 활용하는건 아래에서_..   
![image](https://user-images.githubusercontent.com/30483337/78395214-09003780-7628-11ea-909a-1671c2b3e296.png)
  
### username, password (url 알아내면 다 안거임.)
db url 의미:  `mysql://사용자 이름 : 암호 @ 호스트 / 데이터베이스?reconnect=true`
에서 찾아써라.


# `application.properties` db정보 수정     
java config를 이용해도 되지만 추가하는 코드가 짧고, 통일성을 위해 properties에 작성했음.
```
spring.datasource.url=jdbc:${CLEARDB_DATABASE_URL}  //위에서 봤지만 환경변수 key값임.(디폴트. 수정가능)
spring.datasource.driverClassName=com.mysql.jdbc.Driver
spring.datasource.username = ${DATABASE_USERNAME}   //직접 써도 되고 여기처럼 환경변수 추가해서 넣어도 됨.
spring.datasource.password = ${DATABASE_PASSWORD}
```


## 참고 블로그, 링크, doc
> https://devcenter.heroku.com/articles/procfile#deploying-to-heroku