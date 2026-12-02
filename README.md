# AiAkiv 개발 블로그 글

이 저장소의 글은 https://www.aiakiv.com/blog 에 나옵니다. `main` 에 푸시하면 몇 분 안에 사이트에 반영되고, 홈페이지를 다시 배포하지 않아도 됩니다.

## 블로그

블로그마다 `posts/` 아래에 폴더가 하나씩 있습니다. 지금은 `posts/aiakiv/`(AiAkiv 개발 블로그)가 있고, AIC 개발 블로그는 `posts/aic/` 에 두면 됩니다.

새 블로그를 만들 때는 `posts/<블로그이름>/` 폴더와 그 안의 `blog.toml` 을 만들고 글을 하나 이상 넣어 푸시합니다. 사이트 주소는 `https://www.aiakiv.com/blog/<블로그이름>/ko` 가 됩니다. 블로그 이름은 영어 소문자, 숫자, `-` 만 쓰고 `ko`, `en`, `media` 는 쓸 수 없습니다. 공개된 글이 하나도 없는 블로그는 첫 화면에 나오지 않습니다.

`blog.toml` 에는 블로그 제목과 설명을 언어별로 적습니다. `order` 는 첫 화면에 나오는 순서입니다.

```toml
order = 2

[ko]
title = "AIC 개발 블로그"
description = "목록과 RSS 에 나오는 한 줄 설명"

[en]
title = "AIC dev blog"
description = "One line shown in the list and RSS"
```

## 글 쓰는 법

한국어 글은 `posts/<블로그이름>/ko/<글주소>.md` 에 둡니다. 영어판이 있으면 같은 이름으로 `posts/<블로그이름>/en/` 에 둡니다. 영어판이 없으면 영어 주소에서 한국어 원문이 나옵니다.

파일 맨 위에 머리말을 적습니다.

```markdown
---
title: "글 제목"
description: "목록과 검색 결과에 나오는 한 줄 설명"
date: 2026-11-30
tags: [설계, 기록]
---
```

- 고르는 항목: `updated`(고친 날), `image`(공유할 때 보이는 그림), `author`(적지 않으면 AiAkiv), `draft: true`(사이트에 내지 않음).
- 날짜를 미래로 적으면 그날(한국 시간)이 되면 저절로 열립니다.
- 글 주소는 파일 이름을 따릅니다. 영어 소문자, 숫자, `-` 만 씁니다.
- 글 안의 HTML 은 그대로 글자로 나옵니다.

## 그림

그림은 모든 블로그가 함께 쓰는 `images/` 에 두고 글에서 `![설명](/images/그림.png)` 처럼 겁니다. 사이트에서는 www.aiakiv.com 주소로 바뀌어 나옵니다.

## RSS

블로그마다 언어별 RSS 가 있습니다. 예: `https://www.aiakiv.com/blog/aiakiv/en/rss.xml`
