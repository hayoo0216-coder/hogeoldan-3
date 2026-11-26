호걸단 — 캐릭터 아카이브

[폴더 구성]
- index.html : 첫 화면 (캐릭터 5개 카드)
- character/<폴더이름>/index.html : 캐릭터별 만화 페이지 (NFC 스티커에 쓸 주소)
- character/<폴더이름>/images/ : 만화 이미지 (story-01.webp, story-02.webp ...)
- assets/audio/<폴더이름>.mp3 : 배경음 (넣으면 '배경음 켜기' 버튼이 자동으로 나타남)

[캐릭터 폴더 이름 - NFC에 쓰면 바꾸지 마세요]
- 앙탈 : angtal
- 호탈 : hotal
- 꽹꽹이 : kkwaengkkwaengi
- 숨비 : sumbi
- 무당남매 : mudang-nammae

[만화 추가하기 (호탈, 숨비, 무당남매)]
1. 해당 캐릭터의 images 폴더를 만들고 story-01.webp, story-02.webp 순서로 넣습니다.
2. 캐릭터 index.html에서 <section class="comic-soon">...</section> 줄을
   <section class="comic narrow"><img src="./images/story-01.webp" alt="이름 만화 1"> ...</section> 로 바꿉니다.
3. 메인 index.html의 해당 카드에서 class의 is-soon을 지우고,
   <span class="soon">준비 중</span> 를
   <img class="cover" src="./character/폴더이름/images/story-01.webp" alt="이름 만화"> 로 바꿉니다.

[이미지 권장]
- 가로 800~1200px, 세로 길이 자유, WebP/JPG 권장 (현재 샘플은 가로 165px라 확대되어 흐릿하게 보입니다)
