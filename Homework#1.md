* 저는 대구광역시 북구에서 교통사고가 자주 발생하는 위치가 궁금해 이번 과제에 그 위치를 지도에 표시해보았습니다.

1. 국가정보공간포털에서 행정구역 시군구 경계 (대구)를 다운받았습니다.
![스크린샷 2023-10-11 221718](https://github.com/Kwakjun0/kwakjun0/assets/144137682/031fd77a-87b2-4770-b655-d57d45cd80f7)

* 좌표계를 현재 내가 있는 지역으로 설정을 한 후 OpenStreet Map을 켰습니다. 그리고 다운 받은 행정구역 시군구 경계 (대구)를 불러왔습니다.
![3](https://github.com/Kwakjun0/kwakjun0/assets/144137682/ef046e96-137b-4087-a86c-0f9bb6983ac3)

* 속성테이블은 다음과 같고 객체의 수는 9개였습니다.
![4](https://github.com/Kwakjun0/kwakjun0/assets/144137682/1ff55e3d-bb98-4b17-8759-0311efacc367)

2. 공공데이터 포털에 들어가서 대구광역시 북구 교통사고 다발지역 현황 데이터를 다운받았습니다. 
![스크린샷 2023-10-11 222556](https://github.com/Kwakjun0/kwakjun0/assets/144137682/c49f0cd1-cc60-470b-ae54-5d33429e8ed5)
   
* 다운 받은 데이터를 QGIS에 불러왔으며 객체의 수는 45개였으며 대상사고, 사고년도, 시군구, 다발지점명 등의 자료가 있었습니다.
 
![스크린샷 2023-10-11 223100](https://github.com/Kwakjun0/kwakjun0/assets/144137682/f94a13ab-00b9-47bc-9f04-d37403c1aff0)
![스크린샷 2023-10-11 223141](https://github.com/Kwakjun0/kwakjun0/assets/144137682/d3739286-7a76-4134-a17c-f5a18314f828)

* 불러온 결과는 이렇습니다.
![스크린샷 2023-10-11 223433](https://github.com/Kwakjun0/kwakjun0/assets/144137682/7250cd48-a619-4de4-8691-03c8e10594bc)

* 교통사고 데이터와 시군구 경계의 데이터를 SGG_NM과 시군구를 기준으로 조인을 하였습니다.
![스크린샷 2023-10-11 223240](https://github.com/Kwakjun0/kwakjun0/assets/144137682/8989a9ef-9798-4820-aa82-3be8fe612613)
![스크린샷 2023-10-11 223341](https://github.com/Kwakjun0/kwakjun0/assets/144137682/60a6f4a6-2d97-4053-ad7e-8f7348b56a38)
![스크린샷 2023-10-11 223408](https://github.com/Kwakjun0/kwakjun0/assets/144137682/4f22121e-f59e-4b6b-9865-debc673b3071)

3. 지오레퍼런스 
* 대구 산업단지 지도를 찾아서 지오레퍼런스로 불러왔습니다.
![스크린샷 2023-10-11 214508](https://github.com/Kwakjun0/kwakjun0/assets/144137682/c430fc6e-26b9-4a4a-b68b-d51769c315b6)

* gcp를 10개를 찍어서 변환을 하였습니다.
![스크린샷 2023-10-11 214732](https://github.com/Kwakjun0/kwakjun0/assets/144137682/924718a7-618c-4ada-8c47-6f688444231f)
![스크린샷 2023-10-11 215251](https://github.com/Kwakjun0/kwakjun0/assets/144137682/f39eff95-9761-473a-a9e9-40cd001c5c1e) 

* 결과는 밑에 사진과 같았으며, 나의 결과물이 시군구 경계 데이터와 비교하였을 때 정교하지 않았음을 확인 할 수 있었습니다.
![스크린샷 2023-10-11 215335](https://github.com/Kwakjun0/kwakjun0/assets/144137682/03b1d956-9a04-4106-b43b-8e10bb78ee33)
![스크린샷 2023-10-12 015108](https://github.com/Kwakjun0/kwakjun0/assets/144137682/f3d806b3-136c-4ca7-8ffb-84fbd638a9d4)

