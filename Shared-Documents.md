# Code Convention
- 문자열을 처리할 때는 쌍따옴표를 사용하도록 합니다. 
- 문장이 종료될 때는 세미콜론을 붙여줍니다. 
- 함수명, 변수명은 카멜케이스로 작성합니다. 
- 가독성을 위해 한 줄에 하나의 문장만 작성합니다. 
- 주석은 설명하려는 구문에 맞춰 들여쓰기 합니다.
```javascript
// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```
- 연산자 사이에는 공백을 추가하여 가독성을 높입니다. 
```
a+b+c+d // bad
a + b + c + d // good
```
- 콤마 다음에 값이 올 경우 공백을 추가하여 가독성을 높입니다.
```
var arr = [1,2,3,4]; //bad
var arr = [1, 2, 3, 4]; //good
```
- 생성자 함수명의 맨 앞글자는 대문자로 합니다. 
```
function Person(){}
```


# Git Commuit Message Convention

🖤 커밋 메시지 컨벤션

1. 커밋 유형 지정
- 커밋 유형은 영어 대문자로 작성하기

커밋 유형 | 의미
-- | --
Feat | 새로운 기능 추가
Fix | 버그 수정
Docs | 문서 수정
Style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
Refactor | 코드 리팩토링
Test | 테스트 코드, 리팩토링 테스트 코드 추가
Chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
Design | CSS 등 사용자 UI 디자인 변경
Comment | 필요한 주석 추가 및 변경
Rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우


2. 제목과 본문을 빈행으로 분리</h3>
- 커밋 유형 이후 제목과 본문은 한글로 작성하여 내용이 잘 전달될 수 있도록 할 것
- 본문에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 &amp; 왜를 설명)

3. 제목 첫 글자는 대문자로, 끝에는 <code>.</code> 금지
4. 제목은 영문 기준 50자 이내로 할 것</h3>
5. 자신의 코드가 직관적으로 바로 파악할 수 있다고 생각하지 말자
6. 여러가지 항목이 있다면 글머리 기호를 통해 가독성 높이기

```
- 변경 내용 1
- 변경 내용 2
- 변경 내용 3
```

🖤 규칙에 맞는 좋은 커밋메시지를 작성해야 하는 이유
- 팀원과의 소통
- 편리하게 과거 추적 가능
- 나중에 실무에서 익숙해지기 위해

🖤 한 커밋에는 한 가지 문제만!  
- 추적 가능하게 유지해주기
- 너무 많은 문제를 한 커밋에 담으면 추적하기 어렵다.

🖤 CLI에서 커밋 메시지 여러 줄로 작성하는 방법
- 쌍따옴표를 닫지 말고 개행하며 작성 → 다 작성한 후에 쌍따옴표를 닫으면 작성 완료
```bash
git commit -m "FEAT: 회원가입 기능 추가

- 회원가입 기능 추가"
```
# Materials
1. [카테고리 DB안쓰고 enum으로 관리하는 이유](https://velog.io/@eatnuh/%EA%B3%84%EC%B8%B5%ED%98%95-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-Enum%EC%9C%BC%EB%A1%9C-%EA%B4%80%EB%A6%AC)
2. [PR review 약어 의미](https://yoon-jj.tistory.com/10)
3. [PR 브랜치 보호](https://usage.tistory.com/165)
4. [FE 성능측정 기준](https://sungrinhan.github.io/posts/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C%EC%84%B1%EB%8A%A5%EC%B8%A1%EC%A0%95/)
5. [ConcurrentHashMap](https://peonyf.tistory.com/entry/JAVA-HashMap%EC%99%80-Enum)
6. [DI 설명](https://velog.io/@think2wice/Spring-%EC%9D%98%EC%A1%B4%EC%84%B1-%EC%A3%BC%EC%9E%85DI%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC)
7. [스프링 프로젝트명 역순인 이유](https://velog.io/@topqr123q/spring-boot-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%8C%A8%EC%BA%90%EC%A7%80%EB%AA%85-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EC%84%B1%ED%95%B4%EC%9A%94)
8. [Git branch 전략](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog)
9. [검색엔진 설명](https://right1203.tistory.com/39)