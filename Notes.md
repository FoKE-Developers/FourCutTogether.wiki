### 9/24 회의록
1. 이슈 정리 (페이즈 구분, 솎아내기 등)
   - 완료 ([#25](../issues/25))

2. 페이즈별 피쳐 정리
   - ui의 경우에는 이슈 제목을 페이지 이름으로 (영어) :: 윤수?
   - 이슈에 대해 첫번째 커멘트에다가 최대한 설명을 자세하기 적기 :: 도균, 윤수

3. UI 가이드 및 유즈케이스 도출
   - UI 가이드 :: 준철
   - UI 가이드 완성 후, 도균 윤수가 UseCase 화면별로 뽑아내기
      - https://github.com/FoKE-Developers/FourCutsTogether/wiki/Documentation

### 10/04 회의록
0. 앱 구조 정리
- [도식 참조](https://drive.google.com/file/d/1s_iTNyGV19VpU4Z2dypz93Is6P-MImPG/view?usp=sharing)

1. mjpeg 끊기는 것을 감지하는 조건?
- mjpeg 받는 쪽에서 디데일하게 처리할 수 있는지?
- callback 쪽을 확인해봐야 할지도
- 일단 서버에서 안정도를 높히는 방향으로 개발
- 안드로이드에서는 아래 함수로 감지가 가능한지 확인 필요
   - `stateChangeListener = object : MjpegViewStateChangeListener {}`
   - `onStop()` / `stopStream()` 처리

2. QR코드
- zxing
- https://github.com/g0dkar/qrcode-kotlin

3. 프린트 
- 공유 기능은 윤수가 테스트해봄 ㅇㅇ
- `PrintService` 사용하면 인쇄가 가능할 것으로 보임!

4. 사진 에디팅?
- 앱 고유 영역 -> url -> `ImageView` src
- 뷰를 이미지로 뽑는 예제 올려줄 예정
- media store는 일단 보류
- [도식 참조](https://drive.google.com/file/d/1QdIGbBH4HsKU_EJtkCKfBdcCQBIZOzbo/view?usp=sharing)

5. 프리뷰?
- data 영역을 분리할 수 있으면 좋지만 (분리하는게 더 클린한 코드처럼 보이기는 함)
- 안되면 프리뷰를 포기하는 걸로!

6. 타이머
- CountDownTimer 를 사용하는 방법으로 진행

7. 전시 부스
- [도식 참조](https://drive.google.com/file/d/17mqiUAjpmFR2NzhzpJwOCP8tHT93sw6G/view?usp=sharing)
