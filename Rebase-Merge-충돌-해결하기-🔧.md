## 🚨 상황

PR 리뷰가 종료되고 `Rebase and Merge`를 진행하려하는 과정에서 `This branch cannot be rebased due to conflicts` 이슈 발생

## 👀 해결방법

https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-Rebase-%ED%95%98%EA%B8%B0

해결하는 방법을 깃허브에서 친절하게 설명해주고 있습니다.

conflict가 났다는 메세지가 뜨면 반드시 `view command line instructions`을 클릭해서 참고해야 쉽게 해결이 가능합니다.

먼저 본인의 원격 브랜치를 로컬(origin) 브랜치와 동기화 시키지 않았다면, 우선 그 과정부터 진행하라는 안내서가 뜨는데요. dev 브랜치를 동기화 시키기 전에 충돌난 PR과 연결된 작업 브랜치먼저 원격 저장소와 동기화를 진행하고 다음 단계로 넘어가야합니다.
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/99dc7551-5d2b-4250-b360-240f1b1adae6)

1. PR과 연결된 원격(origin) 브랜치로 이동(왼쪽 상단 브랜치명 클릭하면 선택 가능함)
2. 메인 브랜치 pull 받기
git pull origin [현재 작업하고있는 메인 브랜치] # 우리팀은 dev 브랜치 사용중
3. 그 다음 안전하게 vscode의 Sync Changes 버튼으로 동기화를 진행
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/94b794fb-a87c-4049-8e59-6681622c5653)
4. OK 선택
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/8a65c53e-d773-4714-bee7-758d78a45389)
- 완료 !
작업했던 브랜치와 원격 저장소가 최신화 됐다면 이제 dev 브랜치에 PR과 연결된 브랜치를 merge 시켜줘야합니다.
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/7b698cf5-b663-4bce-a0ce-2c375e7fec5f)

5. 원격 (origin) dev 브랜치로 이동
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/4b19ae13-981e-4e8f-97e3-ed1f09accafc)

6. 동기화 진행
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/7dd0342c-e393-4e10-a3b4-fd97187ef99d)
메인 브랜치 동기화가 완료됐다면 계속해서 pr 작업한 브랜치 merge 및 동기화 작업 진행
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/76c127e2-f500-4208-bda7-923b02652fe3)
 7. pr 브랜치 merge
`git merge [브랜치명]`
8. 동기화 진행
머지완료 !
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/4553f30e-75a2-4dca-a0a8-50b94795d343)

