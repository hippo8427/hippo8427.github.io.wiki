
- pull 받은 후 npm install
- 추후에 .env 에 FIREBASE_CONFIG={""} 추가

#### 파일 업로드와 업로드 이후 흐름 설명
1. 클라이언트가 이미지 파일을 업로드
2. multer가 파일을 메모리에 버퍼 형태로 임시 저장
3. 그 파일을 백엔드가 읽어 외부 저장소(firebase)에 업로드 ( POST '/images/upload' )
4. 프론트쪽에서 외부 저장소에서 반환받은 url 주소를 사용하여 db에 이미지 url 저장 ( POST '/projectImages' )

<br>

[파이어 베이스 설정 참고자료](https://www.youtube.com/watch?v=i9-HhqA_5kM)
-  Authentication 설정이나 storage 설정에 도움이 되어 추가했습니다

<br>

#### ServiceAccountKey 생성 방법

1. 파이어베이스 프로젝트 생성
2. 사진의 톱니바퀴 -> 프로젝트 설정
3. 서비스계정 -> 하단의 새 비공개 키 생성
4. 서비스 계정 키 JSON을 줄바꿈 없이 한 줄로 정리한 다음 FIREBASE_CONFIG="{...}"에 추가
 

***e.g***
<img width="789" height="29" alt="image" src="https://github.com/user-attachments/assets/54667ab3-0f72-41f2-8398-4c9b228e8148" />


<img width="1379" height="730" alt="image" src="https://github.com/user-attachments/assets/8f1d9711-9aa6-4400-b02b-db559ad1f8eb" />
