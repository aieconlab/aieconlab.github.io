---
title: "비지도학습의 경제학 (하) — 경제지표와 성명 문구로 본 미국 연방공개시장위원회(FOMC)의 정례회의"
date: 2026-11-29T21:17:05+09:00
lastmod: 2026-11-29T21:17:05+09:00
images:
  - "images/post/cluster_text_fomc_cover.png"
author: "송하윤 (Hayun Song)"
description: "경기 여건이 비슷했던 시기에 미국 연방공개시장위원회(FOMC)도 비슷한 위험을 지적하고 같은 정책 방침을 밝혔는지 분석했습니다. 2017~2024년 정례회의 63건을 회의 직전 달을 기준으로 한 경제지표와 회의 당일 발표한 성명 문구로 각각 분류했습니다."
summary: "FOMC가 금리를 내린 2024년 9월의 경기 여건은 2017~2022년 정례회의 47건 가운데 금리를 동결한 2019년 1월과 가장 비슷했습니다. 성명 문구로는 금리를 올린 2022년 7월이 가장 가까웠습니다. 정례회의 63건을 경제지표와 성명으로 각각 분류해 경기 국면이 달라진 뒤에도 어떤 정책 논의가 이어졌는지 분석했습니다."
categories: ["AI_분석"]
tags: ["AI", "ML", "ECONOMICS", "ECONOMETRICS", "MACRO", "FED", "MONETARY POLICY", "FOMC"]
type: "regular"
math: true
draft: false
---

<style>

.article-section .article-header h1,#article-content :is(h2,h3,h4),.article-toc summary{color:#142667}
#article-content a,.article-toc a{color:#243E83;text-underline-offset:.17em}
#article-content a:hover,.article-toc a:hover{color:#B01630}
.article-section .article-toc{background:#F4F6FA;border-color:#D4DBE6;border-left:3px solid #B01630}
#article-content .katex-display{max-width:100%;overflow-x:auto;overflow-y:hidden}

.ctf-table{position:relative;margin:1.7em 0 .55em;overflow-x:auto;max-width:100%;overscroll-behavior-inline:contain}
.ctf-table:focus-visible,.ctf-figure > a:focus-visible{outline:2px solid #B01630;outline-offset:2px}
.ctf-table table{width:100%;min-width:555px;border-collapse:collapse;border-spacing:0;font-size:.92em;line-height:1.55;font-variant-numeric:tabular-nums;color:#242F42}
.ctf-table caption.display-title{display:table-caption;caption-side:top;text-align:left;color:#142667;font-weight:700;padding:.35em 0 .6em;line-height:1.5}
.ctf-table th,.ctf-table td{border:1px solid #CBD5E3;padding:.48em .57em;text-align:left;vertical-align:middle;white-space:normal;word-break:normal;overflow-wrap:break-word}
.ctf-table thead th{background:#E8EDF6;color:#142667}.ctf-table thead small{color:#46556B;font-weight:normal;white-space:nowrap}.ctf-table tbody th{background:#F4F6FA;color:#273955}
.ctf-table td.ctf-number{white-space:nowrap;text-align:right}.ctf-table td a,.ctf-table th a{color:#243E83;white-space:nowrap}.ctf-date{white-space:nowrap}
.ctf-note,.ctf-figure figcaption{color:#46556B;font-size:.90em;line-height:1.65;margin:.4em 0 1.5em}
.ctf-figure figcaption > span{display:block}.ctf-figure .display-title{color:#142667;font-weight:700;margin-bottom:.25em}
.ctf-table + .display-note,.ctf-figure .display-note{margin:.36em 0 .15em}
.ctf-table + .display-note + .display-source,.ctf-figure .display-source{margin:.15em 0 1.4em}
#article-content :is(p,li,.display-source) a,main :is(p,li,.display-source) a{text-decoration:none}
#article-content :is(p,li,.display-source) a:is(:hover,:focus-visible),main :is(p,li,.display-source) a:is(:hover,:focus-visible){text-decoration:underline}
.ctf-figure{margin:2em 0}.ctf-figure img{box-sizing:border-box;display:block;width:100%;height:auto;border:1px solid #D4DBE6;border-radius:3px}.ctf-figure > a{display:block;cursor:zoom-in}
.ctf-dialog{width:min(1120px,96vw);max-width:96vw;max-height:95vh;margin:auto;border:0;border-radius:6px;padding:2.6em .5em .55em;box-shadow:0 10px 50px #14266744}.ctf-dialog::backdrop{background:#131F38BD}.ctf-dialog img{display:block;max-width:100%;max-height:82vh;margin:auto;object-fit:contain}.ctf-viewer{overflow:auto;max-height:82vh;overscroll-behavior:contain}.ctf-dialog button{position:absolute;top:.4rem;right:.6rem;border:0;border-radius:4px;padding:.35em .9em;background:#E8EDF6;color:#142667;cursor:pointer}
.katex-display,.ctf-math{max-width:100%;overflow-x:auto;overflow-y:hidden;padding:.25em 0}
/* Keep equation labels visible while long formulas scroll within their own column. */
.numbered-equation{display:grid;grid-template-columns:minmax(0,1fr) auto;align-items:center;column-gap:.6em;margin:1.25em 0;scroll-margin-top:7rem}
.numbered-equation .equation-body{position:relative;min-width:0;overflow-x:auto;padding:.2em 0}
.numbered-equation .equation-body p{margin:0}
.numbered-equation .equation-body>p>math[display=block],
.numbered-equation .equation-body .katex-display,
#article-content .numbered-equation .katex-display{width:max-content;min-width:100%;max-width:none;overflow:visible;margin:0}
.numbered-equation .equation-number{white-space:nowrap;font-variant-numeric:tabular-nums;color:#142667}
.display-ref{white-space:nowrap}
figure[id],table[id],.display-title[id]{scroll-margin-top:7rem}
.ctf-appendix{border:1px solid #D4DBE6;border-radius:4px;padding:.7rem .9rem;margin:.8rem 0}
.ctf-appendix > summary{display:list-item;list-style-position:inside;cursor:pointer;color:#243E83}
.ctf-appendix > summary h2{display:inline;font:inherit;font-weight:700;line-height:inherit;margin:0;color:#142667}
.ctf-appendix[open] > summary{margin-bottom:.8rem}
.ctf-appendix summary:focus-visible{outline:2px solid #B01630;outline-offset:2px}
.ctf-appendix :is(h2,h3){scroll-margin-top:7rem}
/* Each continuation line starts at the first word following the note label. */
figure.ctf-figure figcaption{font-size:1em}
p.display-note,figure.ctf-figure figcaption > .display-note{
    display:grid;grid-template-columns:max-content minmax(0,1fr);
    column-gap:.42em;align-items:baseline
}
.display-note > .note-label{white-space:nowrap}
.display-note > .note-text{min-width:0}
@media(max-width:660px){.ctf-table table{font-size:14px;min-width:520px}.ctf-table th,.ctf-table td{padding:.42em .5em}.ctf-figure figcaption{font-size:14px}.ctf-table::before{content:'표를 좌우로 밀어 전체 열을 볼 수 있습니다.';position:sticky;left:0;display:block;color:#485970;font-size:12px;margin-bottom:.15rem}.ctf-dialog .ctf-viewer img{width:820px;max-width:none;max-height:none}.ctf-dialog{overflow:hidden}.ctf-viewer{max-height:73vh}}


/* Keep the text column independent of the table of contents. */
.article-section > .container {
  max-width: none;
  padding-inline: clamp(15px, 2vw, 2rem);
}
.article-section > .container > article.row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) min(100%, calc(30rem + 25vw), calc(54rem + 5vw)) minmax(0, 2fr);
  margin-inline: 0;
}
.article-section article.row > .col-lg-8 {
  grid-area: 1 / 2;
  min-width: 0;
  max-width: none;
  padding-inline: 0;
}
.article-section article.row > aside {
  display: none !important;
  grid-area: 1 / 3;
  min-width: 0;
  max-width: none;
  padding-inline: clamp(1.25rem, 2vw, 2rem) 0;
}
.article-section .article-toc--desktop { max-width: 20rem; }
.article-section .article-toc--mobile { display: block !important; }

@media (min-width: 80rem) {
  .article-section article.row > aside { display: block !important; }
  .article-section .article-toc--mobile { display: none !important; }
}
</style>

미국 연방준비제도(연준)의 연방공개시장위원회(Federal Open Market Committee, FOMC)는 정례회의 직후 금리 결정과 그 배경을 성명으로 발표합니다. 상편에서는 미국의 월별 거시경제 자료 FRED-MD에서 여러 지표의 공통 변동을 소수의 주성분(principal component)으로 요약했습니다 ([송하윤, 「비지도학습의 경제학」 상편](/post/analysis_pca_fredmd/)). 이번에는 회의 전 경기지표와 회의 당일 성명을 짝지었습니다. 경기 여건이 비슷했던 회의에서 위원회가 같은 위험을 지적했는지, 여건이 달라진 뒤에도 어떤 정책 방침을 계속 언급했는지 분석합니다.

분석 대상은 2017–2024년 정례회의 63건입니다. 이 기간에는 팬데믹으로 경기가 위축됐고 뒤이어 물가가 급등했습니다. 두 회의의 경기 여건이 어느 지표에서 달랐는지 비교하기 위해 회의 직전 달까지의 산업생산 변화율, 실업률 변화, 물가 상승률을 각각 사용했습니다. 세 지표는 이후의 통계 개정이 반영된 FRED-MD 2026년 10월판에서 구했습니다. 금리 결정 방향에 따라 회의를 미리 나누지 않고 경제지표가 비슷한 회의끼리, 성명 문구가 비슷한 회의끼리 각각 묶었습니다. 어떤 표현이 같은 경기 판단이나 정책 방침을 가리켰는지는 세 사례의 성명 원문을 대조해 확인했습니다.

## 1. 경기 여건과 FOMC의 정책 언어 {#fomc-question}

2024년 9월 18일 FOMC는 연방기금금리의 목표 범위를 0.5%포인트 내렸습니다. 연방기금금리는 은행 등이 서로 하루짜리 자금을 빌릴 때 적용되는 금리입니다. 당시 위원회는 물가 상승률이 목표에 가까워졌고 고용과 물가 목표를 둘러싼 위험이 대체로 균형을 이뤘다고 판단했습니다. 금리를 내리면서도 연준이 보유한 국채 등 증권의 규모는 계속 줄이겠다고 밝혔습니다 ([FOMC, 2024년 9월 18일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20240918a.htm)).

이 회의와 2017–2022년 정례회의 47건을 비교하면 두 기준의 차이가 드러납니다. 세 경제지표가 가장 비슷했던 회의는 금리를 동결한 2019년 1월이었습니다 ([FOMC, 2019년 1월 30일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20190130a.htm)). 같은 47건 가운데 성명 문구가 가장 비슷했던 회의는 금리를 올린 2022년 7월이었습니다. 2022년 7월과 2024년 9월 성명에는 보유 증권을 계속 줄이겠다는 방침이 공통으로 담겨 있었습니다 ([FOMC, 2022년 7월 27일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220727a.htm)).

2024년 9월처럼 두 기준에서 비교 상대가 달라지는 일이 얼마나 잦은지 정례회의 63건 전체에서 확인했습니다. 각 회의에서 경제지표가 가장 비슷한 회의와 성명 문구가 가장 비슷한 회의를 한 건씩 골랐습니다. 이처럼 주어진 기준에서 가장 가까운 관측 대상을 최근접 이웃(nearest neighbor)이라고 합니다. 비교 후보는 2017–2022년의 47건으로 고정했고 이 기간에 열린 회의를 비교할 때에는 자기 자신을 뺐습니다.

최근접 이웃으로 서로 다른 회의가 뽑혀도 그 회의들이 같은 경기 국면에 속하거나 비슷한 정책 사안을 다뤘을 수 있습니다. 여러 회의에 걸친 공통점을 찾기 위해 경제지표와 성명 문구에 각각 군집화(clustering)를 적용했습니다. 군집화는 어느 회의가 어느 집단에 속하는지 미리 정하지 않고 관측값이 비슷한 회의끼리 묶는 방법입니다. 두 분류에서 어떤 회의가 함께 묶였는지 비교하면 경기지표가 달라진 뒤에도 위원회가 계속 언급한 정책 사안을 찾을 수 있습니다.

## 2. 정례회의 표본과 경기 여건의 측정 시점 {#fomc-data}

### 2.1 같은 회의에 대응하는 지표와 성명 {#fomc-sample}

회의마다 당일 발표한 성명 한 편에 회의 직전 달을 기준으로 계산한 경제지표를 짝지었습니다. 성명을 낸 2017–2024년 정례회의는 연준의 공식 일정에서 확인했습니다 ([연준, FOMC 회의 달력](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)). 보통 한 해 여덟 건인 정례회의가 2020년에만 일곱 건이었습니다. 그해 3월 17–18일에 열기로 한 정례회의가 취소됐기 때문입니다. 3월 2일의 긴급회의(성명 발표일은 3일), 15일의 긴급회의와 23일의 서면표결도 제외했습니다. 그래서 팬데믹 초기의 첫 표본 회의는 4월 29일입니다 ([연준, 2020년 회의 기록](https://www.federalreserve.gov/monetarypolicy/fomchistorical2020.htm), [FOMC, 2020년 3월 15일 회의록](https://www.federalreserve.gov/monetarypolicy/fomcminutes20200315.htm)). 문구를 비교할 때에는 성명에서 회의별 표결자 명단을 덜어내고 경기 판단과 정책 결정을 담은 본문 3–5문단을 사용했습니다.

2017–2022년 47건을 훈련 표본(training sample)으로 삼았습니다. 지표의 차이를 잴 척도와 성명 비교에 쓸 어휘를 이 기간에 정했습니다. 어느 표현이 훈련 성명에 얼마나 흔한지에 따라 가중치를 매기고 지표와 문구에서 각각 군집 수를 골랐습니다. 지표 집단에서는 각 지표의 값을, 문구 집단에서는 각 표현의 가중치를 같은 집단에 속한 회의끼리 평균합니다. 이 평균값들을 모은 것이 군집 중심(centroid)입니다.

2023–2024년 16건은 분류 기준을 정할 때 따로 남겨 둔 후속 표본(holdout sample)입니다. 후속 회의에도 훈련기에 정한 척도와 어휘, 군집 중심을 그대로 썼습니다. 후속 성명에서 처음 등장한 표현에는 가중치를 매기지 않았습니다. 각 회의의 지표는 세 지표 군집의 중심과 비교해 가장 가까운 집단에 배정했습니다. 성명도 세 문구 군집의 중심과 비교해 소속을 따로 정했습니다. 이 배정은 뒤 시기의 지표와 문구가 앞서 형성된 어느 집단에 가까운지를 나타냅니다. 훈련기에 속한 2019년 회의를 분류할 때에는 그 뒤 2022년까지 열린 회의도 기준을 정하는 데 쓰였습니다.

### 2.2 정례회의 직전 달의 경기 여건 {#fomc-reference-month}

경제지표의 기준월은 회의가 열린 달의 바로 전 달입니다. 산업생산지수(Industrial Production Index)는 기준월까지 석 달간의 월평균 로그변화율로, 실업률(unemployment rate)은 같은 석 달 동안의 변화(%포인트)로 측정했습니다. 개인소비지출 물가지수(Personal Consumption Expenditures Price Index, PCE 물가지수)는 기준월과 1년 전 같은 달을 비교해 로그변화율을 구했습니다. 세 지표는 모두 세인트루이스 연방준비은행의 FRED-MD 2026년 10월 배포본에 담긴 원지수나 실업률로 다시 계산했습니다. 회의가 열린 뒤에 개정된 과거 통계도 포함된 수치입니다 ([세인트루이스 연방준비은행, FRED-MD](https://www.stlouisfed.org/research/economists/mccracken/fred-databases)).

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-opening">[표2-1]</a>에는 보건 위기를 다룬 2020년 4월, 물가 압력을 강조한 2022년 6월, 고용과 물가 양쪽의 위험을 평가한 2024년 9월의 지표와 성명에 나온 판단을 실었습니다. 위원회의 판단이 달랐던 시기의 지표를 비교하려고 군집을 추정하기 전에 세 사례를 골랐습니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표2-1] 세 정례회의 직전의 경제지표와 당시 FOMC 성명에 나타난 경기 판단"><table id="ctf-opening"><caption class="display-title">[표2-1] 세 정례회의 직전의 경제지표와 당시 FOMC 성명에 나타난 경기 판단</caption><thead><tr><th scope="col">발표일과 지표 기준월</th><th scope="col">산업생산 변화율 (%)<br><small>INDPRO</small></th><th scope="col">실업률 변화 (%p)<br><small>UNRATE</small></th><th scope="col">PCE 물가 상승률 (%)<br><small>PCEPI</small></th><th scope="col">성명에 나타난 판단과 전망</th></tr></thead><tbody><tr><th scope="row"><span class="ctf-date">2020-04-29</span><br><span class="ctf-date">2020-03</span></th><td class="ctf-number">−1.437</td><td class="ctf-number">+0.8</td><td class="ctf-number">+1.159</td><td>보건 위기로 경제활동과 일자리가 급격히 줄고 가계와 기업에 신용이 원활히 공급되지 않는다고 진단했습니다.</td></tr><tr><th scope="row"><span class="ctf-date">2022-06-15</span><br><span class="ctf-date">2022-05</span></th><td class="ctf-number">+0.174</td><td class="ctf-number">−0.3</td><td class="ctf-number">+6.564</td><td>고용 증가세가 견조하고 물가 상승률이 높다고 평가했습니다. 중국의 봉쇄 조치로 공급망 차질이 심해질 가능성이 크다고 봤습니다.</td></tr><tr><th scope="row"><span class="ctf-date">2024-09-18</span><br><span class="ctf-date">2024-08</span></th><td class="ctf-number">−0.143</td><td class="ctf-number">+0.3</td><td class="ctf-number">+2.407</td><td>물가 상승률이 목표에 가까워졌고 고용과 물가 목표를 둘러싼 위험도 대체로 균형을 이뤘다고 판단했습니다.</td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">기준월은 회의 직전 달입니다. INDPRO, UNRATE, PCEPI는 각 열의 원자료를 찾을 때 쓰는 계열 코드입니다. 산업생산은 석 달간 월평균 로그변화율, 실업률은 석 달 전과의 차이, PCE 물가는 전년 동월 대비 로그변화율입니다. 실업률 변화의 %p는 %포인트입니다. 세 지표는 극단값을 조정하기 전 값입니다. 마지막 열에는 위원회가 각 성명에서 밝힌 당시 판단과 전망을 요약했습니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/newsevents/pressreleases/monetary20200429a.htm">FOMC, 2020년 4월 29일 성명</a>, <a href="https://www.federalreserve.gov/newsevents/pressreleases/monetary20220615a.htm">FOMC, 2022년 6월 15일 성명</a>, <a href="https://www.federalreserve.gov/newsevents/pressreleases/monetary20240918a.htm">FOMC, 2024년 9월 18일 성명</a>).</p>

2020년 4월 행에서 실업률 변화가 +0.8%포인트인 까닭은 기준월이 3월이기 때문입니다. 3월의 실업률 4.4%에서 2019년 12월의 3.6%를 뺀 값이므로 4월 중 실업률이 얼마나 올랐는지는 이 행에 반영되지 않습니다. 기준월과 별도로 수치를 공표한 날짜도 중요합니다. 같은 달의 통계라도 처음 발표한 뒤 개정될 수 있습니다. 이처럼 배포 시점으로 구분한 통계 판본을 빈티지(vintage)라고 합니다. 이 글에서는 과거 회의를 같은 빈티지로 비교했습니다. 회의 당시 위원회가 볼 수 있던 수치는 달랐을 수 있습니다.

## 3. 경제지표의 거리와 성명서의 유사도 {#fomc-measures}

### 3.1 경기 급변기에 지표 차이를 재는 척도 {#fomc-economic-distance}

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-fig1">[그림3-1]</a>에서 점의 높이는 회의별 세 지표를 조정하기 전의 값입니다. 점의 색과 모양은 경제지표로 나눈 세 군집 M1, M2, M3를 표시합니다. 번호는 각 집단이 훈련 기간에 처음 나타난 순서입니다. 2020년 봄에는 산업생산이 급감하고 실업률이 급등했습니다. 이때의 급등락으로 전체 기간의 변동 폭이 커지면 다른 시기의 생산과 고용 차이는 상대적으로 작아 보입니다. 한편 원래 단위로 비교하면 산업생산 변화율이 1%포인트 벌어진 경우와 실업률 변화가 1%포인트 벌어진 경우를 같은 크기의 차이로 셉니다. 평소 움직임이 작은 지표라면 같은 1%포인트 차이도 더 이례적입니다. 그래서 먼저 극단값의 영향을 줄인 뒤 각 지표의 변동 폭을 기준으로 회의 사이의 차이를 쟀습니다.

<figure class="ctf-figure" id="ctf-fig1"><a href="/images/post/cluster_text_fomc/fig01_macro.png" aria-label="[그림3-1] 확대"><img src="/images/post/cluster_text_fomc/fig01_macro.png" width="1736" height="1271" loading="lazy" alt="2017–2024년 각 회의의 세 지표를 보여 주는 시계열. 2020년 봄에는 산업생산이 급감하고 실업률이 급등합니다. 2021–2022년에는 물가 상승률이 높아집니다."></a><figcaption><span class="display-title">[그림3-1] 정례회의 직전 세 경제지표의 변화와 회의별 군집, 2017–2024년</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">각 패널에서 점 하나는 정례회의 한 건입니다. 가로 위치는 회의가 끝난 날짜이고 높이는 2026년 10월 배포본으로 계산한 지표 값입니다. 점의 높이는 극단값을 조정하기 전 수치입니다. 위에서부터 직전 달까지 산업생산의 3개월 월평균 로그변화율(%), 실업률의 3개월 변화(%포인트), PCE 물가의 전년 동월 대비 로그변화율(%)을 표시했습니다. 실선은 이웃한 회의의 관측값을 연결합니다. 점의 색과 모양으로 각 회의가 속한 경제지표 군집을 구분했습니다. 군집을 정할 때에는 훈련 표본에서 지표별로 구한 5백분위수와 95백분위수 범위를 벗어나는 값을 각각 가까운 경계값으로 바꾼 뒤 표준화했습니다. M1부터 M3까지의 번호는 훈련 기간에 각 군집이 처음 나타난 순서입니다. 채운 점은 세 집단의 중심을 정하는 데 쓴 2017–2022년 회의 47건입니다. 옅은 바탕의 빈 점은 그 중심 가운데 가장 가까운 곳에 배정한 2023–2024년 회의 16건입니다.</span></span><span class="display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 일정</a>).</span></figcaption></figure>

각 지표의 극단값을 조정할 경계는 훈련 회의 47건으로 정했습니다. 값을 작은 것부터 나열해 정한 하단 5백분위수(5th percentile)보다 낮으면 그 하단값으로 바꾸고 상단 95백분위수보다 높으면 상단값으로 바꿨습니다. 이런 조정을 윈저화(winsorization)라고 합니다. 이어서 조정한 값에서 지표별 훈련 평균을 빼고 훈련 표준편차(standard deviation)로 나눴습니다. 이렇게 표준화(standardization)한 값이 1만큼 벌어졌다면 두 회의에서 조정한 지표값의 차이는 훈련 표준편차 하나에 해당합니다. 후속 16건에도 훈련 표본의 경계값과 척도를 적용했습니다.

두 회의의 표준화 값 차이를 지표별로 제곱해 더한 뒤 제곱근을 취하면 유클리드 거리(Euclidean distance)를 얻습니다. 산업생산과 실업률이 각각 1표준편차만큼 벌어졌다면 거리 제곱에 1씩 기여합니다. 두 회의의 원래 값이 한 지표에서 모두 같은 쪽 경계를 벗어났다면 윈저화한 값이 같아져 그 지표가 거리 제곱에 더하는 몫은 0입니다.

### 3.2 성명서에 나온 표현의 빈도와 가중치 {#fomc-text-distance}

두 회의의 경제지표는 이미 수치로 비교할 수 있습니다. 두 성명의 문구를 비교하려면 먼저 어떤 표현에 얼마의 가중치를 줄지 정해야 합니다. 2022년 5월과 6월 성명은 러시아의 우크라이나 침공을 각각 두 차례 *invasion*이라고 적었습니다 ([FOMC, 2022년 5월 4일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220504a.htm), [FOMC, 2022년 6월 15일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220615a.htm)). 훈련 성명 47편 중 이 낱말이 나오는 성명은 세 편뿐입니다. 거의 모든 성명에 나오는 말에 비해 *invasion*은 두 회의가 같은 사안을 다뤘다는 단서가 됩니다. 한 성명 안에서 표현이 나온 횟수가 단어 빈도(term frequency, TF)입니다. 어떤 표현을 담은 문서가 드물수록 큰 값을 주는 가중치를 역문서빈도(inverse document frequency, IDF)라고 합니다. 두 정보를 결합한 TF–IDF는 경제학 연구에서 문서를 수치 자료로 바꾸는 방법을 다룬 「Text as Data」에도 소개돼 있습니다 ([Gentzkow, Kelly and Taddy, 2019](https://www.aeaweb.org/articles?id=10.1257/jel.20181020)).

두 글자 이상인 영문 낱말을 소문자로 바꾸고 관사나 전치사처럼 분석에서 제외할 불용어(stop words)를 뺐습니다. 불용어를 뺀 다음 개별 낱말(unigram)과 이웃한 두 낱말의 쌍(bigram)이 각각 몇 번 나오는지 셌습니다. 훈련 성명 47편 가운데 두 편 이상에 나오면서 등장한 성명의 비율이 95%를 넘지 않는 표현 1,532개를 골랐습니다. 숫자와 분수는 영문 낱말을 고르는 단계에서 빠지므로 숫자로 적힌 금리 조정 폭은 문구 점수에 직접 들어가지 않습니다. 부정이나 가능성을 나타내는 말도 불용어로 지정했는지, 몇 편에 나왔는지에 따라 남거나 빠집니다 ([부록 A.3](/post/analysis_cluster_text_fomc/#fomc-text-coordinates)).

어떤 표현이 한 성명에 나온 횟수를 \(c>0\), 그 표현을 담은 훈련 성명 수를 \(\mathrm{df}\)로 놓습니다. 성명별로 가중치의 크기를 맞추기 전에는 이 표현의 가중치 \(w\)를 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-1">[식 1]</a>로 계산합니다. 첫 괄호는 등장 횟수가 늘 때 가중치가 완만하게 올라가도록 로그를 취한 TF이고 둘째 괄호는 훈련 성명 47편을 기준으로 구한 IDF입니다. \(\log\)는 자연로그이며 해당 표현이 없는 문서에서 그 가중치는 0입니다.

<div class="numbered-equation" id="eq-1">

<div class="equation-body">

$$
w=(1+\log c)\left[1+\log\!\left(\frac{1+47}{1+\mathrm{df}}\right)\right].
$$

</div>

<div class="equation-number">[식 1]</div>

</div>

*invasion*의 IDF는 \(1+\log(48/4)=3.485\)입니다. 5월과 6월에 두 번씩 나왔으므로 두 성명에서 정규화 전 가중치는 모두 5.900입니다. 쓰인 표현이 많거나 같은 말이 자주 반복되는 성명에서는 가중치를 제곱해 더한 값도 커질 수 있습니다. 성명끼리 비교할 수 있도록 한 성명의 어휘 1,532개에 붙은 가중치를 정해진 순서로 배열해 하나의 벡터로 만들었습니다. 가중치를 각각 제곱해 더한 값의 제곱근이 벡터의 길이입니다. 각 가중치를 이 길이로 나눠 모든 성명 벡터의 길이를 1로 맞추자 *invasion*의 최종 가중치는 5월 0.141, 6월 0.149가 됐습니다.

두 성명에서 같은 표현에 붙은 가중치를 곱하고 모든 표현에 걸쳐 더한 값이 코사인 유사도(cosine similarity)입니다. 앞서 길이를 1로 맞췄으므로 같은 표현을 비슷한 비중으로 쓸수록 이 값이 커집니다. 5월과 6월 성명에서 *invasion*의 가중치 곱은 약 0.021입니다. 두 성명이 공유한 표현 224개의 몫을 모두 더하면 0.815입니다. 공통 표현이 없으면 0, 자기 자신과 비교하면 1입니다. 최근접 이웃을 고를 때 지표에서는 거리가 가장 짧은 회의를, 문구에서는 이 유사도가 가장 높은 회의를 택합니다. 두 점수의 단위가 달라도 같은 후보들 중 어느 날짜를 골랐는지는 비교할 수 있습니다.

### 3.3 인접한 정례회의 성명 사이의 유사도 {#fomc-adjacency}

2022년 5월과 6월처럼 연달아 열린 정례회의에서는 경기 여건이 이어지고 위원회가 앞선 성명의 표현을 다시 쓸 수도 있습니다. 문구가 비슷한 두 성명이 일정상 바로 앞뒤에 발표됐는지도 따로 확인했습니다. 연준 연구진은 연속해서 발표된 FOMC 성명의 어휘가 얼마나 유지됐는지 코사인 유사도로 측정했습니다 ([Acosta and Meade, 2015](https://www.federalreserve.gov/econresdata/notes/feds-notes/2015/semantic-analysis-of-the-FOMCs-postmeeting-statement-20150930.html)). 이 글에서는 두 회의의 어휘가 얼마나 겹쳤는지를 훈련기에 정한 어휘와 IDF로 측정해 63편 사이의 유사도를 모두 구했습니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-fig2">[그림3-2]</a>에서 가로축과 세로축은 모두 발표 순서입니다. 대각선 바로 옆의 한 칸은 두 발표 사이에 다른 정례회의가 없었다는 뜻입니다. 실제로 며칠이 지났는지는 회의쌍마다 다릅니다.

<figure class="ctf-figure" id="ctf-fig2"><a href="/images/post/cluster_text_fomc/fig02_cosine.png" aria-label="[그림3-2] 확대"><img src="/images/post/cluster_text_fomc/fig02_cosine.png" width="1627" height="1240" loading="lazy" alt="성명 63편을 발표일 순서로 늘어놓은 유사도 행렬. 훈련 성명에서 이웃한 쌍의 중앙값은 0.840, 이웃하지 않은 쌍은 0.133입니다."></a><figcaption><span class="display-title">[그림3-2] 발표 순서로 배열한 FOMC 성명서 63편의 코사인 유사도</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">가로축과 세로축에 같은 성명 63편을 발표일 순서로 놓았습니다. 색이 짙을수록 두 문서의 유사도가 높습니다(범위 0–1). 회색 대각선은 자기 자신과의 비교(유사도 1)입니다. 대각선 바로 위아래의 칸은 연속해서 열린 두 정례회의의 성명을 비교한 결과입니다. 점선은 이 칸들의 바깥 경계입니다. 붉은 선은 훈련 성명 47편과 후속 성명 16편의 경계입니다. 모든 칸에서 성명별 표현 횟수를 가중치로 바꾸는 방식은 같습니다. 비교에 쓸 표현 1,532개와 각 표현이 얼마나 드문지를 나타내는 역문서빈도(IDF)는 2017–2022년 성명 47편에서 정했습니다. 각 성명에서 센 표현 횟수는 로그로 환산해 단어 빈도(TF) 가중치에 반영했습니다.</span></span><span class="display-source">출처: 저자 계산 및 정리 (<a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</span></figcaption></figure>

훈련 성명마다 나머지 46편에서 가장 비슷한 성명을 골랐습니다. 47편 중 46편에서는 바로 앞이나 뒤 정례회의의 성명이 뽑혔습니다. 이번에는 회의당 한 편만 고르지 않고 훈련 회의 두 건으로 만들 수 있는 모든 쌍을 한 번씩 셌습니다. 일정상 이웃한 46쌍의 코사인 유사도 중앙값은 0.840이었고 사이에 다른 정례회의가 있는 1,035쌍에서는 0.133이었습니다. 이웃한 문구가 서로 닮는 경향이 강하므로 세 사례에서는 바로 앞과 뒤의 정례회의를 후보에서 뺀 결과도 비교했습니다 (<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-nonadj">[표A-2]</a>).

### 3.4 경제지표와 성명에서 군집 수를 선택하는 기준 {#fomc-clustering}

최근접 이웃은 한 회의를 다른 실제 회의 한 건과 짝짓습니다. 여러 회의를 함께 묶을 때에는 지표와 문구 각각에 k-평균(k-means)을 적용합니다. 군집 수 \(K\)를 정해 두고 각 회의와 그 회의가 속한 집단 중심 사이의 거리 제곱합을 줄이는 방법입니다. 회의 \(i\)의 벡터를 \(x_i\), 소속 군집의 번호를 \(g_i\), 군집 \(k\)의 중심을 \(\mu_k\)로 표시합니다. 지표 벡터는 표준화된 세 수치이고 문서 벡터는 길이를 1로 맞춘 1,532개 어휘 가중치입니다. 훈련 회의 47건이 각각 소속 군집의 중심에서 얼마나 떨어져 있는지를 유클리드 거리로 재고, 그 거리의 제곱을 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-2">[식 2]</a>와 같이 더합니다. 이 합이 가장 작아지도록 회의별 소속과 군집별 중심을 함께 정합니다.

<div class="numbered-equation" id="eq-2">

<div class="equation-body">

$$
\min_{g,\mu}\ \sum_{i=1}^{47}\lVert x_i-\mu_{g_i}\rVert_2^2 .
$$

</div>

<div class="equation-number">[식 2]</div>

</div>

k-평균은 각 회의를 가장 가까운 중심에 배정한 뒤 그 집단의 평균으로 중심을 갱신합니다. 한 지표에서 세 회의의 값이 0, 1, 5이고 두 중심을 0과 5에 두면 1은 0 쪽에 배정됩니다. 새 중심은 0.5와 5이며 더 이상 배정이 바뀌지 않습니다.

같은 성명 벡터라도 최근접 이웃을 찾을 때는 다른 성명과, 군집을 정할 때는 집단의 중심과 비교합니다. 길이가 1인 두 성명 벡터가 이루는 각을 \(\theta\)라 하면 두 문서 간 거리 제곱은 \(2-2\cos\theta\)입니다. 문서끼리는 코사인이 클수록 거리가 짧습니다. 한편 군집 중심은 소속 성명 벡터를 평균한 값이므로 길이가 1일 필요가 없습니다. 성명 배정에는 길이를 다시 조정하지 않은 군집 중심까지의 유클리드 거리를 썼습니다.

중심을 늘릴수록 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-2">[식 2]</a>에서 구한 거리 제곱합의 최솟값은 작아지거나 그대로입니다. 이 값만으로 군집 수를 고르면 소수의 회의가 별도 집단이 되어도 좋은 분류처럼 보일 수 있습니다. 군집들이 얼마나 잘 갈리는지 판단할 때에는 개별 회의에서 자기 군집의 다른 회의들까지 평균 거리를 구합니다. 다른 군집에 속한 회의들까지의 평균 거리도 군집별로 구하고 그중 가장 작은 값을 고릅니다. 두 거리를 비교하는 실루엣 점수(silhouette score)는 자기 군집 안의 회의가 이웃 군집보다 상대적으로 가까울수록 큽니다. 자기 군집까지의 평균 거리가 더 짧으면 양수이고 두 거리가 같으면 0입니다 ([Rousseeuw, 1987](https://doi.org/10.1016/0377-0427%2887%2990125-7)).

이 글에서는 군집 수를 둘에서 다섯까지 바꾸면서 계산이 수렴하고 가장 작은 군집에 회의가 네 건 이상이며 훈련 회의의 평균 실루엣이 양수인 후보만 남겼습니다. 남은 후보들의 평균 실루엣을 비교해 최고점에서 0.02 이내인 후보 중 군집 수가 가장 작은 것을 택했습니다.

지표에서 네 군집의 점수는 0.566이었으나 한 군집에 회의가 세 건뿐이어서 세 군집(0.489)을 택했습니다. 문구에서도 다섯 군집의 점수 0.296이 가장 높았으나 한 군집에 성명이 세 편뿐이었습니다. 남은 후보 중 네 군집(0.266)과 세 군집(0.263)의 차이는 0.02보다 작아 세 군집을 택했습니다. 두 자료에서 같은 수의 군집을 선택했어도 어느 회의들이 함께 묶이는지는 별개의 문제입니다. 후보별 군집의 크기와 점수는 계산 조건과 함께 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-k">[표A-1]</a>에 제시했습니다.

## 4. 세 정책 국면에서 경제지표와 문구가 가리키는 비교 상대 {#fomc-neighbor-cases}

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-neighbors">[표4-1]</a>은 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-opening">[표2-1]</a>의 세 회의에서 지표가 가장 가까운 회의와 문구가 가장 비슷한 회의를 각각 골랐을 때의 날짜와 점수입니다. 첫 열은 사례 회의의 발표일입니다. 그 옆에는 각 기준에서 고른 훈련 회의의 날짜와 점수를 적었습니다. 2020년 4월과 2022년 6월의 후보는 훈련 회의 47건에서 자기 자신을 뺀 46건입니다. 그래서 해당 회의보다 나중에 열린 정례회의가 가장 가까울 수도 있습니다. 2024년 9월의 후보는 그보다 앞서 열린 훈련 회의 47건 전부입니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표4-1] 세 사례와 경제지표 또는 성명 문구가 가장 비슷한 훈련 회의"><table id="ctf-neighbors"><caption class="display-title">[표4-1] 세 사례와 경제지표 또는 성명 문구가 가장 비슷한 훈련 회의</caption><thead><tr><th scope="col">사례 발표일</th><th scope="col">지표가 가장 비슷한 회의</th><th scope="col">지표 거리 ↓</th><th scope="col">문구가 가장 비슷한 회의</th><th scope="col">코사인 유사도 ↑</th></tr></thead><tbody><tr><th scope="row"><span class="ctf-date">2020-04-29</span></th><td><span class="ctf-date">2020-06-10</span></td><td class="ctf-number">0.003</td><td><span class="ctf-date">2020-06-10</span></td><td class="ctf-number">0.949</td></tr><tr><th scope="row"><span class="ctf-date">2022-06-15</span></th><td><span class="ctf-date">2022-03-16</span></td><td class="ctf-number">0.481</td><td><span class="ctf-date">2022-05-04</span></td><td class="ctf-number">0.815</td></tr><tr><th scope="row"><span class="ctf-date">2024-09-18</span></th><td><span class="ctf-date">2019-01-30</span></td><td class="ctf-number">0.478</td><td><span class="ctf-date">2022-07-27</span></td><td class="ctf-number">0.457</td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">세 지표의 극단값을 조정하고 단위를 맞춘 뒤, 두 회의 사이의 지표별 차이를 제곱해 더하고 제곱근을 취했습니다. 이 거리(↓)가 가장 짧은 회의를 골랐습니다. 성명별로 표현의 출현 횟수를 세고 훈련 성명에서 정한 어휘와 역문서빈도(IDF)를 적용해 가중치를 구했습니다. 코사인 유사도(↑)가 가장 높은 회의를 성명 문구가 가장 비슷한 회의로 골랐습니다. 동률이면 이른 날짜를 적었습니다. 사례 회의 자신을 뺀 훈련 회의가 후보입니다. 사례의 바로 앞뒤에 열린 훈련 회의도 포함했습니다. 세 사례의 후보는 차례로 46건, 46건, 47건입니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</p>

### 4.1 2020년 봄의 생산 감소와 실업 급증, 신용 공급에 대한 판단 {#fomc-pandemic-case}

2020년 4월 29일 회의는 두 기준 모두에서 6월 10일과 짝을 이뤘습니다. 두 회의의 지표 거리는 0.003이었지만 원래 지표에서는 충격의 크기가 달랐습니다. 극단값을 조정하기 전에는 두 회의의 산업생산 변화율이 −1.437%와 −5.497%, 실업률 변화는 +0.8%포인트와 +9.7%포인트였습니다. 두 회의 모두 산업생산 변화율은 훈련 표본의 하단 경계보다 낮아 −1.158%로 조정됐습니다. 실업률 변화는 모두 상단 경계보다 커 +0.620%포인트로 조정됐습니다. 두 지표의 차이가 사라지자 거리에는 물가 차이만 남았습니다. 7월 29일도 같은 거리였으며 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-neighbors">[표4-1]</a>에는 동률일 때 이른 날짜를 고르는 규칙에 따라 6월 10일을 적었습니다.

두 성명에는 공중보건 조치에 따른 경제활동 위축과 일자리 상실을 다룬 표현이 반복됐습니다. 코사인 유사도는 0.949였습니다. 두 성명이 문구를 공유했어도 신용 공급에 대한 위원회의 판단은 그사이 달라졌습니다. 4월에는 가계와 기업에 신용이 원활히 공급되지 않는다고 진단했습니다 ([FOMC, 2020년 4월 29일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20200429a.htm)). 6월에는 금융 여건이 나아졌다고 평가하면서 경제활동과 신용 공급을 뒷받침한 정책 조치를 그 배경의 하나로 들었습니다 ([FOMC, 2020년 6월 10일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20200610a.htm)).

### 4.2 2022년 6월의 물가 압력과 공급망 우려 {#fomc-inflation-case}

2022년 6월 15일 회의는 두 기준에서 비교 상대가 달랐습니다. 경제지표가 가장 비슷한 때는 3월 16일(거리 0.481)이었고 성명은 바로 앞선 5월 4일(코사인 유사도 0.815)과 가장 비슷했습니다. 5월과 6월 성명에는 에너지 가격 상승과 인플레이션 위험, 중국의 봉쇄 조치로 공급망 차질이 심해질 수 있다는 우려가 함께 나옵니다 ([FOMC, 2022년 5월 4일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220504a.htm), [FOMC, 2022년 6월 15일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220615a.htm)). 3월 성명도 러시아의 우크라이나 침공을 다뤘지만 6월 성명과의 유사도는 0.598이었습니다 ([FOMC, 2022년 3월 16일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220316a.htm)).

5월과 6월의 실업률 변화는 똑같이 −0.3%포인트였고 산업생산 변화율은 각각 +0.415%와 +0.174%였습니다. 두 회의의 거리 제곱을 지표별로 나누면 어느 지표의 차이가 컸는지 드러납니다. 경계값 조정과 표준화를 거친 뒤 세 지표 차이를 각각 제곱해 더하면 0.2824입니다. 그중 산업생산 차이를 제곱한 값이 0.2821로 합계의 99.9%를 차지했습니다. 합계의 제곱근인 0.531이 5월과 6월 사이의 지표 거리입니다. 문구에서는 5월이 가장 가까웠어도 지표에서는 6월과 3월의 거리 0.481이 더 짧았습니다.

문구에서 5월이 뽑힌 데에는 두 성명이 연달아 발표됐다는 사정도 작용했을 수 있습니다. 6월 바로 앞뒤에 열린 정례회의를 후보에서 빼도 지표가 가장 비슷한 회의는 3월 16일이었습니다. 문구에서는 9월 21일 성명이 가장 가까웠습니다 (<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-nonadj">[표A-2]</a>).

### 4.3 2024년 9월의 금리 인하와 보유자산 감축 {#fomc-rate-cut-case}

2024년 9월 회의는 2020년과 2022년의 두 사례와 달리 훈련 기간이 지난 뒤에 열렸습니다. 과거의 47건 가운데 지표가 가장 비슷한 회의는 2019년 1월이었습니다. 산업생산 변화율은 2024년 9월과 2019년 1월에 각각 −0.143%와 −0.002%, 실업률 변화는 +0.3%포인트와 +0.2%포인트, PCE 물가 상승률은 +2.407%와 +1.848%였습니다. 극단값을 조정하고 각 지표에서 두 회의의 차이를 훈련 표준편차로 나눠 제곱하면 순서대로 0.0965, 0.0436, 0.0887입니다. 세 값을 합한 뒤 제곱근을 구한 0.478은 후보 47건 가운데 가장 짧은 거리였습니다.

2019년 1월 위원회는 세계 경제와 금융시장의 동향, 낮은 물가 압력을 고려해 금리 조정을 서두르지 않겠다고 밝혔습니다 ([FOMC, 2019년 1월 30일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20190130a.htm)). 이 성명과 2024년 9월 성명의 어휘를 비교하면 유사도는 0.103에 그쳤습니다.

2024년 9월 성명과 문구가 가장 비슷했던 2022년 7월 성명에는 보유자산 감축 방침이 실렸습니다. 두 성명에서 위원회는 국채와 기관채, 기관 주택저당증권의 보유액을 계속 줄이겠다고 밝혔습니다 ([FOMC, 2022년 7월 27일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220727a.htm), [FOMC, 2024년 9월 18일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20240918a.htm)). 이 방침에 쓰인 단어쌍 *continue reducing*은 두 성명이 공유한 110개 표현 중 하나입니다. 이 단어쌍의 가중치 곱은 0.0095로, 공유한 표현들의 가중치 곱을 모두 더한 코사인 유사도 0.457의 일부입니다. 0.457은 후보 47편 중 최고값이지만 2020년 봄 두 성명의 0.949에는 크게 못 미칩니다.

보유자산에 관한 방침은 같았어도 두 회의가 마주한 물가 여건은 달랐습니다. 산업생산 변화율만 보면 2024년 9월(−0.143%)은 2019년 1월(−0.002%)보다 2022년 7월(−0.123%)에 더 가깝습니다. 그런데 2022년 7월의 PCE 물가 상승률은 +6.970%로, 훈련 표본의 상단 경계인 +6.456%까지 낮춰도 2024년 9월의 +2.407%와 차이가 큽니다. 두 회의의 지표값 중 경계를 벗어난 값만 조정하고 각각 표준화한 뒤, 두 회의 사이의 차이를 지표별로 제곱해 더했습니다. 그 합 5.339 가운데 물가 차이를 제곱한 값이 4.638로 86.9%를 차지했습니다. 두 회의의 지표 거리 2.311은 이 합의 제곱근입니다.

### 4.4 두 기준에서 같은 회의가 선택된 빈도 {#fomc-neighbor-agreement}

경제지표와 성명 문구에서 같은 회의가 최근접 이웃으로 뽑힌 경우는 훈련 회의 47건 중 10건, 후속 회의 16건 중 2건이었습니다. 훈련 기간의 일치 사례 중 9건에서는 두 기준 모두 공동 1위가 없었습니다. 나머지 한 건은 앞의 2020년 4월 사례로, 지표 거리 동률에서 먼저 열린 6월 회의를 택한 결과입니다. 후속 기간의 일치 사례 2건에는 동률이 없었습니다.

2022년 6월에는 지표로 3월을, 문구로 5월을 골랐습니다. 그런데 여러 회의를 함께 묶어 보니 세 회의가 한 지표 집단에 속했고 세 성명도 한 문구 집단에 모였습니다. 두 기준에서 가장 가까운 회의의 날짜만 대조하면 이 공통점을 놓칩니다. 훈련 회의들이 집단별로 어떤 경기 여건과 문구를 공유했는지 보면 어느 시기에 두 분류가 비슷했고 어느 시기에 달랐는지 알 수 있습니다.

## 5. 경기 변화와 성명 문구의 시기별 대응 {#fomc-agreement}

### 5.1 생산과 고용이 회복된 회의, 물가 상승률이 높았던 회의 {#fomc-macro-groups}

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-macro">[표5-1]</a>의 M1, M2, M3는 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-fig1">[그림3-1]</a>에서 색과 모양으로 표시한 경제지표 군집입니다. 번호는 훈련 기간에 각 집단이 처음 나타난 순서여서 경기의 좋고 나쁨을 나타내지는 않습니다. 표에 나타낸 중앙값과 범위는 각 군집의 훈련 회의에서 구한 조정 전 지표입니다. 대표 회의는 조정과 표준화를 거친 세 지표가 해당 군집 중심에 가장 가까운 실제 훈련 회의입니다. 예를 들어 M1의 30건에서는 산업생산 변화율 중앙값이 +0.006%였지만 최솟값은 −5.497%였습니다. 2020년 봄의 생산 급락기까지 포함한 M1 전체를 경기 안정기로 보기는 어렵습니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표5-1] 경제지표 군집별 회의 수와 훈련 기간의 산업생산, 실업률 및 물가"><table id="ctf-macro"><caption class="display-title">[표5-1] 경제지표 군집별 회의 수와 훈련 기간의 산업생산, 실업률 및 물가</caption><thead><tr><th scope="col">지표 군집</th><th scope="col">2017–22 / 2023–24 (건)</th><th scope="col">산업생산 변화율 (%)<br><small>INDPRO</small></th><th scope="col">실업률 변화 (%p)<br><small>UNRATE</small></th><th scope="col">PCE 물가 상승률 (%)<br><small>PCEPI</small></th><th scope="col">대표 훈련 회의</th></tr></thead><tbody><tr><th scope="row">M1</th><td class="ctf-number">30 / 12</td><td class="ctf-number">0.006<br><small>−5.497 ~ 0.609</small></td><td class="ctf-number">−0.1<br><small>−0.6 ~ 9.7</small></td><td class="ctf-number">1.710<br><small>0.489 ~ 2.601</small></td><td><span class="ctf-date">2018-12-19</span></td></tr><tr><th scope="row">M2</th><td class="ctf-number">4 / 0</td><td class="ctf-number">0.709<br><small>0.389 ~ 3.666</small></td><td class="ctf-number">−2.5<br><small>−4.8 ~ −1.1</small></td><td class="ctf-number">1.180<br><small>1.151 ~ 1.326</small></td><td><span class="ctf-date">2020-11-05</span></td></tr><tr><th scope="row">M3</th><td class="ctf-number">13 / 4</td><td class="ctf-number">0.174<br><small>−0.123 ~ 1.305</small></td><td class="ctf-number">−0.3<br><small>−1.0 ~ 0.1</small></td><td class="ctf-number">5.911<br><small>3.894 ~ 6.970</small></td><td><span class="ctf-date">2022-06-15</span></td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">건수는 두 기간을 따로 셌습니다. 지표의 윗줄은 해당 군집의 훈련 회의에서 구한 중앙값이고 아랫줄은 같은 회의들의 최솟값과 최댓값입니다. 모두 극단값 조정 전 수치입니다. 산업생산은 석 달간 월평균 로그변화율, 실업률은 석 달 전과의 차이, PCE 물가는 전년 동월 대비 로그변화율입니다. 대표 회의는 세 지표의 극단값을 조정한 뒤 표준화해 구한 군집 중심에 가장 가깝습니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 일정</a>).</p>

M2의 네 회의가 열린 2020년 9월–2021년 1월에는 생산이 반등하고 실업률이 빠르게 낮아졌습니다. 이 네 회의에서 석 달간 실업률 변화의 중앙값은 −2.5%포인트였습니다. M3는 2021년 6월부터 나타난 13건으로 물가 상승률 중앙값이 5.911%였습니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-neighbors">[표4-1]</a>에서 비교한 2022년 3월과 5월, 6월이 모두 이 고물가 집단에 속했고 그중 6월은 M3 중심에 가장 가까운 훈련 회의였습니다.

### 5.2 팬데믹의 신용 지원 문구와 물가 위험 문구 {#fomc-text-groups}

성명으로 나눈 세 군집을 T1, T2, T3라고 부릅니다. 경제지표의 M1–M3처럼 훈련기에 처음 나타난 순서대로 번호를 매겼으며 발표 날짜는 군집을 정하는 데 쓰지 않았습니다. 같은 번호라도 두 분류에서 같은 회의를 가리킨다는 보장은 없습니다.

어떤 문구가 각 집단을 구별하는지 알아보기 위해 표현마다 TF–IDF 가중치의 집단 안팎 평균을 비교했습니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-text">[표5-2]</a>의 T3라면 일곱 편의 평균에서 T3 밖의 40편 평균을 뺍니다. 그 표현이 없는 성명도 가중치 0으로 해당 평균에 포함합니다. 표에는 집단마다 안팎의 평균 차이가 가장 큰 표현 다섯 개를 실었습니다. 대표 성명은 전체 어휘를 고려했을 때 중심에 가장 가까운 훈련 성명으로 따로 골랐습니다. 대표 표현 다섯 개는 집단 전반에서 두드러진 말이고 대표 성명은 어느 경기 판단이나 정책 방침이 실제 문장에 담겼는지 보여 주는 한 편의 사례입니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표5-2] 성명서 군집별 회의 수와 훈련기에 두드러진 표현"><table id="ctf-text"><caption class="display-title">[표5-2] 성명서 군집별 회의 수와 훈련기에 두드러진 표현</caption><thead><tr><th scope="col">문구 군집</th><th scope="col">2017–22 / 2023–24 (건)</th><th scope="col">훈련 기간의 첫 회의와 마지막 회의</th><th scope="col">대표 표현 5개 (단어 또는 단어쌍)</th><th scope="col">대표 훈련 회의</th></tr></thead><tbody><tr><th scope="row">T1</th><td class="ctf-number">25 / 0</td><td><span class="ctf-date">2017-02-01</span> ~ <span class="ctf-date">2020-01-29</span></td><td>based, based measures, symmetric, symmetric percent, expected</td><td><span class="ctf-date">2018-05-02</span></td></tr><tr><th scope="row">T2</th><td class="ctf-number">15 / 0</td><td><span class="ctf-date">2020-04-29</span> ~ <span class="ctf-date">2022-01-26</span></td><td>economy, support economy, businesses, credit, credit households</td><td><span class="ctf-date">2021-01-27</span></td></tr><tr><th scope="row">T3</th><td class="ctf-number">7 / 16</td><td><span class="ctf-date">2022-03-16</span> ~ <span class="ctf-date">2022-12-14</span></td><td>reducing, related, war, highly, addition committee</td><td><span class="ctf-date">2022-07-27</span></td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">2017–2022년 훈련 성명 47편을 군집 안과 밖으로 나눠 각 표현의 TF–IDF 가중치를 따로 평균했습니다. 그 표현이 없는 성명도 가중치 0으로 평균에 포함했습니다. 안쪽 평균에서 바깥쪽 평균을 뺀 값이 큰 순서로 다섯 개를 골랐습니다. 대표 성명은 해당 군집의 훈련 성명 중 중심까지 유클리드 거리가 가장 짧은 한 편입니다. 단어쌍은 관사와 전치사 등 분석에서 제외할 낱말을 먼저 지운 뒤 만들었습니다. 예를 들어 표의 addition committee는 2022년 7월 성명에 나오는 “In addition, the Committee”에서 관사 the 등을 제외한 결과입니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</p>

훈련 성명을 발표일 순서로 놓으면 각 문구 집단이 어느 시기에 나타났는지 드러납니다. T1의 25편은 2017년 2월–2020년 1월에 발표됐습니다. 대표 성명은 금융시장 가격에 반영된 인플레이션 보상(inflation compensation)과 대칭적 물가 목표를 언급했습니다 ([FOMC, 2018년 5월 2일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20180502a.htm)). 팬데믹 초기인 2020년 4월부터 2022년 1월까지는 15편이 T2를 이뤘습니다. 중심에 가장 가까운 성명은 경제활동을 뒷받침하고 가계와 기업에 신용을 공급하는 방침을 다뤘습니다 ([FOMC, 2021년 1월 27일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20210127a.htm)). 2022년 3–12월 일곱 편이 속한 T3의 대표 성명에는 전쟁이 물가에 가하는 압력과 연준의 보유자산 감축 방침이 함께 나옵니다 ([FOMC, 2022년 7월 27일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220727a.htm)).

### 5.3 고물가로 분류한 시점과 성명 문구가 바뀐 시점 {#fomc-training-agreement}

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-fig3">[그림5-1]</a>의 한 칸은 지표와 문구에서 해당 행과 열의 집단에 동시에 속한 회의 수입니다. 왼쪽의 훈련 회의 가운데 팬데믹 이전 T1의 25건은 모두 M1이고 2022년 3월부터 T3에 속한 일곱 건은 모두 M3입니다. 두 시기 사이에 신용 지원을 다룬 T2의 15건 가운데 지표로는 M1에 5건, 생산이 반등하고 실업률이 하락한 M2에 4건, 고물가의 M3에 6건이 속했습니다. 지표를 기준으로 처음 M3에 속한 회의는 2021년 6월이었습니다. 그때도 위원회는 신용 공급을 지원하겠다고 밝혔습니다. 당시 성명은 물가가 오른 데 주로 일시적 요인이 작용했다고도 평가했습니다 ([FOMC, 2021년 6월 16일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20210616a.htm)). 2022년 3월은 훈련 성명의 전반적인 표현이 T3로 바뀐 시점입니다.

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-fig3">[그림5-1]</a>의 주에 제시한 조정 랜드 지수(adjusted Rand index, \(\mathrm{ARI}\))는 두 분류에서 같은 회의들이 얼마나 자주 함께 묶이는지를 요약한 값입니다. 한 칸의 숫자는 회의 건수이지만 이 지수를 계산할 때에는 서로 다른 회의 두 건을 한 쌍으로 셉니다.

<figure class="ctf-figure" id="ctf-fig3"><a href="/images/post/cluster_text_fomc/fig03_agreement.png" aria-label="[그림5-1] 확대"><img src="/images/post/cluster_text_fomc/fig03_agreement.png" width="1736" height="961" loading="lazy" alt="왼쪽은 훈련 회의 47건입니다. 경제지표로 같은 집단에 속한 M1을 성명 문구에 따라 T1, T2, T3로 나누면 차례로 25건, 5건, 0건입니다. 같은 순서로 M2는 0건, 4건, 0건이고 M3은 0건, 6건, 7건입니다. 오른쪽의 후속 회의 16건은 문구로 모두 T3에 속합니다. 지표로는 M1이 12건, M3가 4건입니다."></a><figcaption><span class="display-title">[그림5-1] 경제지표와 성명 문구로 분류한 회의의 교차분포 (훈련 47건, 후속 16건)</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">행은 경제지표로 묶은 집단(M1–M3), 열은 성명 문구로 묶은 집단(T1–T3)입니다. 번호는 각 분류에서 집단이 훈련 기간에 처음 나타난 순서입니다. 예를 들어 왼쪽 M1행과 T2열이 만나는 칸의 5는 두 집단에 모두 속한 회의가 5건이라는 뜻입니다. 두 패널에서 색의 농도는 같은 척도(0–25건)로 회의 수를 나타냅니다. 조정 랜드 지수(adjusted Rand index, \(\mathrm{ARI}\))는 군집별 크기를 고정했을 때 기대되는 우연한 겹침을 감안해 두 분류가 같은 회의쌍을 얼마나 자주 함께 묶는지 나타냅니다. 왼쪽의 2017–2022년 훈련 회의 47건에서 \(\mathrm{ARI}\)는 0.550입니다. 오른쪽은 앞서 정한 중심에 배정한 2023–2024년 회의 16건입니다. 성명 16편이 모두 T3에 속해 이 기간은 사전에 정한 기준에 따라 \(\mathrm{ARI}\)를 계산하지 않았습니다.</span></span><span class="display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</span></figcaption></figure>

훈련 회의 47건을 둘씩 짝지으면 순서를 구별하지 않은 1,081쌍이 생깁니다. 같은 지표 군집에 든 경우는 519쌍, 같은 문구 군집에 든 경우는 426쌍, 두 분류에서 모두 함께 묶인 경우는 352쌍입니다. 회의가 큰 집단에 몰리면 우연히 같은 집단에 들 쌍도 많아집니다. \(\mathrm{ARI}\)는 각 분류의 군집별 크기를 그대로 두었을 때 우연히 기대되는 겹침을 보정합니다 ([Hubert and Arabie, 1985](https://doi.org/10.1007/BF01908075)). 1이면 어느 회의끼리 함께 속하는지가 두 분류에서 완전히 같고 0이면 우연히 기대되는 수준입니다. 부록 A.2의 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-3">[식 3]</a>에 이 네 가지 쌍 수를 대입하면 훈련 기간의 \(\mathrm{ARI}\)는 0.550입니다. 금리 결정 방향이나 회의별 정답은 이 계산에 들어가지 않습니다.

### 5.4 후속 회의 16건과 2022년 성명 중심 사이의 거리 {#fomc-holdout}

훈련기에 정한 분류를 2023년 이후 회의에 그대로 적용한 결과가 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-fig3">[그림5-1]</a>의 오른쪽에 있습니다. 2023년 2–6월 네 회의는 경제지표로 M3에, 이후 열두 회의는 M1에 배정됐습니다. 그러나 성명은 16편 모두 훈련기의 세 문구 중심 가운데 T3에 가장 가까웠습니다. 예컨대 2024년 9월 회의는 경제지표로는 2019년 1월과 같은 M1이지만 2019년 1월의 문구는 T1이었습니다. 문구로는 2022년 7월과 같은 T3이지만 2022년 7월의 지표는 M3였습니다.

T3에 배정된 성명들이 실제로 그 중심에 얼마나 가까웠는지 훈련기와 후속 기간으로 나누어 비교했습니다. T3 중심까지 거리의 중앙값은 T3를 이룬 훈련 성명 일곱 편에서 0.495, 후속 16편에서 0.891이었습니다. 후속 16편 가운데 중심에 가장 가까운 한 편(0.726)조차 훈련 일곱 편 중 가장 먼 한 편(0.680)보다 멀었습니다. 2024년 9월의 거리는 0.970입니다. 훈련 성명 47편 모두에서 각 성명과 자기 군집 중심 사이의 거리를 재면 중앙값은 0.713이었습니다.

이처럼 중심까지의 거리는 성명마다 달라도 후속 성명 16편의 군집 소속은 모두 같았습니다. 이 글에서는 지표와 문구 양쪽에서 둘 이상의 집단이 나타난 기간에만 조정 랜드 지수를 제시하기로 했습니다. 후속 기간은 이 조건을 충족하지 않아 \(\mathrm{ARI}\)를 계산하지 않았습니다.

## 6. 경기 여건의 측정 방식과 성명서 어휘, 훈련 기간에 따른 군집의 변화 {#fomc-sensitivity}

훈련기 어휘로 분류한 후속 성명 16편은 모두 T3에 속했습니다. 성명에서 쓸 표현을 달리 고르거나 경기 여건을 재는 지표를 바꿨을 때에도 같은 회의들이 함께 묶이는지 비교했습니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-robust">[표6-1]</a>에서는 한 번에 한 조건씩 바꾸고 훈련 자료에서 중심을 다시 구했습니다. 군집 수는 기본 분석에서 선택한 세 개(\(K=3\))로 고정하고 최소 네 건에 미달하는 집단이 생겨도 그 크기를 그대로 적었습니다. 그래야 같은 군집 수에서 측정 방식만 바꾼 결과를 비교할 수 있습니다.

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-robust">[표6-1]</a>의 두 \(\mathrm{ARI}\)는 비교 상대가 다릅니다. ‘기본 배정과의 \(\mathrm{ARI}\)’는 지표 또는 성명 한쪽에서 기본 설정과 바뀐 설정이 훈련 회의를 얼마나 비슷하게 묶는지 나타냅니다. 마지막 열은 서로 다른 두 자료를 비교합니다. 지표 설정을 바꾼 행에서는 새 지표 군집을 기본 문구 군집과, 문구 설정을 바꾼 행에서는 새 문구 군집을 기본 지표 군집과 견줬습니다. ‘배정 변경’은 공통 훈련 회의의 소속이 가장 많이 겹치도록 새 군집을 기존 군집과 짝지은 뒤 소속이 달라진 회의를 센 값입니다. 맨 아래 행은 잠재의미분석(latent semantic analysis, LSA)을 적용한 결과입니다. 축의 수를 다섯 개로 미리 정하고 여러 표현이 함께 쓰이는 경향을 훈련 성명에서 분석해 각 축의 방향을 구했습니다. 각 성명의 어휘 가중치 1,532개를 이 다섯 축의 좌표로 요약했습니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표6-1] 경제지표나 성명 분석 방식을 바꿨을 때의 군집 소속과 두 분류의 일치도"><table id="ctf-robust"><caption class="display-title">[표6-1] 경제지표나 성명 분석 방식을 바꿨을 때의 군집 소속과 두 분류의 일치도</caption><thead><tr><th scope="col">바꾼 조건</th><th scope="col">기본 배정과의 \(\mathrm{ARI}\) (훈련)</th><th scope="col">배정 변경 (훈련 47 / 이후 16)</th><th scope="col">지표와 문구 분류 간 \(\mathrm{ARI}\) (훈련)</th></tr></thead><tbody><tr><th scope="row">기본 설정</th><td class="ctf-number">1.000</td><td class="ctf-number">0 / 0</td><td class="ctf-number">0.550</td></tr><tr><th scope="row">지표의 극단값 유지</th><td class="ctf-number">0.690</td><td class="ctf-number">6 / 0</td><td class="ctf-number">0.480</td></tr><tr><th scope="row">실업률을 비농업 고용으로 대체</th><td class="ctf-number">0.645</td><td class="ctf-number">8 / 2</td><td class="ctf-number">0.668</td></tr><tr><th scope="row">두 달 전 지표 사용</th><td class="ctf-number">0.922</td><td class="ctf-number">1 / 1</td><td class="ctf-number">0.520</td></tr><tr><th scope="row">낱말만 사용</th><td class="ctf-number">1.000</td><td class="ctf-number">0 / 0</td><td class="ctf-number">0.550</td></tr><tr><th scope="row">금리 목표 범위를 명시한 문장 제외</th><td class="ctf-number">1.000</td><td class="ctf-number">0 / 0</td><td class="ctf-number">0.550</td></tr><tr><th scope="row">성명별 어휘 가중치를 다섯 성분으로 요약</th><td class="ctf-number">0.488</td><td class="ctf-number">18 / 16</td><td class="ctf-number">0.221</td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">두 분류가 같은 회의쌍을 함께 묶는 정도를 조정 랜드 지수(\(\mathrm{ARI}\))로 측정했습니다. 두 번째 열은 각 행에서 얻은 분류를 같은 자료의 기본 분류와 비교합니다. 첫 행은 지표의 기본 분류끼리 비교했으므로 이 값이 1입니다. 마지막 열은 지표와 문구의 배정을 견준 값입니다. 한쪽 설정을 바꾼 행에서도 다른 쪽은 기본 배정을 썼습니다. 변경 건수는 훈련 회의에서 소속이 가장 많이 겹치도록 군집 번호를 먼저 짝지은 뒤 셌습니다. 마지막 행에서는 성명별 어휘 가중치를 다섯 성분으로 요약한 뒤 회의를 다시 분류했습니다. 그 결과에서도 후속 16건은 한 집단에 모였습니다. 다만 훈련 회의를 기준으로 이 집단은 기본 군집 T2와 짝지어졌습니다. 기본 설정에서는 후속 16건 모두 T3에 속했으므로 16건 전부를 배정 변경으로 셌습니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</p>

### 6.1 생산과 고용을 측정하는 방식에 따른 군집의 변화 {#fomc-sensitivity-macro}

세 지표의 극단값을 그대로 두고 훈련 회의에서 각 지표의 평균과 표준편차를 다시 구하면, 새 지표 군집과 기본 지표 군집의 \(\mathrm{ARI}\)는 0.690이고 기본 문구 군집과의 \(\mathrm{ARI}\)는 0.480입니다. 다른 실험에서는 기본 설정의 극단값 조정을 유지하고 실업률 변화만 비농업 사업체의 급여대장에 집계된 일자리 수(total nonfarm payroll employment)의 석 달간 월평균 로그증가율로 바꿨습니다. 문구 군집과의 \(\mathrm{ARI}\)는 기본값 0.550에서 0.668로 높아졌습니다.

가장 작은 지표 군집에는 극단값을 그대로 둔 경우 훈련 회의 두 건, 급여대장의 일자리 수를 쓴 경우 세 건만 들어갔습니다. 기본 분석에서는 군집당 최소 네 건을 군집 수 선택 조건으로 뒀지만 이 비교에서는 이미 고른 세 군집을 유지하고 작은 집단도 그대로 보고했습니다. 소수의 회의가 따로 묶이면 두 분류의 일치도도 달라질 수 있어 일치도만으로 일자리 수 증가율이 실업률 변화보다 고용 여건을 더 잘 반영한다고 판단하기는 어렵습니다.

같은 경제지표를 쓰더라도 기준월을 회의 직전 달에서 두 달 전으로 바꾸면 더 이른 시기의 경기 여건을 반영합니다. 세 지표의 기준월을 한 달 더 앞당기자 지표 군집이 달라진 회의는 훈련 47건 중 한 건, 후속 16건 중 한 건이었습니다. 문구 군집과의 훈련 \(\mathrm{ARI}\)는 0.520이었습니다. 이 실험에서도 2026년 10월 배포본을 사용했습니다. 위원회가 당시 이용할 수 있었던 수치를 복원하려면 각 회의 때의 통계 판본과 발표 일정이 필요합니다.

### 6.2 금리 결정 문장을 제외한 성명의 분류 {#fomc-sensitivity-text}

문구 집단이 갈라진 데에는 여러 설명이 가능합니다. 낱말 자체가 달라졌을 수도 있고 같은 낱말을 다른 단어와 짝지었거나 금리 결정을 밝힌 문장이 달라졌을 수도 있습니다. 먼저 기본 설정에서 단어쌍만 빼고 낱말로 분류하자 훈련 회의 47건의 소속은 같았습니다. 다음에는 낱말과 단어쌍을 모두 쓰는 기본 설정으로 돌아가 ‘연방기금금리 목표 범위’에 해당하는 *target range for the federal funds rate*가 들어간 문장을 뺐습니다. 훈련 성명에서는 86문장, 이후 성명에서는 24문장을 제외해도 훈련 회의의 분류는 그대로였습니다. 이 표본에서는 해당 문장을 뺀 뒤에도 나머지 문구로 같은 집단을 구분할 수 있었습니다. 금리나 전망을 다른 방식으로 표현한 문장은 남았습니다.

### 6.3 다섯 어휘 축에서 달라진 성명의 분류 {#fomc-sensitivity-lsa}

단어쌍이나 특정 문장을 뺀 두 실험에서는 남은 어휘마다 하나씩 가중치를 유지했습니다. 잠재의미분석에서는 여러 표현이 얼마나 자주 함께 쓰이는지를 몇 개의 축으로 요약합니다. 각 축에서 표현마다 차지하는 비중이 다릅니다. 상편에서 여러 경제지표의 공통 변동을 요약한 주성분분석(principal component analysis)과 마찬가지로 행렬에서 몇 개의 주요 방향을 찾는 특잇값 분해(singular value decomposition)를 씁니다. 여기서는 어휘별 평균을 빼지 않은 훈련 TF–IDF 행렬에서 다섯 축을 구했습니다. 부록 A.3의 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-4">[식 4]</a>에 따라 각 성명의 1,532개 가중치를 다섯 좌표로 옮긴 뒤 벡터의 길이를 다시 1로 맞췄습니다.

둘째 축에는 정책 언어가 시기에 따라 달라진 흔적이 남았습니다. 2018년 9월 성명은 위원회의 대칭적 물가 목표를 설명하며 *symmetric*를 썼습니다 ([FOMC, 2018년 9월 26일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20180926a.htm)). 2021년 1월 성명은 가계와 기업으로 가는 신용의 흐름을 *flow of credit*이라고 표현했습니다 ([FOMC, 2021년 1월 27일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20210127a.htm)). 불용어 *of*를 빼고 남은 *flow credit*과 *symmetric*는 둘째 축에서 반대 방향에 놓입니다. 실제로 길이를 조정하기 전 둘째 좌표가 가장 작은 훈련 성명은 2018년 9월, 가장 큰 성명은 2021년 1월이었습니다. 축의 부호를 뒤집어도 두 성명 사이의 거리는 같습니다.

다섯 좌표에 시기별 표현의 차이가 남아 있어도 성명이 전과 같이 묶이지는 않았습니다. 훈련 47건 중 18건의 소속이 바뀌어 기본 문구 군집과의 \(\mathrm{ARI}\)는 0.488이었고 지표 군집과의 \(\mathrm{ARI}\)는 0.550에서 0.221로 낮아졌습니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-robust">[표6-1]</a>에서 후속 16건이 모두 ‘변경’인 것은 새 분류에서도 이들이 한 집단에 모였으나 그 집단이 훈련 회의를 기준으로 기본 T2와 짝지어졌기 때문입니다. 기본 분류에서는 같은 16편이 T3에 속했습니다. 여기서 T2는 새 집단과 짝지은 기본 집단의 번호입니다. 이 대응만으로 후속 성명에도 신용 지원 방침이 담겼다고 판단하기는 어렵습니다.

금리 목표 범위를 명시한 문장을 제외했을 때보다 어휘 전체를 다섯 축에 요약했을 때 이 표본의 배정이 더 많이 달라졌습니다. 문서를 소수의 좌표로 나타내는 문서 임베딩(embedding) 연구에서는 어떤 조건에서 본래 문서의 주제 구성이 그 좌표에도 남는지 분석합니다 ([Freyaldenhoven, 2026](https://arxiv.org/abs/2608.31059)).

### 6.4 훈련에서 제외한 연도에 따른 군집의 안정성 {#fomc-sensitivity-years}

어휘의 좌표뿐 아니라 훈련 기간에 어떤 국면이 포함됐는지도 분류에 영향을 줄 수 있습니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-years">[표6-2]</a>에서는 훈련 기간 여섯 해 중 한 해씩 제외하고 남은 회의만으로 지표의 척도와 성명 어휘 및 IDF를 다시 정한 뒤 각 자료에서 세 군집을 새로 구했습니다. 2020년을 제외하면 40건, 다른 해를 제외하면 39건이 남습니다. 각 행의 \(\mathrm{ARI}\)는 남은 회의에 대해서만 계산했습니다. 같은 회의들의 기존 소속과 한 해를 빼고 다시 구한 소속을 비교한 값입니다. 2017–2020년 중 어느 한 해를 빼도 남은 회의들의 문구 군집은 기본 배정과 같았습니다. 2021년을 빼면 문구 \(\mathrm{ARI}\)는 0.436, 2022년을 빼면 0.592였습니다. 신용 지원을 강조하던 성명에서 전쟁과 물가 위험을 다룬 성명으로 넘어가던 시기를 빼자 남은 성명끼리도 다르게 묶였습니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표6-2] 훈련에서 한 해를 제외한 뒤 남은 회의들의 군집 소속"><table id="ctf-years"><caption class="display-title">[표6-2] 훈련에서 한 해를 제외한 뒤 남은 회의들의 군집 소속</caption><thead><tr><th scope="col">제외한 해</th><th scope="col">공통 훈련 회의 (건)</th><th scope="col">지표 \(\mathrm{ARI}\) (기본 배정과 비교)</th><th scope="col">문구 \(\mathrm{ARI}\) (기본 배정과 비교)</th><th scope="col">배정 변경 (지표 / 문구)</th></tr></thead><tbody><tr><th scope="row">2017</th><td class="ctf-number">39</td><td class="ctf-number">0.636</td><td class="ctf-number">1.000</td><td class="ctf-number">7 / 0</td></tr><tr><th scope="row">2018</th><td class="ctf-number">39</td><td class="ctf-number">0.636</td><td class="ctf-number">1.000</td><td class="ctf-number">7 / 0</td></tr><tr><th scope="row">2019</th><td class="ctf-number">39</td><td class="ctf-number">0.542</td><td class="ctf-number">1.000</td><td class="ctf-number">8 / 0</td></tr><tr><th scope="row">2020</th><td class="ctf-number">40</td><td class="ctf-number">0.483</td><td class="ctf-number">1.000</td><td class="ctf-number">11 / 0</td></tr><tr><th scope="row">2021</th><td class="ctf-number">39</td><td class="ctf-number">0.591</td><td class="ctf-number">0.436</td><td class="ctf-number">6 / 18</td></tr><tr><th scope="row">2022</th><td class="ctf-number">39</td><td class="ctf-number">0.456</td><td class="ctf-number">0.592</td><td class="ctf-number">7 / 11</td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">해당 연도를 제외하고 남은 회의에 대해, 그해를 포함해 분류했을 때와 제외하고 다시 분류했을 때의 소속을 비교했습니다. 2020년을 빼면 40건(780쌍), 다른 해를 빼면 39건(741쌍)이 남습니다. 변경 건수는 공통 훈련 회의의 소속이 최대한 겹치도록 군집 번호를 맞춘 뒤 셌습니다. 어느 실험에서나 군집 수는 세 개입니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</p>

지표 군집도 제외한 해에 따라 기본 배정과의 \(\mathrm{ARI}\)가 0.456–0.636이었습니다. 여섯 차례 중 다섯 번은 네 건 미만의 지표 군집이 생겼습니다. 한 해를 빼는 실험에서는 훈련 자료 자체가 달라집니다. 같은 자료에서도 계산의 출발점에 따라 다른 군집이 생기는지 확인하기 위해 이번에는 훈련 회의 47건을 모두 두고 초기 중심을 고르는 난수만 두 차례 바꿨습니다. 두 차례 모두 지표와 성명의 배정과 거리 제곱합이 그대로였습니다. 여기서는 난수 설정을 두 차례 바꿨을 때보다 훈련 기간에서 어느 연도를 빼느냐에 따라 분류가 더 크게 달라졌습니다.

## 7. 성명 문구로 읽을 수 있는 정책 정보 {#fomc-policy-interpretation}

### 7.1 성명에 나타난 금리 결정과 보유자산 및 신용 공급 방침 {#fomc-policy-language}

군집을 정하는 지표나 훈련 기간에 따라 배정은 달라졌습니다. 어떤 방침을 두 회의에서 공통으로 유지했는지는 각 성명에서 위원회가 밝힌 내용을 대조해 확인했습니다. 2022년 7월과 2024년 9월에 위원회는 금리를 반대 방향으로 조정하면서도 보유자산을 계속 줄이겠다고 밝혔습니다. 위험에 대한 평가는 달랐습니다. 2022년 7월에는 인플레이션 우려를 강조했고 2024년 9월에는 고용과 물가 목표를 둘러싼 위험이 대체로 균형을 이뤘다고 밝혔습니다 ([FOMC, 2022년 7월 27일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220727a.htm), [FOMC, 2024년 9월 18일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20240918a.htm)). [4.1절](/post/analysis_cluster_text_fomc/#fomc-pandemic-case)의 2020년 4월과 6월 성명도 경제활동을 지원한다는 방침을 공유했습니다. 그사이 가계와 기업에 신용이 원활히 공급되지 않는다는 4월의 우려는 6월에 금융 여건이 나아졌다는 판단으로 바뀌었습니다.

성명 전체에 반복되는 표현을 비교하면 두 회의가 공통으로 다룬 정책 사안을 찾을 수 있습니다. 금리 조정 방향을 알고 싶을 때에는 위원회가 결정을 밝힌 문장이 직접적인 근거입니다. 대규모 언어모형(large language model, LLM)으로 보유자산 감축 여부를 판독할 경우에도 어떤 방침을 감축으로 셀지 기준이 필요합니다. 사람이 그 기준으로 검증용 성명을 따로 읽고 그 결과를 모형의 판독과 비교할 수 있습니다. 인공지능(AI)이 만든 변수를 다룬 연구는 명시적인 측정 기준을 정하고 별도 자료로 검증하는 절차가 그 변수를 이용한 후속 분석의 추론에 어떤 역할을 하는지 설명합니다 ([Dell and Rambachan, 2026](https://arxiv.org/abs/2608.23524), [주영민, 2026, 5.2절](/post/recent-research-econometrics/#ko-s5-2)).

한국은행의 연구에서도 측정 대상이 달라지면 분석할 문서와 그 안에서 골라 읽을 내용도 달라집니다. 경기 전반을 예측하는 연구에서는 여러 부문의 동향을 담은 경제 뉴스로 부문별 지표를 만들었습니다 ([서범석, 2022](https://www.bok.or.kr/portal/bbs/P0002353/view.do?menuNo=200433&nttId=10070554)). 개별 산업의 업황을 살핀 연구에서는 기업을 평가하는 증권사 애널리스트 리포트를 이용했습니다 ([서범석, 2023](https://www.bok.or.kr/portal/bbs/P0002353/view.do?menuNo=200433&nttId=10075584)). 뉴스심리지수 개편 연구는 한국어 언어모형으로 국내 경제와 관련된 기사를 먼저 가려낸 뒤 그 논조를 측정했습니다 ([김소정, 최병재, 정경연, 2026](https://www.bok.or.kr/portal/bbs/P0002353/view.do?menuNo=200433&nttId=11064365)). FOMC 사례에서 보유자산 감축 여부를 판별할 근거는 위원회가 발표한 성명입니다. 2022년 7월과 2024년 9월에 무엇이 같았는지는 각 성명에서 어떤 증권의 보유액을 계속 줄이겠다고 했는지 대조해 확인했습니다.

### 7.2 회의의 분류와 정책효과의 식별 {#fomc-policy-effects}

회의를 묶는 세 지표 중 하나가 물가 상승률이었습니다. 고물가 집단(M3)에 물가 상승률이 높은 회의가 모인 데에는 이 분류 기준도 작용했습니다. 이 회의들의 금리 결정이 이후 물가에 미친 효과를 추정하려면 같은 경기 여건에서 금리를 다르게 정했을 때의 결과와 비교할 근거가 필요합니다 ([송하윤, 2026, 「예측과 인과 사이」](/post/analysis_prediction_vs_causation/)). 연재 4편에서는 미국의 직장 퇴직저축제도인 401(k)의 가입 자격을 처치(treatment), 즉 효과를 추정할 대상으로 정했습니다. 관측된 가구 특성이 비슷하면 가입 자격이 사실상 무작위로 주어졌다고 볼 수 있다는 가정 아래 순금융자산에 미친 효과를 추정했습니다 ([송하윤, 2026, 401(k) 분석](/post/analysis_dml_401k/)). 정책효과를 먼저 추정한 뒤 크기가 비슷한 효과끼리 묶는 방법은 [부록 A.5](/post/analysis_cluster_text_fomc/#fomc-group-inference)에서 다룹니다.

## 8. 결론 {#fomc-conclusion}

2017–2024년 FOMC 정례회의 63건을 하나씩 2017–2022년에 열린 다른 회의들과 비교했습니다. 경기지표가 가장 비슷한 회의와 성명 문구가 가장 비슷한 회의가 일치한 경우는 2017–2022년 47건 중 10건, 2023–2024년 16건 중 2건이었습니다.

여러 회의를 함께 묶으면 경기 여건과 정책 설명이 어느 시기에 비슷했고 어느 시기에 달랐는지 알 수 있습니다. 팬데믹 이전 회의 25건은 경제지표와 성명 문구 어느 쪽을 기준으로 묶어도 한 집단에 모였습니다. 2021년 6월부터 2022년 1월까지 열린 여섯 회의는 경제지표로는 이미 고물가 집단에 속했습니다. 여섯 성명은 모두 가계와 기업에 대한 신용 공급을 뒷받침한다는 방침을 언급했습니다. 지표에서 높은 물가 상승률이 관측된 뒤에도 위원회는 신용 지원 정책을 계속 설명했습니다 ([FOMC, 2021년 6월 16일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20210616a.htm), [FOMC, 2022년 1월 26일](https://www.federalreserve.gov/newsevents/pressreleases/monetary20220126a.htm)).

앞선 기간의 기준을 적용하면 2023–2024년 회의 16건은 경제지표로는 두 집단으로 나뉘었습니다. 성명 16편은 모두 같은 문구 집단의 중심에 가장 가까웠습니다. 다만 이 16편은 앞선 기간에 그 집단을 이룬 어느 성명보다도 중심에서 멀었습니다. 같은 문구 집단에 속했다는 사실만으로 위원회의 경기 판단까지 같았다고 단정하기는 어렵습니다. 금리 결정이 달라진 뒤에도 이어진 방침과 그사이 달라진 경기 판단은 성명 원문을 대조해 확인할 수 있습니다. 2022년 7월 위원회는 물가 상승을 우려했습니다. 보유자산 감축 방침을 이어간 2024년 9월에는 고용과 물가 목표를 둘러싼 위험이 대체로 균형을 이뤘다고 판단했습니다.

---

<details class="ctf-appendix">
<summary>

## 부록 A. 군집의 추정과 비교 {#fomc-method-appendix}

</summary>

### A.1 군집 수와 초기 중심의 선택 {#fomc-k-selection}

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-k">[표A-1]</a>에서 \(K\)는 훈련 회의 47건을 몇 군집으로 나눴는지를 나타냅니다. 같은 수의 군집이라도 계산을 어느 중심에서 시작하느냐에 따라 마지막 배정과 거리 제곱합이 달라질 수 있습니다. 같은 \(K\)에서 초기 중심을 50가지로 달리해 계산한 뒤 거리 제곱합이 가장 작은 결과를 골랐습니다. 표의 반복 횟수는 선택한 출발점에서 최종 배정을 얻기까지 중심을 몇 차례 갱신했는지를 나타냅니다. 군집 수가 다른 후보끼리는 각 군집 내부의 거리와 이웃 군집까지의 거리를 비교하는 실루엣 점수를 썼습니다.

한 회의에서 자기 군집의 나머지 회의까지 평균 거리를 \(a\)라고 합니다. 다른 군집에 대해서도 군집별 평균 거리를 따로 구한 뒤 이 중 가장 작은 값을 \(b\)로 둡니다. 회의별 실루엣은 \((b-a)/\max(a,b)\)이며 \(a\)가 \(b\)보다 작을 때 양수입니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-k">[표A-1]</a>의 점수는 훈련 회의 47건의 실루엣을 평균한 값입니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표A-1] 훈련 회의 47건에서 군집 수에 따른 적합도와 선택 결과"><table id="ctf-k"><caption class="display-title">[표A-1] 훈련 회의 47건에서 군집 수에 따른 적합도와 선택 결과</caption><thead><tr><th scope="col">분류 자료와 군집 수 \(K\)</th><th scope="col">군집별 크기 (건)</th><th scope="col">평균 실루엣</th><th scope="col">중심까지 거리의 제곱합</th><th scope="col">선택한 해가 수렴하기까지의 반복 횟수</th><th scope="col">판정</th></tr></thead><tbody><tr><th scope="row">지표 (\(K=2\))</th><td>29, 18</td><td class="ctf-number">0.387</td><td class="ctf-number">94.59</td><td class="ctf-number">3</td><td>후보</td></tr><tr><th scope="row">지표 (\(K=3\))</th><td>30, 4, 13</td><td class="ctf-number">0.489</td><td class="ctf-number">60.32</td><td class="ctf-number">2</td><td>선택</td></tr><tr><th scope="row">지표 (\(K=4\))</th><td>27, 3, 4, 13</td><td class="ctf-number">0.566</td><td class="ctf-number">32.81</td><td class="ctf-number">2</td><td>최소 4건 미달</td></tr><tr><th scope="row">지표 (\(K=5\))</th><td>17, 12, 3, 4, 11</td><td class="ctf-number">0.497</td><td class="ctf-number">22.23</td><td class="ctf-number">5</td><td>최소 4건 미달</td></tr><tr><th scope="row">문구 (\(K=2\))</th><td>25, 22</td><td class="ctf-number">0.215</td><td class="ctf-number">26.26</td><td class="ctf-number">2</td><td>후보</td></tr><tr><th scope="row">문구 (\(K=3\))</th><td>25, 15, 7</td><td class="ctf-number">0.263</td><td class="ctf-number">21.88</td><td class="ctf-number">2</td><td>선택</td></tr><tr><th scope="row">문구 (\(K=4\))</th><td>11, 14, 15, 7</td><td class="ctf-number">0.266</td><td class="ctf-number">18.21</td><td class="ctf-number">3</td><td>후보</td></tr><tr><th scope="row">문구 (\(K=5\))</th><td>11, 14, 3, 12, 7</td><td class="ctf-number">0.296</td><td class="ctf-number">15.84</td><td class="ctf-number">2</td><td>최소 4건 미달</td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">군집별 크기는 각 군집에 속한 첫 회의가 열린 순서로 적었습니다. 평균 실루엣은 회의마다 같은 군집의 다른 회의들까지의 평균 거리와 가장 가까운 다른 군집까지의 평균 거리를 비교한 값의 평균입니다. 값이 클수록 소속 군집과 이웃 군집이 뚜렷이 구분됩니다. 거리 제곱합은 각 훈련 회의에서 소속 집단 중심까지의 거리를 제곱해 더한 값입니다. 초기 중심을 50번 다르게 잡아 이 합이 가장 작은 해를 선택했습니다. 표의 반복 횟수는 그 해를 구할 때 중심을 몇 번 갱신했는지 나타냅니다. 지표와 문구는 단위와 차원이 달라 두 자료의 거리 제곱합을 직접 견주기 어렵습니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</p>

지표와 문구 각각에서 \(K=2,3,4,5\)를 검토했습니다. 각 \(K\)에서는 이미 고른 중심에서 먼 회의일수록 다음 중심으로 뽑힐 확률이 높아지는 k-means++ 방식으로 초기 중심을 50차례 달리 정했습니다. 각 출발점에서 회의를 가장 가까운 중심에 배정하고 집단 평균으로 중심을 갱신하는 로이드 알고리즘(Lloyd’s algorithm)을 적용했습니다. 50차례의 결과 가운데 거리 제곱합이 가장 작은 배정을 해당 \(K\)의 결과로 삼았습니다. 최대 반복 횟수는 300회, 수렴 허용오차는 \(10^{-4}\)입니다. 여덟 후보 모두 반복 한도 이내에 수렴했습니다. 평균 실루엣이 양수이고 가장 작은 군집이 네 건 이상인 후보가 하나도 없을 때는 개별 회의 간 거리만 비교하기로 했습니다. 지표와 문구 모두에서 조건을 충족하는 후보가 있어 군집별 분석을 수행했습니다.

### A.2 회의쌍으로 계산한 군집 일치도 {#fomc-pair-agreement}

군집 수를 정한 뒤 두 분류의 결과를 비교할 때에는 어느 쌍이 같은 집단에 들었는지를 셉니다. 전체 회의쌍 수를 \(P\), 같은 지표 군집에 든 쌍 수를 \(A\), 같은 문구 군집에 든 쌍 수를 \(B\), 두 분류 모두에서 같은 군집에 든 쌍 수를 \(J\)로 둡니다. 각 분류의 집단별 크기를 유지하면서 회의들의 소속을 무작위로 대응시키면 우연히 겹칠 쌍 수의 기댓값은 \(AB/P\)입니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-3">[식 3]</a>의 분자는 두 분류에서 함께 묶인 쌍의 실제 수에서 이 기댓값을 뺀 값입니다. 분모는 각 분류에서 따로 센 쌍 수 \(A\)와 \(B\)의 평균에서 같은 기댓값을 뺀 값입니다.

<div class="numbered-equation" id="eq-3">

<div class="equation-body">

$$
\mathrm{ARI}=\frac{J-AB/P}{(A+B)/2-AB/P}
=\frac{352-519\times426/1081}{(519+426)/2-519\times426/1081}.
$$

</div>

<div class="equation-number">[식 3]</div>

</div>

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-3">[식 3]</a>으로 계산한 훈련 회의의 \(\mathrm{ARI}\)는 0.550입니다. 어느 쌍이 같은 집단에 속하는지로 계산하므로 군집 번호를 바꿔도 값이 같습니다. 우연히 기대되는 수준보다 겹침이 적으면 음수도 가능합니다. 이 글에서는 두 분류에 공통인 회의가 둘 미만이거나 어느 한쪽에서 한 군집만 나타나면 \(\mathrm{ARI}\)를 계산하지 않기로 했습니다. 후속 16건의 성명은 전부 T3여서 두 번째 경우에 해당합니다.

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-robust">[표6-1]</a>과 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-years">[표6-2]</a>의 ‘배정 변경’은 개별 회의의 소속이 달라진 횟수입니다. 공통 훈련 회의의 소속이 가장 많이 겹치도록 새 군집과 기본 군집을 하나씩 짝지었습니다. 그 대응을 적용한 뒤에도 소속이 달라진 회의만 변경 건수에 넣었습니다.

### A.3 성명서 어휘의 선정과 다섯 좌표 {#fomc-text-coordinates}

문구 군집은 처음에 어떤 표현을 어휘로 남겼는지에 따라 해석 범위가 달라집니다. 부정이나 전망을 나타내는 *not*, *no*, *may*, *will*은 미리 제외하는 불용어 목록에 넣지 않았습니다. 그 뒤 빈도 조건을 적용하자 *not*은 훈련 성명 두 편에 나와 어휘에 남았습니다. 소문자로 바꾼 뒤 *may*가 남은 성명은 열두 편입니다. 원문에서 조동사로 쓰인 경우가 네 편, 5월을 뜻하는 *May*로 쓰인 경우가 여덟 편이었습니다. 같은 철자가 서로 다른 뜻을 가질 때에는 가중치만으로 어느 뜻이었는지 구분하기 어렵습니다.

한 번도 나오지 않은 *no*는 최소 빈도에 미달했고 47편 모두에 나온 *will*은 최대 빈도를 넘어 단독 낱말 목록에서 빠졌습니다. 다만 *will continue*처럼 *will*을 포함한 단어쌍은 39개가 남았습니다. 후속 16편은 모두 이렇게 정한 훈련 어휘를 하나 이상 포함해 유사도와 군집을 계산할 수 있었습니다.

기본 분석은 낱말과 단어쌍마다 가중치를 하나씩 유지합니다. 다섯 좌표로 줄인 LSA 실험에서는 한 좌표에 여러 표현이 서로 다른 비중으로 들어갑니다. 훈련 성명 47편을 행, 어휘 1,532개를 열로 놓은 TF–IDF 행렬을 \(X\)라고 합니다. 특잇값 분해에서 각 방향이 행렬의 전체 제곱합에 기여하는 몫은 그 방향의 특잇값이 클수록 큽니다. 특잇값이 큰 순서대로 각 방향에 대응하는 오른쪽 특이벡터 다섯 개를 고릅니다. 하나의 벡터에는 그 방향을 만드는 어휘별 비중이 담깁니다. 이 벡터들을 열로 모은 행렬이 \(V_5\)입니다. 성명 한 편의 가중치를 담은 행벡터 \(x\)를 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-4">[식 4]</a>와 같이 다섯 방향에 투영하고, 얻어진 벡터의 길이를 1로 맞춥니다.

<div class="numbered-equation" id="eq-4">

<div class="equation-body">

$$
z=xV_5,\qquad \widetilde z=\frac{z}{\lVert z\rVert_2}\quad(\lVert z\rVert_2>0).
$$

</div>

<div class="equation-number">[식 4]</div>

</div>

<a class="display-ref" href="/post/analysis_cluster_text_fomc/#eq-4">[식 4]</a>에서 \(z\)의 다섯 좌표는 각 성명의 어휘 가중치를 다섯 방향으로 요약한 값입니다. 길이를 1로 맞출 때에는 좌표를 각각 제곱해 더한 뒤 그 제곱근으로 좌표 하나하나를 나눕니다. 63편 모두 \(z\)의 길이가 0보다 컸습니다. 2023–2024년 성명도 훈련기에 정한 다섯 축에 투영했으며 k-평균에는 길이를 조정한 좌표를 썼습니다.

성명 한 편에는 소속 집단 하나가 붙습니다. 예컨대 한 성명에 물가 위험과 보유자산 감축이 어느 정도씩 섞였는지는 그 배정으로 구할 수 없습니다. 문서마다 여러 주제의 비중을 추정하는 잠재 디리클레 할당(latent Dirichlet allocation, LDA)은 이처럼 관심 대상이 주제의 혼합일 때 쓰는 방법입니다 ([Blei, Ng and Jordan, 2003](https://www.jmlr.org/papers/v3/blei03a.html), [송하윤, 2023](/post/ml_category/)).

### A.4 인접 정례회의를 제외한 비교 {#fomc-nonadjacent-cases}

문구의 수치화 방식을 유지해도 어느 회의를 비교 상대로 허용하는지에 따라 최근접 이웃은 달라집니다. <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-nonadj">[표A-2]</a>는 <a class="display-ref" href="/post/analysis_cluster_text_fomc/#ctf-neighbors">[표4-1]</a>과 같은 척도를 쓰면서 자기 자신과 바로 앞뒤의 정례회의를 후보에서 뺀 결과입니다. 2020년 4월의 앞 정례회의는 1월이고 다음은 6월입니다. 3월의 긴급회의는 처음부터 표본에 들지 않았습니다. 훈련 회의 47건에서 기준이 되는 4월 회의와 그 앞뒤 두 회의를 빼면 44건이 남습니다. 이 가운데 두 기준 모두에서 6월 10일 대신 7월 29일이 가장 비슷합니다. 지표 거리는 0.003으로 같지만 문구 유사도는 0.949에서 0.850으로 낮아집니다. 2022년 6월에도 지표는 3월이 가장 가깝지만 문구는 9월 성명과 가장 비슷해집니다. 2024년 9월 바로 전후 회의는 원래 훈련 기간 밖에 있었으므로 후보 47건과 두 비교 상대가 모두 그대로입니다. 두 표에서 달리 정한 조건은 비교 후보의 범위입니다. 같은 문구가 이어진 배경은 각 성명이 밝힌 내용을 대조해 해석했습니다.

<div class="ctf-table" tabindex="0" role="region" aria-label="[표A-2] 바로 앞뒤의 정례회의를 제외했을 때 가장 비슷한 훈련 회의"><table id="ctf-nonadj"><caption class="display-title">[표A-2] 바로 앞뒤의 정례회의를 제외했을 때 가장 비슷한 훈련 회의</caption><thead><tr><th scope="col">사례 발표일</th><th scope="col">지표가 가장 비슷한 회의</th><th scope="col">지표 거리 ↓</th><th scope="col">문구가 가장 비슷한 회의</th><th scope="col">코사인 유사도 ↑</th></tr></thead><tbody><tr><th scope="row"><span class="ctf-date">2020-04-29</span></th><td><span class="ctf-date">2020-07-29</span></td><td class="ctf-number">0.003</td><td><span class="ctf-date">2020-07-29</span></td><td class="ctf-number">0.850</td></tr><tr><th scope="row"><span class="ctf-date">2022-06-15</span></th><td><span class="ctf-date">2022-03-16</span></td><td class="ctf-number">0.481</td><td><span class="ctf-date">2022-09-21</span></td><td class="ctf-number">0.759</td></tr><tr><th scope="row"><span class="ctf-date">2024-09-18</span></th><td><span class="ctf-date">2019-01-30</span></td><td class="ctf-number">0.478</td><td><span class="ctf-date">2022-07-27</span></td><td class="ctf-number">0.457</td></tr></tbody></table></div>

<p class="ctf-note display-note"><span class="note-label">주:</span> <span class="note-text">세 지표의 극단값을 조정하고 단위를 맞춘 뒤, 두 회의 사이의 지표별 차이를 제곱해 더하고 제곱근을 취했습니다. 이 거리(↓)가 가장 짧은 회의를 골랐습니다. 성명별로 표현의 출현 횟수를 세고 훈련 성명에서 정한 어휘와 역문서빈도(IDF)를 적용해 가중치를 구했습니다. 코사인 유사도(↑)가 가장 높은 회의를 성명 문구가 가장 비슷한 회의로 골랐습니다. 동률이면 이른 날짜를 적었습니다. 훈련 회의에서 사례 회의 자신과 바로 앞뒤의 정례회의를 빼면 세 사례의 후보는 차례로 44건, 44건, 47건입니다.</span></p>

<p class="ctf-note display-source">출처: 저자 계산 및 정리 (<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv">세인트루이스 연방준비은행, FRED-MD 2026년 10월 배포본</a>, <a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm">미국 연방준비제도, FOMC 정례회의 성명서</a>).</p>

### A.5 군집 소속과 집단별 정책효과의 추정 {#fomc-group-inference}

7.2절에서 설명한 정책효과를 집단별로 요약하려면 효과의 크기부터 비교할 수 있어야 합니다. 금리 결정과 같은 처치와 그 결과를 정하고 어떤 조건에서 효과를 식별할 수 있는지 밝혀야 합니다. 관측된 특성이 같은 대상들에서 두 처치 조건이 가져올 결과의 차이를 평균한 값이 조건부 평균처치효과(conditional average treatment effect, CATE)입니다. 특성별로 이미 추정한 이 효과들을 가중 k-평균으로 묶는 방법이 있습니다 ([Montiel Olea 외, 2026](https://arxiv.org/abs/2606.15002)). 이 방법은 추정한 정책효과가 비슷한 대상들을 한 집단에 모읍니다. 본문에서는 회의 직전의 경기 여건이 비슷하거나 성명의 어휘 구성이 비슷한 회의들을 함께 묶었습니다.

같은 개체를 여러 시점에 걸쳐 관측한 패널자료에서는 또 다른 방식으로 집단을 찾습니다. 관측된 설명변수로 포착되지 않은 변화가 같은 집단 안에서 공통된 시간 경로를 따른다고 두고 집단별 시간 효과와 각 개체의 소속을 함께 추정할 수 있습니다 ([Bonhomme and Manresa, 2015](https://doi.org/10.3982/ECTA11319)). 이 방법에서 집단을 구별하는 기준은 개체들이 공유하는 시간 경로입니다.

경제학에서 ‘군집’이라는 말은 이미 알려진 집단에도 씁니다. 가령 자료에 근로자의 직업이 기록돼 있으면 직업별로 집단을 구분할 수 있습니다. 같은 직업에 속한 근로자들의 오차는 서로 연관될 수 있습니다. 직업 단위 군집 표준오차(clustered standard errors)는 이 의존성을 고려해 추정치의 불확실성을 계산합니다 ([주영민, 2026, 직업별 고용 분석](/post/ai-adoption-korea/)). 학교나 사업장별로 처치를 배정하는 군집 무작위화(cluster randomization)에서도 집단은 배정 전에 주어집니다. 금융시장의 변동성 군집(volatility clustering)은 어느 집단에 속하는지를 추정하는 절차와도 다릅니다. 가격 변동이 큰 시점이 잇따르는 현상을 가리키는 말입니다.

</details>

<details class="ctf-appendix">
<summary>

## 부록 B. 원자료와 회의 간 거리 {#fomc-replication}

</summary>

### B.1 경제지표의 출처와 변환 {#fomc-source-data}

회의 날짜와 성명은 미국 연방준비제도가 공개한 회의 기록을 따랐습니다. 경제지표는 세인트루이스 연방준비은행이 2026년 10월에 배포한 FRED-MD에서 가져왔습니다 ([FOMC 회의 일정과 성명](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm), [FRED-MD 2026년 10월 배포본](https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/monthly/2026-10-md.csv)).

기본 분석에서는 석 달간 실업률 변화로 고용 여건을 측정했고 대체 실험에서는 같은 기간 비농업 부문 일자리 수의 월평균 증가율을 썼습니다. 두 분석의 거리 계산에 필요한 원계열은 모두 네 개입니다. 기준월을 \(m\)으로 두고 월별 원자료에서 산업생산지수 또는 비농업 일자리 수를 \(x\), 실업률을 \(u\), PCE 물가지수를 \(p\)로 표시합니다. 세인트루이스 연방준비은행의 통계 데이터베이스 FRED에서 각 원계열의 정의와 원수준을 확인할 수 있습니다 ([산업생산 INDPRO](https://fred.stlouisfed.org/series/INDPRO), [비농업 고용 PAYEMS](https://fred.stlouisfed.org/series/PAYEMS), [실업률 UNRATE](https://fred.stlouisfed.org/series/UNRATE), [PCE 물가지수 PCEPI](https://fred.stlouisfed.org/series/PCEPI)). 산업생산과 비농업 일자리 수에는 \(100\log(x_m/x_{m-3})/3\), 실업률에는 \(u_m-u_{m-3}\), PCE 물가에는 \(100\log(p_m/p_{m-12})\)를 적용했습니다. 기본 설정의 기준월은 회의 직전 달, 시차 실험의 기준월은 두 달 전입니다.

후속 회의의 지표 거리도 훈련 회의에서 정한 척도로 계산했습니다. 지표별 경계값은 각 실험의 훈련 회의로 정했습니다. 기본 분석에서는 경계를 벗어난 관측값을 조정한 뒤 평균과 표준편차를 구했고 극단값을 유지한 실험에서는 원래 값으로 구했습니다. 표준편차는 편차제곱합을 훈련 회의 수로 나눈 값의 제곱근입니다. 성명의 어휘와 IDF는 훈련 기간에 정했습니다. 각 표현의 등장 횟수를 나타내는 TF와 가중치 벡터의 길이는 훈련기와 후속 기간 모두 성명마다 따로 계산했습니다. 두 자료의 군집 중심은 각각 훈련 회의만으로 추정했습니다.

### B.2 회의 간 거리와 물가 차이의 비중 {#fomc-distance-contribution}

63건의 회의를 두 건씩 비교했습니다. 경제지표로는 거리를, 성명 문구로는 코사인 유사도를 구해 각각 \(63\times63\) 행렬로 나타냈습니다. 두 행렬에서 행과 열은 같은 순서의 회의에 대응합니다. 각 행에서 가장 비슷한 회의를 고를 때에는 2017–2022년 정례회의만 후보로 두었습니다. 해당 행의 회의가 그 기간에 열렸다면 그 회의 자체는 후보에서 제외했습니다.

2024년 9월과 2022년 7월의 경기 여건을 비교한 [4.3절](/post/analysis_cluster_text_fomc/#fomc-rate-cut-case)에서는 물가 차이가 특히 컸습니다. 훈련 회의에서 정한 범위를 벗어난 값은 먼저 가까운 경계값으로 조정했습니다. 그런 뒤 지표마다 두 회의의 차이를 해당 지표의 훈련 표준편차로 나눠 제곱했습니다. 산업생산, 실업률, 물가에서 구한 세 제곱값의 합은 5.339였습니다. 그중 물가 차이의 제곱값은 4.638로, 두 회의 간 거리 제곱의 86.9%를 차지했습니다.

</details>

<details class="ctf-appendix">
<summary>

## 부록 C. 참고문헌과 관련 글 {#fomc-references}

</summary>

### C.1 연구 문헌 {#fomc-research-literature}

- 김소정, 최병재, 정경연 (2026). 「언어모형을 활용한 新뉴스심리지수」. 한국은행, *BOK 이슈노트*. ([원문](https://www.bok.or.kr/portal/bbs/P0002353/view.do?menuNo=200433&nttId=11064365))
- 서범석 (2022). 「뉴스 텍스트를 이용한 경기 예측: 경제 부문별 텍스트 지표의 작성과 활용」. 한국은행, *BOK 이슈노트*. ([원문](https://www.bok.or.kr/portal/bbs/P0002353/view.do?menuNo=200433&nttId=10070554))
- 서범석 (2023). 「AI 알고리즘을 이용한 산업모니터링: 증권사 리포트 텍스트 분석」. 한국은행, *BOK 이슈노트*. ([원문](https://www.bok.or.kr/portal/bbs/P0002353/view.do?menuNo=200433&nttId=10075584))
- Acosta, M. and E. E. Meade (2015). Hanging on Every Word: Semantic Analysis of the FOMC’s Postmeeting Statement. *FEDS Notes*, Board of Governors of the Federal Reserve System. ([원문](https://www.federalreserve.gov/econresdata/notes/feds-notes/2015/semantic-analysis-of-the-FOMCs-postmeeting-statement-20150930.html))
- Blei, D. M., A. Y. Ng and M. I. Jordan (2003). Latent Dirichlet Allocation. *Journal of Machine Learning Research*, 3, 993–1022. ([원문](https://www.jmlr.org/papers/v3/blei03a.html))
- Bonhomme, S. and E. Manresa (2015). Grouped Patterns of Heterogeneity in Panel Data. *Econometrica*, 83(3), 1147–1184. ([원문](https://doi.org/10.3982/ECTA11319))
- Dell, M. and A. Rambachan (2026). The Measurement Revolution? Credible Measurement and Inference in the Age of AI. ([저자 원고](https://arxiv.org/abs/2608.23524))
- Freyaldenhoven, S. (2026). When Can We Work in Embedding Space? What Text Embeddings Preserve. ([저자 원고](https://arxiv.org/abs/2608.31059))
- Gentzkow, M., B. Kelly and M. Taddy (2019). Text as Data. *Journal of Economic Literature*, 57(3), 535–574. ([원문](https://www.aeaweb.org/articles?id=10.1257/jel.20181020))
- Hubert, L. and P. Arabie (1985). Comparing Partitions. *Journal of Classification*, 2, 193–218. ([원문](https://doi.org/10.1007/BF01908075))
- Montiel Olea, J. L., A. Velez, Z. Xu, H. Yu and S. Zhang (2026). Decision Theory for the Archetype Discovery Problem. ([저자 원고](https://arxiv.org/abs/2606.15002))
- Rousseeuw, P. J. (1987). Silhouettes: A Graphical Aid to the Interpretation and Validation of Cluster Analysis. *Journal of Computational and Applied Mathematics*, 20, 53–65. ([원문](https://doi.org/10.1016/0377-0427%2887%2990125-7))

### C.2 연재와 관련 글 {#fomc-related-reading}

- 송하윤. 「비지도학습의 경제학 (상) — FRED-MD로 추정한 미국 월별 경제지표의 공통요인」. ([상편](/post/analysis_pca_fredmd/))
- 송하윤 (2023). 「기계학습 (머신러닝, Machine Learning; ML)의 분류와 경제학적 접근」. ([연재 2편](/post/ml_category/))
- 송하윤 (2026). 「지도학습의 경제학: 예측과 인과 사이」. ([연재 3편](/post/analysis_prediction_vs_causation/))
- 송하윤 (2026). 「잔차끼리의 회귀: 이중 머신러닝(DML)의 수학과 401(k) 재추정」. ([연재 4편](/post/analysis_dml_401k/))
- 주영민 (2026). 「한국의 AI 도입과 직업별 AI 노출 — Anthropic Economic Index로 본 근거」. ([원문](/post/ai-adoption-korea/))
- 주영민 (2026). 「계량경제학 개관과 분야별 최신 연구 동향」. ([5.2절](/post/recent-research-econometrics/#ko-s5-2))

</details>

*본 글은 필자 개인의 의견으로, 소속 기관의 공식 입장과 무관합니다.*

<script>
(() => {
  function revealAppendix(hash) {
    if (!hash) return;
    let id;
    try { id = decodeURIComponent(hash.slice(1)); } catch { return; }
    const target = document.getElementById(id);
    const appendix = target && target.closest('details.ctf-appendix');
    if (appendix) {
      appendix.open = true;
      return target;
    }
  }

  function followFragment() {
    const target = revealAppendix(window.location.hash);
    if (target) target.scrollIntoView({block: 'start', behavior: 'instant'});
  }

  document.addEventListener('click', event => {
    if (event.defaultPrevented || event.button !== 0 || event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) return;
    const link = event.target.closest('a[href]');
    if (!link || link.origin !== location.origin || link.pathname !== location.pathname || link.search !== location.search) return;
    const target = revealAppendix(link.hash);
    if (target && link.hash === location.hash) target.scrollIntoView();
  });
  window.addEventListener('hashchange', followFragment);
  // Browsers restore the scroll position on reload after previously opened contents have closed.
  window.addEventListener('pageshow', () => requestAnimationFrame(followFragment));
  if (document.readyState === 'complete') followFragment();
  else window.addEventListener('load', followFragment, {once: true});
})();
(()=>{const links=[...document.querySelectorAll('.ctf-figure > a')];if(!links.length||typeof HTMLDialogElement==='undefined')return;
const d=document.createElement('dialog');d.className='ctf-dialog';d.setAttribute('aria-label','그림 확대 보기');const b=document.createElement('button');b.type='button';b.textContent='닫기';const img=document.createElement('img');const v=document.createElement('div');v.className='ctf-viewer';v.tabIndex=0;v.setAttribute('role','region');v.setAttribute('aria-label','확대한 그림. 작은 화면에서는 좌우로 이동할 수 있습니다.');v.append(img);d.append(b,v);document.body.append(d);b.addEventListener('click',()=>d.close());d.addEventListener('click',e=>{if(e.target===d)d.close()});
links.forEach(a=>a.addEventListener('click',e=>{if(e.ctrlKey||e.metaKey||e.shiftKey||e.altKey)return;e.preventDefault();const x=a.querySelector('img');img.src=x.src;img.alt=x.alt;d.showModal();v.scrollTo(0,0);b.focus()}));})();
</script>
