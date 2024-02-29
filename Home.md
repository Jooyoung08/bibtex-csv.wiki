# 엑셀파일에서 CSV 데이터 가져오기

 README.md 에서 .bib 파일을 CSV 포맷으로 추출한 데이터를

 엑셀로 가져오는 방법을 설명함.

## 엑셀 실행

![image](https://github.com/Jooyoung08/bibtex-csv/assets/19874601/81e1b335-ebc4-42e5-8388-fabdbd4339e8)

## CSV 데이터 가져오기

### 데이터 > 데이터 가져오기 > 파일에서 > 텍스트/CSV에서

![image](https://github.com/Jooyoung08/bibtex-csv/assets/19874601/77a8dd21-8595-44ea-8283-0d05aa678fef)

### CSV 가져오기 설정

 샘플 코드에서 "|" 를 구분자로 사용하였으므로 이를 지정한다.

 그리고 **데이터 변환**을 클릭한다.
 
![image](https://github.com/Jooyoung08/bibtex-csv/assets/19874601/7b00821e-4e29-49d8-a3e6-ae56fc846593)

### ISSN 편집

 현재 ISSN을 숫자형식으로 읽으면 00XXXXXX 정보 중 00 이 제거되므로 이를 수정하여야 한다.

 ISSN 열에서 **우클릭** > **형식 변경** > **텍스트**
 
![image](https://github.com/Jooyoung08/bibtex-csv/assets/19874601/0cb5456b-0ebb-4925-b5e8-545fe0b42370)


데이터 로드 후 ISSN은 현재 XXXXXXXX으로 표기된다.

XXXX-XXXX 으로 표기를 바꾸기 위해서 

ISSN 열에서 첫 번째 셀 (제목, ISSN)을 제외하고 전체선택 한다.

**우클릭** > **셀서식** > **표시 형식** > **사용자 지정**

아무 형식이나 선택 후 다음과 같이 편집한다.

**0000-0000**

![image](https://github.com/Jooyoung08/bibtex-csv/assets/19874601/37f5070f-a324-42f6-9b50-8b313ea52c59)

