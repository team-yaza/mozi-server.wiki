## REST API란

![image](https://user-images.githubusercontent.com/63354527/184563393-70c1d6b2-a12a-4da3-be95-27ef4ee3ee85.png)


- Representational State Transfer의 약자로 소프트웨어 프로그램 아키텍처의 한 형식
- 자원을 이름(자원의 표현)으로 구분하여 해당 자원의 상태(정보)를 주고 받는 모든 것을 의미
- 월드 와이드 웹과 같은 분산 하이퍼미디어 시스템을 위한 소프트웨어 개발 아키텍처의 한 형식
- REST는 웹의 기존 기술과 HTTP 프로토콜을 그대로 활용하기 때문에 웹의 장점을 최대한 활용할 수 있는 아키텍처
- HTTP URI를 통해 자원을 명시하고 HTTP 메서드를 통해 해당 자원에 대한 CRUD operation을 적용
- REST는 자원 기반의 구조(ROA, Resource Oriented Archtiecture) 설계의 중심에 Resource가 있고 HTTP 메서드를 통해 Resource를 처리하도록 설계된 아키텍처
- 웹의 모든 자원에 고유한 ID인 HTTP URI를 부여

## REST의 구성

- 자원(Resource) URL
- 행위(Verb) HTTP Method
- 표현(Representations)

모든 자원에 고유한 ID가 존재하고, 이 자원은 서버에 존재한다.  
자원을 구별하는 ID는 `/orders/1`와 같은 HTTP URI이다.

Client가 자원의 상태(정보)에 대한 조작을 요청하면 서버는 이에 적절한 응답(Representation)을 보낸다.   
REST에서 하나의 자원은 JSON, XML, TEXT, RSS등 여러 형태의 Representation으로 나타낼 수 있다.  

## REST 특징

1. 클라이언트 / 서버 구조
- 클라이언트는 유저와 관련된 처리를, 서버는 REST API를 제공함으로써 각각의 역할이 확실하게 구분되고 일괄적인 인터페이스로 분리되어 작동할 수 있다.
- REST Server는 API를 제공하고 비즈니스 로직 처리 및 저장을 책임진다.
- 클라이언트는 사용자 인증이나 context(세션, 로그인 정보)등을 직접 관리하고 책임진다.
- 서로간의 의존성이 줄어든다.

2. 무상태성(Stateless)
- REST는 HTTP 특성을 이용하기 때문에 무상태성을 갖는다.
- 즉 서버에서 어떤 작업을 하기 위해 상태정보를 기억할 필요가 없고 들어온 요청에 대해 처리만 해주면 되기 때문에 구현이 쉽고 단순해진다.

3. 캐시 처리 기능(Cacheable)
- HTTP라는 기존 웹 표준을 사용하기 때문에 기본 웹에서 사용하는 인프라를 그대로 사용가능
- 캐시 사용을 통해 응답시간이 빨라지고 REST 서버에서 트랜잭션이 발생하지 않기 때문에 전체 응답시간, 성능, 서버의 자원 이용률을 향상시킬 수 있다.

4. 자체 표현 구조(Self Descriptiveness)
- JSON을 이용한 메시지 format을 이용해 직관적으로 이해할 수 있고 REST API 메시지만으로 그 요청이 어떤 행위를 하는지 알 수 있다.

5. 계층화(Layered System)
- 클라이언트와 서버가 분리되어 있기 때문에 중간에 프록시서버, 암호화 계층등 중간 매체를 사용할 수 있어 자유도가 높다.

6. 유니폼 인터페이스(Uniform)
- Uniform Interface는 HTTP 표준에만 따른다면 모든 플랫폼에서 사용이 가능하며, URI로 지정한 리소스에 대한 조작을 가능하게 하는 아키텍쳐 스타일을 말한다.
- URI로 지정한 Resource에 대한 조작을 통일되고 한정적인 인터페이스로 수행한다.
- 특정언어나 기술에 종속되지 않는다.



