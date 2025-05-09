## 자동 생성 키(AUTO_INCREMENT)가 객체에 설정되는 과정

쿼리 실행 전: Spring이나 MyBatis는 다음 증가값을 미리 알지 못합니다. 데이터베이스만 그 값을 관리합니다.
INSERT 쿼리 실행: MyBatis가 데이터베이스에 INSERT 쿼리를 실행합니다.
데이터베이스 처리: 데이터베이스가 새 행을 삽입하고 AUTO_INCREMENT 컬럼에 값을 자동으로 할당합니다.
생성된 키 반환: 이 시점에서 JDBC API를 통해 생성된 키 값을 가져옵니다.

JDBC는 Statement.getGeneratedKeys() 메서드를 사용하여 데이터베이스에서 방금 생성된 키 값을 요청합니다.
이 기능은 useGeneratedKeys=true 설정으로 활성화됩니다.


객체 업데이트: MyBatis는 반환된 키 값을 keyProperty로 지정된 Java 객체의 필드에 설정합니다.

예: keyProperty="id"는 키 값을 User 객체의 id 필드에 설정하라는 의미입니다.



## 실제 흐름 예시
```
1. User 객체 생성: user.id = null
2. userRepository.save(user) 호출
3. MyBatis가 INSERT 쿼리 실행
4. 데이터베이스가 행을 삽입하고 AUTO_INCREMENT 값 할당 (예: 1)
5. MyBatis가 JDBC를 통해 생성된 키 값(1)을 가져옴
6. MyBatis가 user.id = 1로 설정
7. 메서드가 영향받은 행 수(1)를 반환
8. 이 시점에서 user.id는 1
```
중요 포인트
```
데이터베이스 의존성: 이 과정은 데이터베이스의 AUTO_INCREMENT 기능에 의존합니다. 스프링이나 MyBatis가 다음 값을 미리 알거나 할당하지 않습니다.

JDBC 기능 활용: JDBC API의 getGeneratedKeys() 메서드를 사용하여 데이터베이스에서 생성된 키를 가져옵니다.

객체 참조 전달: Java에서 객체는 참조로 전달되므로, MyBatis가 같은 객체 참조에 대해 id 필드를 설정하면 호출자에게도 그 변경이 보입니다.

트랜잭션 내 작업: 이 모든 과정은 트랜잭션 내에서 이루어지므로, 트랜잭션이 롤백되면 데이터베이스에서 할당된 AUTO_INCREMENT 값도 롤백됩니다.
```

auto-increment 시 실패한 쿼리에도 키 값이 소모 됩니다.