# 📚 LibraryApp

도서 정보를 등록하고 검색하는 도서 관리 웹 애플리케이션입니다.
ASP.NET MVC 5와 Entity Framework 6로 CRUD, 검색, 페이징을 구현했습니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2023.12 |
| 형태 | 개인 학습 프로젝트 |
| 기술 | C#, ASP.NET MVC 5, Entity Framework 6 (Code First), SQL Server, Razor, Bootstrap |

## 주요 기능

- **도서 CRUD**: 제목, 저자, 요약, 출판사, 출판연도를 등록·조회·수정·삭제. Visual Studio 스캐폴딩으로 만든 컨트롤러·뷰를 바탕으로, `[ValidateAntiForgeryToken]`(CSRF 방지)과 `[Bind(Include = ...)]`(초과 게시 방지)가 적용되어 있습니다.
- **검색**: 제목 / 저자 / 출판사 중 하나를 골라 키워드로 검색
- **페이징**: 검색 결과를 페이지 단위로 나누어 표시하고, 검색 조건을 유지한 채 페이지 이동

## 프로젝트 구조

```
LibraryApp.sln
├── LibraryApp/                 # ASP.NET MVC 웹 프로젝트
│   ├── Controllers/HomeController.cs   # CRUD, 검색, 페이징 액션
│   ├── Models/Book.cs                  # 도서 엔티티
│   ├── Context/LibraryDb.cs            # EF DbContext
│   └── Views/Home/                     # Index, Details, Create, Edit, Delete
└── LibraryApp.Library/         # 공통 클래스 라이브러리
    ├── CommonLibrary.cs                # 현재 URL의 쿼리 파라미터 파싱·추가
    └── UrlParameter.cs
```

## 구현 포인트

**검색 조건을 유지하는 페이징**

페이지 번호 링크를 만들 때 기존 쿼리스트링(`searchKind`, `keyword` 등)을 잃지 않도록 `CommonLibrary.AddUrlParameter()`를 만들었습니다.
현재 URL의 파라미터를 읽어 같은 키가 있으면 바꾸고 없으면 추가해서 새 쿼리스트링을 돌려줍니다. 여러 화면에서 쓸 수 있도록 별도 클래스 라이브러리 프로젝트로 분리했습니다.

```csharp
// Views/Home/Index.cshtml
<a href="/@commonLib.AddUrlParameter("page", i.ToString())">@i</a>
// ?searchKind=Title&keyword=해리&page=2
```

**커밋 단위로 나눈 개발 과정**

`CRUD Action & View 생성` → `Paging 적용` → `검색 기능 구현` → `코드 리팩토링 & 라이브러리 추가` → `paging 오류 수정` → `검색 및 페이징 기능 보완` 순서로 기능을 하나씩 붙여 나갔습니다.

## 실행 방법

1. Visual Studio에서 `LibraryApp/LibraryApp.sln`을 엽니다.
2. `LibraryApp/Web.config`의 `DBCS` 연결 문자열을 내 SQL Server 주소로 바꿉니다.
3. `F5`로 실행하면 EF Code First가 `Library` 데이터베이스를 만듭니다.

## 개선 방향

- 지금은 `ToList()`로 전체 도서를 가져온 뒤 메모리에서 `Skip/Take` 하고 있습니다. `IQueryable` 상태로 조건과 페이징을 걸어 DB에서 필요한 만큼만 조회하도록 바꾸려고 합니다.
- 출판일(`Published_date`)을 `int`에서 `DateTime`으로 바꾸고, 필수 입력값 검증(`[Required]`)을 추가하려고 합니다.
- 저장소에 올라간 `.vs/`, `packages/` 폴더를 `.gitignore`로 제외해야 합니다.
