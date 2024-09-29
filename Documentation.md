## Use Cases

### Home
- 이름 / 동작 / output / 구현방향
- ~~SetTakePictureTypeUseCase / 타이머 혹은 동작찍기 상태 저장~~

### Share
- 

### Camera
- GetExternalCameraPreviewStreamUseCase / 외부 카메라 프리뷰 수신 / MjpegView?
- GetExternalCameraPhotoUseCase / 외부 카메라 사진 촬영 / file_url (String)

- GetCameraPreviewStreamUseCase / 안드로이드 기기 카메라 프리뷰 수신 / MjpegView?
- GetCameraPhotoUseCase / 안드로이드 기기 카메라 사진 촬영 / file_url (String)

### ...

___

## Hardware Interface

### 프린터
- 무선 프린팅이 가능한 프린터 사용
   - https://kr.canon/magazine/detail/4166
   - https://m.estore.kr.canon/estore/detailview/23393

### 카메라
- 라즈베리 파이, DSLR 연동
- 혹은 안드로이드 빌트인 사용