AWS에서는 관리형 서비스인 RDS(Relational Database Service)를 제공한다.  
RDS는 AWS에서 지원하는 클라우드 기반 관계형 데이터베이스이다.  
하드웨어 프로비저닝, 데이터베이스 설정, 패치 및 백업과 같이 잦은 운영 작업을 자동화하여 개발자가 개발에 집중할 수 있게 지원하는 서비스이다.

# RDS 인스턴스 생성하기
![image](https://user-images.githubusercontent.com/107542350/225807586-5dd10483-f529-48ba-a114-736cfb2efb78.png)

![image](https://user-images.githubusercontent.com/107542350/225807647-1c6da6af-f5dc-462e-aa34-67cf300676df.png)

DB는 MariaDB를 선택한다.  
![image](https://user-images.githubusercontent.com/107542350/225807820-a97f9b81-f1c5-4f39-8a09-e7f60eb5377a.png)

본인이 잘 사용하는 DB를 고르면 되지만, 특별히 다른 DB를 선택할 이유가 있는 것이 아니라면 MySQL, MariaDB, PostgreSQL 중에 고르는 것을 추천한다.  

이유  
* 가격
* Amazon Aurora 교체 용이성

RDS의 가격은 라이센스 비용 영향을 받는다. 상용DB인 Oracle, MSSQL이 오픈소스인 MySQL, MariaDB, PostgreSQL보다는 동일한 사양대비 가격이 더 높다.

Amzon Aurora는 AWS에서 MySQLrhk PostgreSQL을 클라우드 기반에 맞게 재구성한 데이터베이스이다.  
클라우드 서비스에 가장 적합한 DB이기 때문에 호환 대상이 아닌 오라클, MSSQL을 굳이 선택할 이유가 없다.  
하지만 Aurora는 프리티어 대상이 아니며 최저 비용이 월 10만원 이상이기 때문에 MariaDB로 시작한다.

![image](https://user-images.githubusercontent.com/107542350/225808797-22a1718a-823c-4950-ade3-dd1627a0e4ab.png)

![image](https://user-images.githubusercontent.com/107542350/225808932-e9dff5ff-4371-4273-8401-5dd1f3d4b0f8.png)

![image](https://user-images.githubusercontent.com/107542350/225809321-f80c110b-1ef2-442d-9052-e64b2c4fe1df.png)

![image](https://user-images.githubusercontent.com/107542350/225809563-5b4d9e5c-aaff-49f5-86b3-5df037f3f8b2.png)

연결 탭에서는 퍼블랙 액세스를 예로 하고 VPC 보안 그룹을 EC2 인스턴스를 생성하면서 만들었던 항목을 선택하고 나머지는 기본설정으로 한다.

![image](https://user-images.githubusercontent.com/107542350/225810198-90cfe621-4a23-4005-a68e-dfeda8f4a190.png)  
이름만 지정하고 나머지는 그대로 둔다.  

![image](https://user-images.githubusercontent.com/107542350/225809774-0b4e8f01-20a5-40fd-9740-f4e5331f9484.png)

# 파라미터 설정
* 타임존
* Character Set
* Max Connection

## 타임존
![image](https://user-images.githubusercontent.com/107542350/225821712-9127869d-4223-4248-af9e-1f02b4e3c5b0.png)

![image](https://user-images.githubusercontent.com/107542350/225822068-df561247-e598-49c0-8d1c-ed0b978bbf3a.png)


![image](https://user-images.githubusercontent.com/107542350/225822202-f42af3e2-b552-42e7-ba63-51290354fa62.png)

파라미터 그룹 패밀리는 RDS를 생성할 때 선택했던 버전대를 선택하면 된다.


![image](https://user-images.githubusercontent.com/107542350/225822373-1691c864-eb70-4469-a15a-0ce492fd8674.png)

![image](https://user-images.githubusercontent.com/107542350/225822406-540c4d02-1a88-4563-abed-a69338c0a9cc.png)

![image](https://user-images.githubusercontent.com/107542350/225822747-ec5bfc20-1e98-4c32-a9df-ea52f0e88b4d.png)

## Character Set
### utf8mb4
* character_set_client
* character_set_connection
* character_set_database
* character_set_filesystem
* character_set_results

![image](https://user-images.githubusercontent.com/107542350/225823322-2f369b9b-af0a-4da6-b925-feded1c1e7dd.png)


### utf8mb4_general_ci
* collation_connection
* collation_server

![image](https://user-images.githubusercontent.com/107542350/225823501-beb732af-8891-4447-bf8b-7ae9eb55a5a0.png)

utf8과 utf8mb4의 차이는 이모지 저장 가능 여부이다.

## Max Connection
RDS의 Max Connection은 인스턴스 사양에 따라 자동으로 정해진다.  
현재 프리티어 사양으로는 약 60개의 커넥션만 가능해서 좀 더 넉넉한 값으로 지정한다.

![image](https://user-images.githubusercontent.com/107542350/225825001-c3b42f1f-503f-485f-9eb8-1ff9cf7f1f1a.png)  
이후 RDS 사양을 높이게 된다면 기본값으로 다시 돌려놓으면 된다.

# 파라미터 그룹을 데이터베이스에 연결
![image](https://user-images.githubusercontent.com/107542350/225825294-c4dc7633-42d0-4f50-b896-23a8e12e4fcb.png)

![image](https://user-images.githubusercontent.com/107542350/225825388-c525b352-68c6-4662-8a66-d64f830029b5.png)

![image](https://user-images.githubusercontent.com/107542350/225825459-e632f61c-d0eb-408b-995f-baa705bf2184.png)

간혹 파라미터 그룹이 제대로 반영되지 않을 때가 있어서 재부팅을 한 번 진행해준다.

이제 PC에서 RDS에 한 번 접속해보자