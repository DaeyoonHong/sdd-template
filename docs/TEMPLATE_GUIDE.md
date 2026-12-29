# sdd-template 가이드

이 레포지토리는 SDD(Spec-Driven Development, 명세 기반 개발) 프로젝트의 시작점이 되는 템플릿을 브랜치별로 관리합니다.

## 브랜치 구성

| 브랜치 | 내용 |
|---|---|
| `main` | 모든 브랜치가 따르는 공통 양식 |
| 하위 브랜치 | `main` + 언어 또는 용도별 구성 |

하위 브랜치를 추가하면 위 표에도 적습니다. 이 표는 `main`에서 수정합니다.

## 관리 규칙

1. **merge 방향은 항상 `main` → 하위 브랜치입니다.** 하위 브랜치를 `main`에 merge하지 않습니다.
2. **공통 변경은 `main`에서 먼저 합니다.** 하위 브랜치에서 발견한 문제도 공통 사항이면 `main`에서 고칩니다.
3. **공통 변경은 merge로 내려받습니다.** cherry-pick이나 rebase는 사용하지 않습니다.
4. **전용 내용은 가능하면 별도 파일로 둡니다.** `.gitignore`는 맨 아래 "브랜치 전용 규칙" 구역에만 추가합니다.

## 하위 브랜치 추가

```powershell
git switch main
git pull
git switch -c <브랜치>
# 전용 파일을 추가하고 커밋한 뒤
git push -u origin <브랜치>
```

## 공통 변경 적용

`main`에 커밋하고 푸시한 뒤, 하위 브랜치마다 반복합니다.

```powershell
git switch <브랜치>
git pull
git merge main
git push
```

## 새 프로젝트 만들기

GitHub와 Gitea에서 같은 방법을 사용합니다.

1. 서버에 **빈 레포지토리**를 만듭니다. README, `.gitignore`, 라이선스 초기화 옵션은 모두 끕니다.
2. 템플릿 폴더에서 원하는 브랜치를 새 레포지토리의 `main`으로 푸시합니다.

   ```powershell
   git fetch origin
   git push <새 레포 주소> origin/<브랜치>:refs/heads/main
   ```

3. 새 레포지토리를 클론하고 `README.md`를 채웁니다.

   ```powershell
   git clone <새 레포 주소>
   ```

새 레포지토리의 기본 브랜치가 `master`이면 서버 설정에서 `main`으로 바꿉니다.

## 기존 프로젝트에 템플릿 변경 반영

템플릿을 고쳐도 이미 만든 프로젝트에는 자동으로 반영되지 않습니다. 필요할 때 프로젝트 폴더에서 merge합니다.

```powershell
# 처음 한 번만
git remote add template https://github.com/DaeyoonHong/sdd-template.git

git fetch template
git merge template/<브랜치>
```

프로젝트에서 수정한 파일이 템플릿에서도 바뀌었다면 충돌이 날 수 있으므로, 내용을 확인하고 해결합니다.
