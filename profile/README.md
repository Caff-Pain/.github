<p align="center">
  <a href="https://caff-pain.vercel.app"><img src="https://raw.githubusercontent.com/Caff-Pain/caff-pain/main/docs/images/banner.png" alt="아까 마신 거까지. 아까 마신 음료까지 세어서 다음 한 잔을 골라 드려요" width="100%" /></a>
</p>

# Caff-Pain

카페 음료를 고를 때의 고민을 줄이는 서비스를 만듭니다.

## 아까 마신 거까지

오늘 이미 마신 음료의 당류와 카페인까지 세어서, AI가 추천한 카페에서 다음 한 잔을 골라 주는 웹 서비스입니다. 로그인하지 않아도 바로 쓸 수 있습니다.

**[서비스 바로 가기](https://caff-pain.vercel.app)** / [코드와 자세한 설명](https://github.com/Caff-Pain/caff-pain) / [한 잔이 지운 메뉴](https://caff-pain.vercel.app/after)

![스타벅스 카페 라떼를 마시면 45개 중 15개, 메가MGC커피 카페라떼를 마시면 4개가 남습니다](https://raw.githubusercontent.com/Caff-Pain/caff-pain/main/docs/images/after-cup.png)

- **한 잔이 지운 메뉴**: 마신 음료를 누르면, 하루 목표를 넘게 되는 음료에 줄을 긋습니다.
- **여섯 조건 추천**: 당류, 카페인, 알레르기, 온도, 크기, AI 추천을 함께 봅니다.
- **주문할 때 보여 주기**: 음료와 피할 성분을 큰 글자로 띄워 매장 직원에게 보여 줍니다.
- **지난 7일 기록**: 마신 양을 하루 목표와 비교합니다. 기록은 쓰는 기기에만 저장합니다.

AI 추천 데이터는 [GenRank.com](https://www.genrank.com/ko-kr) API로 받고, 음료 수치는 각 카페의 공식 메뉴에서 옮깁니다. 음료를 고를 때 참고하는 서비스이며, 진단이나 치료를 대신하지 않습니다.

## 저장소

| 저장소 | 내용 |
| :--- | :--- |
| [caff-pain](https://github.com/Caff-Pain/caff-pain) | 지금 쓰는 저장소. 프론트엔드와 백엔드가 함께 있습니다 |
| [FE-React](https://github.com/Caff-Pain/FE-React) | 합치기 전 프론트엔드의 ISSUE와 PR 기록 |
| [BE-FastAPI](https://github.com/Caff-Pain/BE-FastAPI) | 합치기 전 백엔드의 ISSUE와 PR 기록 |

GenRank.com 개발·영상 공모전 2027 개발 트랙 출품작입니다.

문의: caffpain.team@gmail.com
