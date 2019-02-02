# brewserAction.default_popup 에 saka.html을 렌더링

[해결방안 리서치에 언급된 것](https://github.com/steinkim/saka/wiki/%ED%95%B4%EA%B2%B0-%EB%B0%A9%EC%95%88-%EB%A6%AC%EC%84%9C%EC%B9%98#%ED%81%AC%EB%A1%AC-%EC%9D%B5%EC%8A%A4%ED%85%90%EC%85%98%EC%97%90%EC%84%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%EC%82%AC%EC%9A%A9%EB%90%98%EB%8A%94-%ED%8C%9D%EC%97%85%EC%B0%BD-%EC%9C%A0%EB%A0%A5)을 시도해보고 있다.

## 문제점 

### Uncaught (in promise) Error: Attempting to use a disconnected port object

[해결방안 리서치의 관련 항목](https://github.com/steinkim/saka/wiki/%ED%95%B4%EA%B2%B0-%EB%B0%A9%EC%95%88-%EB%A6%AC%EC%84%9C%EC%B9%98#%EA%B2%AA%EA%B3%A0-%EC%9E%88%EB%8A%94-%EB%AC%B8%EC%A0%9C)에 정리해두었다. 

### default_popup의 width, height가 0으로 설정되어 보이지 않음 

[스택오버플로우 답변](https://stackoverflow.com/questions/18817047/popup-in-my-chrome-extension-is-tiny-and-does-not-show-data)을 찾았다. default_popup의 width, height는 렌더링하고자 하는 파일의 html 태그 기준으로 width, height에 따라 결정되는데 saka.html을 열어서 width, height를 체크해봤더니 height가 0이었다. [absolute position](https://developer.mozilla.org/ko/docs/Web/CSS/position#%ED%8F%AC%EC%A7%80%EC%85%94%EB%8B%9D(positioning)%EC%9D%98_%EC%9C%A0%ED%98%95)을 사용해서 그리 된 것으로 보인다. 답변에서도 absolute position을 사용하지 말라고 되어 있다. sass 파일을 좀 뜯어고쳐야 할 거 같다.