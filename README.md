# G_G 홈페이지 사용 설명서

이 폴더를 GitHub에 올리면 `https://아이디.github.io` 주소로 홈페이지가 열려요.
아래 순서대로 한 번만 해 두면, 그다음부터는 캐릭터 등록·주저리·글자 수정을 전부 웹에서 할 수 있어요.

## 폴더 안에 든 것

| 파일 | 하는 일 |
|---|---|
| `index.html` | 홈페이지 화면. 보통은 건드릴 일 없어요. |
| `data.js` | 소개 한 줄, 플랫폼, FAQ 글자. **글자를 고칠 땐 이 파일만** 고쳐요. |
| `images/main.jpg` | 대표 이미지 (가로 1216 × 832). 내 그림으로 바꿔 넣어요. |
| `README.md` | 지금 보는 설명서. |

---

## 1. 저장소 만들기

1. [github.com](https://github.com) 에 로그인해요.
2. 오른쪽 위 **+** 버튼 → **New repository**.
3. **Repository name** 칸에 `아이디.github.io` 라고 써요.
   예) 아이디가 `gg-maker` 라면 `gg-maker.github.io`
4. **Public** 을 골라요. (무료 계정은 Public이어야 홈페이지가 열려요.)
5. 맨 아래 **Create repository** 를 눌러요.

## 2. 파일 올리기

1. 방금 만든 저장소 화면에서 **uploading an existing file** 글자를 눌러요.
   (안 보이면 **Add file → Upload files**)
2. 압축을 푼 폴더를 열고, 그 **안에 있는 것들**(`index.html`, `data.js`, `README.md`, `images` 폴더)을 전부 선택해서 화면에 끌어다 놓아요.
   폴더 자체를 끌어다 놓으면 주소가 꼬이니까, 꼭 안에 있는 것들을 끌어다 놓아요.
3. 아래 **Commit changes** 를 눌러요.

## 3. 입력 양식 2개 만들기 (캐릭터 등록, 주저리 쓰기)

이 두 파일이 있어야 홈페이지의 "새 캐릭터 등록", "새 주저리 쓰기" 버튼이 입력 양식으로 열려요.

### 3-1. 캐릭터 등록 양식

1. 저장소 화면에서 **Add file → Create new file**.
2. 파일 이름 칸에 아래를 그대로 써요. `/` 를 치면 폴더로 바뀌는 게 정상이에요.

   ```
   .github/ISSUE_TEMPLATE/character.yml
   ```

3. 아래 내용을 전부 복사해서 큰 칸에 붙여 넣어요. (오른쪽 위 복사 버튼을 쓰면 편해요)

```yaml
name: 캐릭터 등록
description: 홈페이지 캐릭터 목록에 새 캐릭터를 올려요.
title: "[캐릭터] "
body:
  - type: input
    id: name
    attributes:
      label: 이름
      placeholder: 예) 강윤슬
    validations:
      required: true
  - type: input
    id: line
    attributes:
      label: 한 줄 소개
      placeholder: 예) 486번째 고백 중인 사람
    validations:
      required: true
  - type: input
    id: tags
    attributes:
      label: 태그
      description: 쉼표로 나눠 주세요.
      placeholder: 예) 순애, 고백, 직진
    validations:
      required: true
  - type: dropdown
    id: type
    attributes:
      label: 유형
      options:
        - "1:1"
        - 다인 시뮬
    validations:
      required: true
  - type: checkboxes
    id: where
    attributes:
      label: 플랫폼
      description: 올린 곳을 모두 골라 주세요.
      options:
        - label: 케이브덕
        - label: 플레이툰
        - label: 루모
        - label: 리루
        - label: 우마이
  - type: textarea
    id: links
    attributes:
      label: 캐릭터 주소
      description: (선택) 캐릭터 페이지 주소를 한 줄에 하나씩 붙여 넣으면 그 캐릭터로 바로 연결돼요. 비워 두면 플랫폼 프로필로 연결돼요.
    validations:
      required: false
```

4. **Commit changes** 를 두 번 눌러요.

### 3-2. 주저리 양식

같은 방법으로 하나 더 만들어요.

1. **Add file → Create new file**
2. 파일 이름:

   ```
   .github/ISSUE_TEMPLATE/jujeori.yml
   ```

3. 내용:

```yaml
name: 주저리 쓰기
description: 홈페이지 주저리에 글을 올려요. 사진도 넣을 수 있어요.
body:
  - type: textarea
    id: body
    attributes:
      label: 내용
      description: 사진은 이 칸에 끌어다 놓거나 붙여넣으면 들어가요. 휴대폰에서는 아래 첨부 버튼을 눌러요.
    validations:
      required: true
```

4. **Commit changes**.

## 4. 홈페이지가 켜졌는지 확인

1. 저장소 위쪽 **Settings → Pages** 로 가요.
2. **Build and deployment** 의 Source가 **Deploy from a branch** 이고, Branch가 **main** / **(root)** 인지 봐요.
   아니라면 그렇게 고르고 **Save**.
3. 1~2분 기다린 뒤 `https://아이디.github.io` 를 열어 봐요.

## 5. 대표 이미지 바꾸기

1. 내 그림 파일 이름을 `main.jpg` 로 바꿔요. (jpg 파일이어야 해요. 크기는 가로 1216 × 832가 딱 맞아요)
2. 저장소에서 `images` 폴더를 열고 **Add file → Upload files**.
3. `main.jpg` 를 끌어다 놓고 **Commit changes**. 같은 이름이라 원래 그림을 덮어써요.

## 6. 캐릭터 등록 · 주저리 쓰기 · 지우기

**관리자 주소**를 즐겨찾기 해 두세요: `https://아이디.github.io/?admin`

- 이 주소로 열면 캐릭터 창과 주저리 창에 버튼이 생겨요.
- 버튼을 누르면 GitHub 화면이 열리고, **내 계정으로 로그인돼 있어야** 쓰고 고치고 지울 수 있어요.

| 하고 싶은 것 | 방법 |
|---|---|
| 새 캐릭터 올리기 | 캐릭터 창 → **새 캐릭터 등록** → 양식 채우기 → **Create** |
| 새 주저리 쓰기 | 주저리 창 → **새 주저리 쓰기** → 제목 쓰기, 내용 칸에 글과 사진 → **Create** |
| 고치기 | 글/캐릭터 아래 **수정·삭제** → GitHub 화면에서 **…** 메뉴 → **Edit** |
| 지우기 | **수정·삭제** → 오른쪽(휴대폰은 아래쪽) 메뉴의 **Delete issue** |
| 잠깐 숨기기 | **수정·삭제** → **Close issue** (다시 열면 다시 보여요) |

- 새 태그를 쓰면 캐릭터 창에 태그 버튼이 저절로 생기고, 아무도 안 쓰면 저절로 사라져요.
  글자가 정확히 같아야 같은 태그로 묶여요. ("순애" 와 "순애남" 은 다른 태그)
- 새로 등록한 캐릭터와 주저리가 맨 위에 와요.
- 다른 사람이 GitHub에 글을 써도 홈페이지에는 **내 계정으로 쓴 것만** 떠요.

## 7. 글자 고치기 (소개, 플랫폼, FAQ)

1. 저장소에서 `data.js` 를 열어요.
2. 오른쪽 위 **연필 버튼** 을 눌러 고쳐요.
3. **Commit changes**. 1~2분 뒤에 홈페이지에 반영돼요.

조심할 것: 따옴표(`"`)와 쉼표(`,`)를 지우면 화면이 안 나와요.
그럴 땐 홈페이지 맨 위에 빨간 안내가 떠요. 최근에 고친 줄을 다시 확인해 주세요.

플랫폼 이름을 바꾸거나 새로 추가했다면, `.github/ISSUE_TEMPLATE/character.yml` 의 플랫폼 목록(`- label: …`)도 **똑같은 이름으로** 고쳐 주세요.

## 문제가 생겼을 때

- **고쳤는데 안 바뀌어요** → 1~2분 기다린 뒤 새로고침해요. 휴대폰은 브라우저를 껐다 켜 보세요.
- **캐릭터가 안 떠요** → "새 캐릭터 등록" 양식으로 썼는지, 내 계정으로 썼는지, 글이 닫혀(Close) 있지 않은지 확인해요.
- **버튼을 눌러도 양식이 아니라 빈 글쓰기 화면이 떠요** → 3단계 파일 이름이 정확한지 확인해요. (`.github` 앞의 점, `ISSUE_TEMPLATE` 대문자)

## 알아 두면 좋은 것

- 저장소가 Public이라 올린 파일과 글은 누구나 볼 수 있어요. 공개하면 안 되는 설정이나 원본 파일은 올리지 마세요.
- GitHub 이용 규칙상 성인 이미지는 올리면 안 돼요. 홈페이지에는 전연령 이미지만 쓰세요.
- 다른 사람이 GitHub에 글 남기는 것 자체를 막고 싶다면: 저장소 **Settings → Moderation options → Interaction limits** 에서 **Limit to repository collaborators** 를 켜요. 기간(최대 6개월)이 끝나면 다시 켜 줘야 해요.
