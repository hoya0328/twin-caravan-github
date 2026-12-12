<div align="center">

# ✦ 트윈 캐러밴

**취향을 건네는 떠돌이 상인**

<p>
<a href="https://twin-caravan.github.io/.github/"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-video.png" alt="시연영상 보기" width="139"></a> &nbsp; <a href="https://github.com/twin-caravan/backend#새-클론에서-시작하기"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-quickstart.png" alt="로컬에서 실행하기" width="154"></a>
</p>

<a href="https://twin-caravan.github.io/.github/"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/merchant.jpg" width="850" alt="상인 루미와 로아가 있는 모바일 웹앱 시연영상"></a>

</div>


물건을 맡긴 여행자의 코디와 이야기가, 상인의 가방을 거쳐 다음 여행자에게 이어져요. 마음에 드는 물건을 발견하면 교환하거나 데모 재화로 구매할 수 있어요.

## 시연 한눈에 보기

<table>
<tr><th scope="col">상인의 가방</th><th scope="col">이전 주인의 이야기</th><th scope="col">내 코디에 더하기</th></tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/bag.jpg"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/bag.jpg" width="210" alt="5장을 열면 나머지 카드가 잠겨요"></a></td>
<td align="center"><a href="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/story.jpg"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/story.jpg" width="210" alt="공개 코디와 사연을 한 카드에서 읽어요"></a></td>
<td align="center"><a href="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/gemini.jpg"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/gemini.jpg" width="210" alt="두 코디와 Gemini의 맞춤 멘트를 함께 봐요"></a></td>
</tr>
</table>

**발견** — 가방의 카드 10장 중 5장을 열어요. 남은 기회에 따라 루미의 대사가 바뀌어요.

**이야기** — 판매자가 공개한 코디와 사연을 루미와 로아의 소개 옆에서 읽어요.

**연결** — Gemini가 구매자의 코디를 읽고, 고른 물건을 어떻게 활용할지 제안해요. 영상 마지막에는 구매자가 보낸 은빛 별 장식이 판매자 옷장에 도착해요.

## 로컬에서 실행하기

**Python 3.11 이상 · Node.js 22.18 이상**

1. 세 저장소를 나란히 클론하고 Python 의존성을 설치해요. [복사해서 실행할 명령](https://github.com/twin-caravan/backend#새-클론에서-시작하기)
2. `backend`에서 `bash scripts/local.sh demo`를 실행해요. 키 없이 템플릿 모드로 시작해요.
3. `frontend`에서 `npm ci`, `npm run dev -- --strictPort`를 실행하고 [웹앱](http://127.0.0.1:5173)을 열어요.

실제 모델로 시연하려면 본인의 Gemini API 키를 사용해요. [Gemini 실행 가이드](https://github.com/twin-caravan/backend/blob/main/docs/rehearsal.md#gemini-api로-촬영)

## 프로젝트 구성

| 저장소 | 담당 |
| --- | --- |
| <a href="https://github.com/twin-caravan/frontend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-frontend.png" alt="프론트엔드" width="105"></a> | **React · TypeScript** — 모바일 웹앱, 판매자 등록, 카드와 거래 화면 |
| <a href="https://github.com/twin-caravan/backend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-backend.png" alt="백엔드" width="90"></a> | **FastAPI · SQLite** — 재고 예약, 공개 동의, 교환과 구매 |
| <a href="https://github.com/twin-caravan/ai"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-ai.png" alt="AI" width="61"></a> | **Gemini · Ollama** — 코디 분석, 상품 소개, 맞춤 멘트 |
