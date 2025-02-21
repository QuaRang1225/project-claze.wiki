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


### Shared Extension
- 타 앱에서 "공유하기" 버튼을 터치했을 때, 우리의 앱과 쉽게 상호작용할 수 있도록 만드는 기능이 바로 **Share Extension**
- 버튼을 터치했을 떄 밑에서 나오는 bottom sheet modal을 `share sheet`라고 함
- 기본적으로 shared extension을 추가하면 어떤 콘텐츠를 내부 앱으로 전달할지 설정하는 [NSExtensionActivationRule](https://developer.apple.com/documentation/bundleresources/information_property_list/nsextension/nsextensionattributes/nsextensionactivationrule)지정이 필요함(ex:링크, 이미지, 파일 등)
   - [NSExtensionActivationSupportsText](https://developer.apple.com/documentation/bundleresources/information_property_list/nsextension/nsextensionattributes/nsextensionactivationrule/nsextensionactivationsupportstext) : 텍스트에 대한 공유를 지원할지, 말지를 Boolean 값으로 지정한다.
   - [NSExtensionActivationSupportsImageWithMaxCount](https://developer.apple.com/documentation/bundleresources/information_property_list/nsextension/nsextensionattributes/nsextensionactivationrule/nsextensionactivationsupportsimagewithmaxcount) : 이미지 공유를 지원, 최대 이미지를 몇 개 지원할지 Int 값으로 지정한다.
   - [NSExtensionActivationSupportsMovieWithMaxCount](https://developer.apple.com/documentation/bundleresources/information_property_list/nsextension/nsextensionattributes/nsextensionactivationrule/nsextensionactivationsupportsmoviewithmaxcount) : 동영상 공유를 지원, 최대 동영상 개수를 Int 값으로 지정한다.
   - [NSExtensionActivationSupportsFileWithMaxCount](https://developer.apple.com/documentation/bundleresources/information_property_list/nsextension/nsextensionattributes/nsextensionactivationrule/nsextensionactivationsupportsfilewithmaxcount) : 파일 공유를 지원, 최대 파일 지원 개수를 Int 값으로 지정한다.
NSExtensionActivationSupportsFileTypeIdentifiers : 특정 파일 형식을 String 타입으로 지정해, Array 형으로 묶어서 지정한다.
   - [NSExtensionActivationSupportsWebURLWithMaxCount](https://developer.apple.com/documentation/bundleresources/information_property_list/nsextension/nsextensionattributes/nsextensionactivationrule/nsextensionactivationsupportsweburlwithmaxcount) : HTTP URL 주소를 지원, 최대 지원 가능한 URL의 개수를 Int 값으로 지정한다.

> 참고자료

- [[UIActivityViewController] 우리 앱에 "공유하기" 기능 (Share Sheet) 구현하는 방법](https://mini-min-dev.tistory.com/300)
- [[Share Extension] 다른 앱의 "공유하기" 버튼에 우리 앱을 설정하고 싶다면? (feat. NSExtensionActivationRule)](https://mini-min-dev.tistory.com/297)
- [Coordinator Pattern](https://zeddios.medium.com/coordinator-pattern-bf4a1bc46930)
- [Github Action](https://somaz.tistory.com/213)
- [[CI/CD] Github Actions 를 이용한 xcode build & test 자동화](https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65)

