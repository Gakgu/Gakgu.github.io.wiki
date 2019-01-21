# 개요
윈도우에서 폰트 렌더링 방식을 clear type대신 맥OS와 비슷하게 렌더링하게 바꿔주는 프로그램.

# 적용방법
## 준비물
- Mactype
- Firefox
- Kopub font(otf)
- Literata font(otf)

## 적용 순서
1. 모든 폰트 Kopub 으로 변경
2. about:config 접속 및 수정
    - gfx.direct2d.disabled = true
    - gfx.content.azure.backends = direct2d1.1,cairo
    - gfx.font-rendering.directwrite.enabled = false
    - layout.css.devPixelsPerPx = 1.1
3. about:config에서 font를 검색 후 Kopub로 변경되어있는 곳에 2번째 폰트로 Literata를 쓴다.
   - ex> Literata, KoPubWorld돋움체_Pro
   - ex> Consolas, KoPubWorld돋움체_Pro