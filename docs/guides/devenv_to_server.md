# 🗄️ [Archived] On-Journey 이전 개발·배포 절차

> **보관된 참고 문서입니다.** 당시 사용하던 `devtest` / `main` 및 Vercel 배포 절차를 기록합니다. 프로젝트는 2026-09-21 개발 종료(Archived) 상태이며, 현재 해당 브랜치·Preview URL·Production 배포가 유지되고 있다고 보장하지 않습니다. 예전 절차의 브랜치 표기도 `dev`와 `devtest`가 혼재하므로, 실제 배포 전에는 저장소와 Vercel 설정을 별도로 확인하세요.

이 문서는 과거 개인 개발 과정에서 사용한 Git 기반 개발 및 배포 흐름을 보존합니다.

---

## 🛠️ 브랜치 구조 및 역할

| 브랜치명 | Vercel 환경 | 역할 및 특징 |
|---|---|---|
| **`main`** | 당시 Production 배포 브랜치 | 당시 사용자용 배포에 연결된 브랜치. 현재 Production 연결 여부는 확인되지 않았습니다. |
| **`dev` / `devtest`** | 당시 Preview 브랜치 | 개발·테스트용 Preview에 사용했던 브랜치 이름. 현재 설정은 확인되지 않았습니다. |

---

## 🔄 작업 및 배포 절차 (4-Step Workflow)

### Step 1. 개발 브랜치에서 작업 시작
작업을 시작하기 전, 현재 위치가 `dev` 브랜치인지 확인하고 이동합니다.

```bash
# dev 브랜치로 이동 (생성되어 있지 않다면 git checkout -b dev)
git checkout dev

# 최신 코드 상태 반영 (선택)
git pull origin dev
```

---

### Step 2. AI/바이브 코딩 진행 및 로컬 확인
자유롭게 코드를 수정하거나 새로운 기능을 개발합니다. 로컬 서버에서 1차 테스트를 거칩니다.

```bash
# 로컬 개발 서버 실행
npm run dev
```

---

### Step 3. 개발 브랜치 푸시 및 Preview URL 테스트 (과거 절차)
당시에는 개발 브랜치에 푸시해 Preview를 확인했습니다. 현재 브랜치 환경 설정과 동일하다고 가정하지 마세요.

```bash
# 변경 사항 저장
git add .
git commit -m "feat: [기능명] 작업 내용 요약"

# devtest 브랜치에 푸시
git push origin devtest
```

> **🔍 Preview 테스트 확인**
> 1. `git push` 완료 후 Vercel Dashboard 접속 ➔ 해당 프로젝트 선택
> 2. **Deployments** 탭에서 생성된 **Preview URL**(`https://on-journey-git-dev-xxxx.vercel.app`) 클릭
> 3. PC/모바일 환경, F12 개발자 도구, Supabase API 연동, 화면 전환 등을 자유롭게 테스트합니다.

---

### Step 4. `main` 병합 및 Production 배포 (과거 절차)
당시에는 Preview 확인 후 `main`에 병합해 배포했습니다. 현재 Production 배포가 활성화되어 있는지 먼저 확인하세요.

```bash
# 1. main 브랜치로 이동
git checkout main

# 2. devtest 브랜치에서 완성한 코드 병합
git merge devtest

# 3. main 푸시 (당시 Vercel 설정에 따라 배포 트리거)
git push origin main

# 4. 다음 작업을 위해 다시 devtest 브랜치로 복귀
git checkout devtest
```

---

## 💡 개발 팁 & 체크리스트

* **Vercel 환경 변수 세팅:** 새로운 API 키나 환경 변수를 추가했다면 Vercel의 **Settings ➔ Environment Variables**에도 꼭 등록했는지 확인합니다.
* **캐시 없는 재배포:** Vercel 환경 변수를 변경한 후에는 대시보드의 **Deployments ➔ Redeploy (Use existing Build Cache 체크 해제)**를 진행해야 확실하게 반영됩니다.
* **항상 `devtest`에서 시작:** 코드 수정을 시작하기 직전 터미널에 `git branch`를 입력하여 현 위치가 `devtest`인지 꼭 체크하세요!