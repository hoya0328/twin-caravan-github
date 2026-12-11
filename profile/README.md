<div align="center">

# ✦ 트윈 캐러밴

**취향을 건네는 떠돌이 상인**

루미와 로아의 가방에서 누군가의 코디와 이야기가 담긴 물건을 만나요.

<p>
<a href="https://twin-caravan.github.io/.github/"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-video.png" alt="시연영상 보기" width="139"></a> &nbsp;
<a href="https://github.com/twin-caravan/backend#새-클론에서-시작하기"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-quickstart.png" alt="로컬에서 실행하기" width="154"></a>
</p>

<a href="https://twin-caravan.github.io/.github/"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/merchant.jpg" alt="상인 방문 화면과 시연 설명 · 클릭하면 영상 재생 페이지 열기" width="780"></a>

</div>

---

## <img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-screens.png" alt="화면 둘러보기" width="137">

<table>
<thead>
<tr><th width="33%">가방에서 물건 발견</th><th width="33%">이전 주인의 이야기</th><th width="33%">내 코디로 이어가기</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/bag.jpg"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/bag.jpg" alt="다섯 장을 열어 나머지 카드가 잠긴 가방" width="248"></a></td>
<td><a href="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/story.jpg"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/story.jpg" alt="이전 주인의 공개 코디와 사연을 함께 보여주는 상품 상세" width="248"></a></td>
<td><a href="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/gemini.jpg"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/gemini.jpg" alt="두 사람의 전신 코디와 Gemini 맞춤 멘트" width="248"></a></td>
</tr>
<tr>
<td>카드 10장 중 5장을 열어요. 남은 기회에 따라 루미의 말풍선도 바뀌어요.</td>
<td>판매자가 공개한 코디와 사연을 루미와 로아의 소개 옆에서 읽어요.</td>
<td>Gemini가 고른 물건을 내 코디에 활용하는 방법을 제안해요.</td>
</tr>
</tbody>
</table>

교환·구매를 마치면 받은 물건이 옷장에 들어와요. 교환 완료 화면에서는 양쪽이 받은 물건을 함께 확인할 수 있어요.

## <img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-play.png" alt="로컬 실행" width="102">

**Python 3.11 이상 · Node.js 22.18 이상**

| 1. 준비 | 2. 백엔드와 AI 실행 | 3. 웹앱 열기 |
| --- | --- | --- |
| 세 저장소를 같은 상위 폴더에 클론하고 Python 의존성을 설치해요. [설치 명령](https://github.com/twin-caravan/backend#새-클론에서-시작하기) | `backend`에서 `bash scripts/local.sh demo`를 실행해요. 기본 데모는 API 키 없이 시작돼요. | `frontend`에서 `npm ci` 후 `npm run dev -- --strictPort`를 실행해요. [로컬 웹앱](http://127.0.0.1:5173/) |

실제 Gemini로 코디 분석과 맞춤 멘트를 확인하려면 본인의 API 키가 필요해요. [Gemini 실행 가이드](https://github.com/twin-caravan/backend/blob/main/docs/rehearsal.md#gemini-api로-촬영)

## <img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-code.png" alt="저장소" width="89">

| 저장소 | 역할 |
| --- | --- |
| <a href="https://github.com/twin-caravan/frontend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-frontend.png" alt="프론트엔드" width="105"></a> | React · TypeScript · Vite. 모바일 UI, 등록과 동의, 교환과 구매 |
| <a href="https://github.com/twin-caravan/backend"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-backend.png" alt="백엔드" width="90"></a> | FastAPI · SQLite. 재고 예약, 공개 동의, 거래 정산과 멱등 처리 |
| <a href="https://github.com/twin-caravan/ai"><img src="https://raw.githubusercontent.com/twin-caravan/.github/main/profile/images/chip-ai.png" alt="AI" width="61"></a> | 코디 분석과 멘트 생성. Gemini·Ollama 어댑터와 템플릿 응답 |
