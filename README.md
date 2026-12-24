# 사진 프레임

사진의 촬영 정보(카메라, 렌즈, 조리개, 셔터, ISO, 날짜)를 읽어 프레임을 씌우고 WebP, JPG, PNG로 저장하는 웹 도구입니다.

- 프레임 10종, 바탕색, 글꼴 2종, 전체 비율
- 커뮤니티에 맞춘 사진을 원본과 함께 저장
- 얼굴이나 번호판을 가리는 모자이크와 블러
- 여러 장 한꺼번에 저장

## 사진은 밖으로 나가지 않습니다

사진은 브라우저 안에서만 처리합니다. `index.html` 맨 위의 보안 설정(`connect-src 'none'`)이 페이지에서 외부로 자료를 보내는 것을 막습니다. 저장한 파일에는 위치 같은 숨은 정보도 남지 않습니다.

## 쓰는 법

[사진 프레임 바로 열기](https://immarshtit.github.io/photo-frame/)를 누르면 휴대폰과 PC에서 바로 쓸 수 있습니다.

내려받아 쓸 때는 폴더째 받은 뒤 `index.html`을 브라우저로 엽니다. 설치할 것은 없습니다.

## 아이디어를 얻은 곳

[EXIF Frame](https://exif-frame.yuru.cam) ([jeonghyeon-net/exif-frame](https://github.com/jeonghyeon-net/exif-frame), GPL-3.0)을 써 보고 아이디어를 얻었습니다. 좋은 도구를 먼저 만들어 공개해 주신 분들께 감사드립니다.

이 도구의 코드는 Claude(AI)로 새로 작성했습니다. EXIF Frame의 코드와 그림은 가져오지 않았고, 원작자와 관련이 없는 별개의 도구입니다.

## 라이선스

직접 작성한 코드와 샘플 그림은 [MIT 라이선스](LICENSE)입니다. 아래의 글꼴은 여기에 포함되지 않습니다.

## 글꼴

모두 SIL Open Font License 1.1이고, 배포된 파일 그대로입니다. 라이선스 전문은 `font` 폴더에 있습니다.

- [Pretendard](https://github.com/orioncactus/pretendard)
- [Chakra Petch](https://github.com/google/fonts/tree/main/ofl/chakrapetch)
- [Do Hyeon (도현)](https://github.com/google/fonts/tree/main/ofl/dohyeon)

## 상표

사진에 적히는 카메라, 렌즈, 휴대폰의 회사와 제품 이름은 각 회사의 상표입니다. 이 도구는 그 회사들과 관련이 없고, 후원이나 인증을 받지 않았습니다. 회사 로고는 들어 있지 않습니다.
