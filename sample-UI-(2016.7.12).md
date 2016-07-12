#### 이미지들을 담고있는 wrapper Selector를 지정하여 초기화할 경우 이미지별 댓글 기능을 사용할 수 있도록 한다.
```javascript
//(ex)
CommentGallery.init("#post-view220759667410");
```
#### 초기화되면 wrapper 내에 있는 모든 이미지에 다음과 같은 버튼이 우측 하단에 달린다.
![이미지 하단에 버튼 생성](https://cloud.githubusercontent.com/assets/7744615/16762449/826b4a4c-485f-11e6-88dc-37480813af92.png)

#### 버튼을 클릭할 경우 해당 이미지와 그 이미지에 달린 댓글을 볼 수 있는 모달창이 뜬다.
![CommentGallery 모달](https://cloud.githubusercontent.com/assets/7744615/16762450/829048ec-485f-11e6-96b3-22be3c0c911e.png)
- 해당 이미지에 달린 댓글을 확인할 수 있다.
- 해당 이미지에 댓글을 새로 작성/수정/삭제 할 수 있다.

#### 추가적으로 이미지 위에 필기할 수 있는 기능을 제공한다(Canvas)