## 사용예시, json명세는 POSTMAN에 doc로 저장돼있습니다.
> https://web.postman.co/collections/6436497-8b4989ce-74e6-4471-a649-c26c6f3d9685?version=latest&workspace=15049bbf-7fb2-4065-860b-f52adc49f3f4

## 공통
- 모든 데이터는 json으로 유지하며 송수신 할때만 string으로 바꿈.
- json명세는 도메인(user, loby, location) 별 가장 아래에 있음.
- 서버포트는 8080 으로 개발 -> `localhost:8080`으로 시작하면됨.
- 모든 findAll은 내림차순(나중에 등록된 것 부터 나열됨)으로 조회됨. 커스터마이징 필요하면 얘기해주세요
- 특별한 경우를 제외하고 url패턴은 `/(도메인)/(행위)`이다 

# User(유저)

**1. insert**: [post]  `/user/insert` + request json (아래 참고)

**2. update**: [post]  `/user/update/숫자` + request json

**3. find**: [get] `/user/find/숫자`

**4. findAll**: [get]  `/user/findAll`

**5. delete**: [post]  `/user/delete/숫자`


※ request json 명세( 안드 -> 서버 )
```
{
                                          *는 필수입니다
    *email(사용자 이메일)      String     -> 반드시 문자'@'가 들어가야함
     name(사용자 이름)         String     -> 20자 제한
}
```

# Loby(오픈링크로 들어가기 전 단계)
![image](https://user-images.githubusercontent.com/30483337/77528584-8feb3c80-6ed1-11ea-91de-a3ff6c069099.png)
> 오픈채팅 참여를 누르면 오픈채팅주소를 보여주는 창을 보여줍니다. 이 창을 Loby라 합니다.

**1. insert**: [post] `/loby/insert` + request json

**2. update**: [post] `/loby/update/숫자` + request json

**3. find**: [get] `/loby/find/숫자`  
-> response json 있음

**4. findAll**: [get] `/loby/findAll`  
-> response json 있음

**5. delete**: [post] `/loby/delete/숫자`

※ request json 명세( 안드 -> 서버 )   
```
{
                                               *는 필수입니다
    *title(로비 방 제목)          String     
    *hostName(로비 개설자)        String
     openLink(오픈링크 url)       String
    *meetingDate(만나는 날짜)     String       ->   패턴 : yyyy-MM-dd (ex: "2020-03-05")
     location(음식점 위치)        Location     ->   { latitude  Number(double형), longitude Number(double형)}
}
```
※ response json 명세( 서버 <- 안드 )
```
{
     id           Number(Long형)
     title        String
     hostName     String
     openLink     String
     meetingDate  String       ->  패턴 : yyyy-MM-dd (ex: "2020-03-05")
     location     Location     ->  { id  Number(double형), latitude  Number(double형), longitude Number(double형)}
}
```

# Location
(직접적인 url 없음)
```
{
     latitude     Number(double형)
     longitude    Number(double형)
}     
```