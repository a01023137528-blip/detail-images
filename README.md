# detail-images — 상세페이지 이미지 호스팅

상세페이지에 넣을 이미지를 올려 두고, 어디서든 바로 쓸 수 있는 고정 주소를 만드는 무료 이미지 저장소입니다.

## 이미지 주소 쓰는 법

이미지를 `images/` 폴더에 넣으면 아래 주소로 바로 쓸 수 있습니다.

| 용도 | 주소 형식 |
| --- | --- |
| CDN (추천) | `https://cdn.jsdelivr.net/gh/a01023137528-blip/detail-images@main/images/파일명.png` |
| GitHub Pages | `https://a01023137528-blip.github.io/detail-images/images/파일명.png` |
| Raw (백업) | `https://raw.githubusercontent.com/a01023137528-blip/detail-images/main/images/파일명.png` |

예시:

```html
<img src="https://cdn.jsdelivr.net/gh/a01023137528-blip/detail-images@main/images/sample-banner.png" alt="상세 이미지">
```

- 파일명은 영문·숫자·하이픈만 쓰면 어떤 편집기에서도 깨지지 않습니다. 예: `2026-11-26-detail-01.png`
- 확장자까지 정확히 붙여야 합니다.
- 새 이미지는 올린 뒤 1~2분이면 CDN·목록에 반영됩니다. (jsDelivr은 첫 요청 시 캐시를 만듭니다)

## 이미지 올리는 법

1. 이 저장소의 `images` 폴더에서 **Add file → Upload files**를 누르고 파일을 끌어다 놓은 뒤 **Commit changes**.
2. 또는 채팅에 이미지를 보내면 대신 올려 드립니다.

## 링크 복사 페이지

저장소 루트의 `index.html`이 이미지 목록과 **URL 복사 / `<img>` 태그 복사** 버튼을 제공하는 페이지입니다.

- Pages 주소: `https://a01023137528-blip.github.io/detail-images/`

## 참고

- 이 저장소는 공개(public) 저장소입니다. 주소를 아는 사람은 누구나 이미지를 볼 수 있으니, 개인정보가 담긴 이미지는 올리지 마세요.
- 무료 한도: 저장소 1GB 권장, 파일 100MB 이하.
