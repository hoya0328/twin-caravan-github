<div align="center">

# ✦ 트윈 캐러밴

### 취향을 건네는 떠돌이 상인

루미와 로아의 가방에서 누군가의 코디와 이야기가 담긴 물건을 만나요.

<p>
<a href="https://github.com/twin-caravan/backend#새-클론에서-시작하기"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-quickstart.png" alt="로컬에서 실행하기" width="154" height="38"></a> &nbsp;
<a href="https://github.com/twin-caravan/frontend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-frontend.png" alt="프론트엔드" width="105" height="38"></a> &nbsp;
<a href="https://github.com/twin-caravan/backend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-backend.png" alt="백엔드" width="90" height="38"></a> &nbsp;
<a href="https://github.com/twin-caravan/ai"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-ai.png" alt="AI" width="61" height="38"></a>
</p>

<img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/merchant.jpg" alt="트윈 캐러밴의 상인 방문 화면과 시연 설명" width="840">

</div>

## 한 아이템이 다음 코디로 이어지기까지

1. **발견** — 가방의 카드 10장 중 5장을 열어요. 카드를 뒤집을 때 물건이 드러나고, 남은 횟수에 따라 루미의 대사가 달라져요.
2. **등록** — 판매자는 물건, 코디, 사연, 거래 조건을 골라요. 루미가 만든 소개를 확인한 뒤 코디와 사연의 공개 범위를 각각 선택해요.
3. **연결** — 상품 상세에서 이전 주인의 공개 코디와 사연을 함께 봐요. Gemini가 구매자의 코디에서 특징을 읽고, 고른 물건을 어떻게 활용할지 루미의 말로 제안해요.
4. **거래** — 교환이나 모의 구매를 완료하면 받은 물건이 옷장에 들어와요. 교환 완료 화면에서는 양쪽이 받은 물건을 확인할 수 있어요.

<table>
<tr>
<th>가방 카드</th>
<th>이전 주인의 코디와 사연</th>
<th>Gemini 맞춤 멘트</th>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/bag.jpg" alt="가방 카드 다섯 장을 열고 나머지 카드가 잠긴 모습" width="250"></td>
<td><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/story.jpg" alt="이전 주인의 공개 코디와 사연이 함께 있는 상품 상세" width="250"></td>
<td><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/gemini.jpg" alt="두 사람의 코디와 Gemini가 생성한 맞춤 멘트" width="250"></td>
</tr>
</table>

## 심사용 실행

**Python 3.11 이상 · Node.js 22.18 이상.** 세 저장소를 나란히 클론한 뒤 [백엔드 빠른 시작](https://github.com/twin-caravan/backend#새-클론에서-시작하기) 순서대로 실행하면 로컬 웹앱에서 판매자와 구매자를 전환할 수 있어요.

| 실행 모드 | 확인할 수 있는 흐름 |
| --- | --- |
| 기본 데모 | 키 없이 등록, 카드 열기, 교환·구매, 옷장 확인 |
| Gemini | 위 흐름과 실제 코디 이미지 분석, 소개 생성, 구매자 맞춤 멘트 |

실제 Gemini 데모에는 본인의 Gemini API 키가 필요해요. 키 저장 경로와 실행 명령은 [Gemini 실행 가이드](https://github.com/twin-caravan/backend/blob/main/docs/rehearsal.md#gemini-api로-촬영)에 있어요.

## 저장소 구조

| 저장소 | 역할 |
| --- | --- |
| [Frontend](https://github.com/twin-caravan/frontend) | React · TypeScript · Vite. 모바일 화면, 등록과 동의, 거래 흐름 |
| [Backend](https://github.com/twin-caravan/backend) | FastAPI · SQLite. 재고 예약, 공개 동의, 거래 정산과 멱등 처리 |
| [AI](https://github.com/twin-caravan/ai) | 코디 분석과 상인 멘트 생성. Gemini·Ollama 어댑터 및 템플릿 전환 |
