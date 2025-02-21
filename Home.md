## 프로젝트 클라제 

```
클라제는 앨범 및 쇼핑몰 앱에서 마음에 드는 의류를 공유하여 나만의 옷장을 만들어주는 앱
```
### 📌 기술 명세
- Shared Extension: 외부 앱에서 클라제로 데이터를 공유
- Core ML: 머신러닝을 활용해 의류 카테고리 및 노트 자동 분류
- Core Data: 사용자 노트 정보를 지속적으로 저장 및 관리

### 🛠 주요 기능
- 외부 앱에서 클라제로 의류 정보를 공유하는 기능
- 공유된 데이터를 AI를 활용해 자동으로 카테고리화하고 노트 정리
- 정리된 노트 정보를 영구적으로 저장 및 관리
- 카메라 혹은 앨범에서 본인의 옷도 함께 노트에 정리할 수 있는 기능


### AI
- CoreML,CreateML을 활용해 의류 데이터셋 학습
- [사용 데이터셋](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=51)

> 참고자료

- [[UIActivityViewController] 우리 앱에 "공유하기" 기능 (Share Sheet) 구현하는 방법](https://mini-min-dev.tistory.com/300)
- [[Share Extension] 다른 앱의 "공유하기" 버튼에 우리 앱을 설정하고 싶다면? (feat. NSExtensionActivationRule)](https://mini-min-dev.tistory.com/297)
- [Coordinator Pattern](https://zeddios.medium.com/coordinator-pattern-bf4a1bc46930)
- [Github Action](https://somaz.tistory.com/213)
- [[CI/CD] Github Actions 를 이용한 xcode build & test 자동화](https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65)

