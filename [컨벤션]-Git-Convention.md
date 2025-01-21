## Git Branch 전략

```
main
   /dev
      /feat
         /이슈번호-서비스이름
```

## Git Issues 작성 가이드라인
**제목**
- [Type] Issue 제목
**작성 내용**
- 이슈 설명
- To-Do List
- 기타 사항
 **라벨**
- Issue 생성 시 좌측의 Labels 선택해주세요
[예시](https://github.com/NBP-Quit/quit/issues/1)
```
##  이슈 설명
[feat] 초기 설정

## To-Do List
- [ ] 빌드 그래들 설정
- [ ] yml 설정
- [ ] 어노테이션 추가

## 기타 사항
```

## Git Pull Request 전략
모든 팀원이 Review를 남기면 좋으나 개발 가능 시간 및 주말 소통 문제 발생을 고려해
최소 1명 이상 Review 및 승인 시 Merge 가능하도록 결정

## Git Pull Request 작성 가이드라인
**제목**
- [Type] PR 제목
**작성 내용**
- 연관된 이슈
    - 이슈 번호 추가
- 설명
- 주요 사항
    - 많은 Git Commit들이 존재하므로 팀원들이 리뷰하기 쉽게 주요 변경 사항을 Git commit 번호와 함께 기재
[**[예시](https://github.com/NBP-Quit/quit/pull/2)**](https://github.com/NBP-Quit/quit/pull/2)
```
## :hash: 연관된 이슈
#1

## :page_facing_up: 설명
### eureka-server 초기 설정

## 주요 사항
### dependency 추가 6eae0fe7e652cb5770e65c9b3a2959b39af72650
### yml 설정 0b7a137ea6951e6c671712a1141bdc1cddf41e5c
### 어노테이션 추가 b2ef688c345e5c2a36f99da1f6397c1d82d3d745
```

## Git Commit 작성 가이드라인
이모지 커밋타입: 커밋 내용
- 추가 기재 사항 있을 시 body에 추가
![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/80ca41f0-b648-4601-8dc4-e783acddf58c/image.png)
**커밋타입 ([[블로그 링크](https://velog.io/@changonna/Git-Commit-Message-%EC%9E%91%EC%84%B1%EB%B2%95)](https://velog.io/@changonna/Git-Commit-Message-%EC%9E%91%EC%84%B1%EB%B2%95) 참조해 정리하였습니다)**
- [[그 외 Git 이모지 설명 링크](https://creative103.tistory.com/263)](https://creative103.tistory.com/263)

태그 | 설명 | 이모지 | 이모지 태그
-- | -- | -- | --
docs | 단순한 문서 추가 및 수정 | ​ | :memo:
comment | 주석 추가 및 수정 | ​ | :bulb:
log | 로그 추가 및 수정 | ​ | :loud_sound:
feat | 새로운 기능 추가 | ​ | :sparkles:
fix | 버그 수정 | ​ | :bug:
refactor | feat, fix, perf를 제외한 코드 수정 | ​ | :recycle:
perf | 성능 개선 | ⚡️ | :zap:
style | 코드 스타일 변경 | ​ | :art:
test | 테스트 코드 | ​ | :white_check_mark:
revert | 이전 커밋으로 회귀 | ​ | :rewind:
chore | dependency, yml, 패키지 매니저 및 그 외 작업 (ex: .gitIgnore) | ​ | :heavy_plus_sign: 의존성 추가 :heavy_minus_sign: 의존성 제거 :wrench: 구성파일 변경
rename | 파일 혹은 폴더명 수정 | ​ | :truck:
remove | 코드 및 파일 삭제 | ​ | :fire:

예시
```
:sparkles: feat: @EnableEurekaServer 어노테이션 추가

* 추가 기재 사항 서술
```

**이모지 IntelliJ에서 편하게 사용하는 방법**
1. MarketPlace에서 아래 사진의 플러그인 설치<br>
![image (2)](https://github.com/user-attachments/assets/d06b257d-605e-4f27-951e-66cb5ff1417d)
2. commit 작성시 Amend 옆 플러그인 아이콘 클릭하면 이모지 쉽게 추가 가능<br>
![image (1)](https://github.com/user-attachments/assets/73870305-2c40-4ecd-9e99-02250556c1d3)<br>
![image](https://github.com/user-attachments/assets/0da9085e-b658-4f92-ae84-0411017b6c62)