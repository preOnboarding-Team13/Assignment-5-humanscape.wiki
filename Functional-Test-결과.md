batch task에서 이용하는 api는 사실, 시간이 지나도 변경되는 값이 생기지 않습니다. 
그래서 저희가 짠 batch task를 검증하기 위해, 테스트를 진행했습니다.

## 시나리오 

### 시간순 
1. 2개 (A, B)
2. 3개 (A, B, C)
3. 4개 (A, B, C, D)
4. 4개 (A, B, C, D') 

## 결과
각 테이블에 대한 설명은 Readme 이전 목차인 `설계 논의사항`에서 확인하실 수 있습니다.

### Trials DB

![image](https://user-images.githubusercontent.com/43634786/142029887-034249fb-1048-474b-af21-311c2db711e4.png)
![image](https://user-images.githubusercontent.com/43634786/142029992-abca5f90-e207-47d5-8c28-c866b4b60fc3.png)
![image](https://user-images.githubusercontent.com/43634786/142030153-b058ea2e-54b9-4046-8439-7fbf47363bc4.png)
![image](https://user-images.githubusercontent.com/43634786/142030192-44807123-8f3a-485b-91b1-988401f91867.png)
KCT0006761 데이터의 phase_kr값이 "해당사항 없음"으로 변경된 것을 확인할 수 있다. 

### UpdatedTrials DB
![image](https://user-images.githubusercontent.com/43634786/142030319-0365f2c2-8d56-4674-bff4-251dafe451cc.png)
최초 데이터이므로 모든 데이터가 저장된 것을 확인할 수 있다.
![image](https://user-images.githubusercontent.com/43634786/142030390-c3c7eb0a-d892-4616-9753-f5c060988112.png)
이전 데이터에서 추가된 KCT0006762 데이터만 저장된 것을 확인할 수 있다.
![image](https://user-images.githubusercontent.com/43634786/142030572-9f7d64d0-7b27-4ac9-aece-06aa60124425.png)
이전 데이터에서 추가된 KCT0006761 데이터만 저장된 것을 확인할 수 있다.
![image](https://user-images.githubusercontent.com/43634786/142030629-d064d4ba-fa18-4e88-8eb2-b13377536474.png)
데이터 내의 필드값이 변경된 KCT0006761 데이터만 저장된 것을 확인할 수 있다.

### UpdatedTrialBundles DB
![image](https://user-images.githubusercontent.com/43634786/142030769-4a270788-27dd-4188-9c57-f661bdebc5f5.png)
![image](https://user-images.githubusercontent.com/43634786/142030824-f86f5ca9-700b-49e8-af63-b956d15d9bb8.png)
![image](https://user-images.githubusercontent.com/43634786/142030917-0f19a20b-e889-44b4-80f8-4ebf520dfe73.png)
![image](https://user-images.githubusercontent.com/43634786/142031010-f1427f34-b220-4f2c-b1ad-2998a7fc2043.png)
KCT0006761 데이터가 두 번 중복되지 않고, 마지막에 갱신된 데이터로 저장된 것을 확인할 수 있다. 

결과로 생성된 db파일은 루트폴더의`sample.db`입니다. 