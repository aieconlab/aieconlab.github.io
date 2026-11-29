---
title: "비지도학습의 경제학 (상) — FRED-MD로 추정한 미국 월별 경제지표의 공통요인"
date: 2026-11-29T21:17:04+09:00
images:
  - "images/post/pca_fredmd_cover.png"
author: "송하윤 (Hayun Song)"
description: "FRED-MD의 월별 경제지표로 미국의 여러 부문이 함께 움직인 정도를 추정했습니다. 각 주성분이 어느 부문의 변동을 많이 설명하는지, 같은 과거의 경기 흐름이 2015년 4월판과 2026년 10월판에서 얼마나 비슷하게 나타나는지 비교했습니다."
categories: ["AI_분석"]
tags: ["AI","ML","ECONOMICS","ECONOMETRICS","MACRO"]
type: "featured"
summary: "현재 공개된 FRED-MD 2015년 4월판의 133개 지표에서 이상치를 조정하고 요인 수를 여덟 개로 고정하면 전체 분산의 48.4%를 설명합니다. 같은 자료에서 요인 수까지 추정하자 20가지 추정 조건에 따라 8~15개가 선택됐습니다."
math: true
draft: false
---

<style>
.pca-panels{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1em;margin:1.45em 0 .3em}
table.pca-table{border-collapse:collapse;width:100%;table-layout:fixed;margin:1.3em 0 .5em;font-variant-numeric:tabular-nums;color:#242F42;font-size:.92em}
.pca-table caption{caption-side:top;color:#142667;text-align:left;font-weight:700;padding:.6em .1em;white-space:normal}
table.pca-table :is(th,td){border:1px solid #CBD5E3;padding:.48em .46em;overflow-wrap:anywhere;white-space:normal;vertical-align:middle;line-height:1.55}
.pca-table thead th{background:#E8EDF6;color:#142667}.pca-table tbody th{background:#F4F6FA;color:#273955;text-align:left}
.pca-panels table.pca-grid{margin:0;font-size:.86em}.pca-grid :is(th,td){text-align:center}.pca-grid :is(th,td):first-child{width:24%}
.pca-grid sup{color:#B01630;font-weight:700}.pca-wp :is(th,td):nth-child(3){width:37%}
.pca-sensitivity :is(th,td):first-child{width:26%}.pca-sensitivity :is(th,td):nth-child(2){width:46%}
.pca-note,.pca-fig figcaption{font-size:.9em;line-height:1.65;color:#46556B;margin:.5em 0 1.45em}
.pca-fig{margin:1.8em 0 1.35em}.pca-fig img{display:block;width:100%;height:auto;border:1px solid #D4DBE6;border-radius:3px}.pca-fig a{cursor:zoom-in}.pca-fig strong{color:#142667}
.pca-dialog{margin:auto;max-width:96vw;width:1140px;border:0;border-radius:8px;background:#fff;box-shadow:0 12px 60px #14266744;padding:2.6rem .55rem .55rem}
.pca-dialog::backdrop{background:#131F38BD}.pca-dialog img{display:block;max-width:100%;max-height:82vh;margin:auto;object-fit:contain}.pca-dialog button{position:absolute;right:.7rem;top:.4rem;border:0;border-radius:3px;background:#E8EDF6;color:#142667;padding:.3rem .75rem;cursor:pointer}
.katex-display{max-width:100%;overflow-x:auto;overflow-y:hidden;padding:.25em 0}
@media(max-width:660px){.pca-panels{grid-template-columns:1fr}.pca-table{font-size:.85em!important}table.pca-table :is(th,td){padding:.42em .3em}.pca-fig figcaption,.pca-note{font-size:.88em}}

.article-section .article-header h1,#article-content :is(h2,h3,h4),.article-toc summary{color:#142667}
#article-content a,.article-toc a{color:#243E83;text-underline-offset:.17em}
#article-content a:hover,.article-toc a:hover{color:#B01630}
.article-section .article-toc{background:#F4F6FA;border-color:#D4DBE6;border-left:3px solid #B01630}
#article-content .katex-display{max-width:100%;overflow-x:auto;overflow-y:hidden}

#article-content table:not(.pca-table) th{color:#142667;background:#E8EDF6}
.pca-viewer{max-height:82vh;overflow:auto;overscroll-behavior:contain}
@media(max-width:660px){.pca-dialog{overflow:hidden}.pca-dialog .pca-viewer{max-height:73vh}.pca-dialog .pca-viewer img{width:860px;max-width:none;max-height:none}}
.display-title{display:block;font-weight:700;color:#142667;text-align:left;line-height:1.5}
.pca-panels{margin-top:.45em}
p.display-title{margin:1.3em 0 .35em}
.display-note,.display-source{display:block;line-height:1.6}
p.display-note,p.display-source{margin:.28em 0}
p.display-source{margin-bottom:1.3em}
figcaption .display-note,figcaption .display-source{margin-top:.24em}
table caption.display-title{display:table-caption;caption-side:top;padding:.55em .1em}
.pca-appendix>summary h2{display:inline;font:inherit;font-weight:700;line-height:inherit;margin:0}
.article-ref{font-style:normal}
main cite.article-ref a,#article-content cite.article-ref a{color:inherit;text-decoration:none;border-bottom:0;background-image:none}
main :is(p,li) a,#article-content :is(p,li) a,main cite.article-ref a,#article-content cite.article-ref a{text-decoration:none}
main :is(p,li,cite.article-ref) a:is(:hover,:focus-visible),#article-content :is(p,li,cite.article-ref) a:is(:hover,:focus-visible){text-decoration:underline}
main a:focus-visible,#article-content a:focus-visible{outline:2px solid #243E83;outline-offset:2px}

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
/* Each continuation line starts at the first word following the note label. */
figure.pca-fig figcaption{font-size:1em}
p.display-note,figure.pca-fig figcaption > .display-note{
    display:grid;grid-template-columns:max-content minmax(0,1fr);
    column-gap:.42em;align-items:baseline
}
.display-note > .note-label{white-space:nowrap}
.display-note > .note-text{min-width:0}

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

연재 3편에서는 한국의 시장금리와 이후 물가 상승률 사이에 관측된 관계만으로 금리 인상의 효과를 가려내기 어려운 이유를 다뤘습니다 <cite class="article-ref">(<a href="/post/analysis_prediction_vs_causation/">송하윤, 2026년 7월</a>)</cite>. 4편에서는 미국 퇴직저축제도인 401(k)의 가입 자격이 가구의 순금융자산에 미치는 효과를 추정했습니다 <cite class="article-ref">(<a href="/post/analysis_dml_401k/">송하윤, 2026년 8월</a>)</cite>. 두 글에서는 물가 상승률이나 순금융자산처럼 설명하려는 결과가 정해져 있었습니다. 4편 말미에서 예고한 비지도학습(unsupervised learning)은 결과변수를 미리 정하지 않고 자료에서 규칙성을 찾습니다. 상편에서는 미국의 산업생산이나 고용에서 관측한 변화가 다른 부문의 지표에도 얼마나 널리 나타났는지 분석합니다. 하편에서는 미국의 통화정책 회의를 대상으로 경기지표가 비슷했던 회의에서 성명 문구도 비슷했는지 비교합니다.

세인트루이스 연방준비은행(이하 연은)의 월별 거시경제 데이터베이스 FRED-MD에는 산출과 소득, 노동시장, 주택, 물가 등 여덟 부문의 지표가 들어 있습니다. 산업생산이 줄어든 달에 고용과 소비도 함께 줄었는지 비교할 수 있습니다. 연은은 같은 자료를 배포 시점별로 보관해 공개합니다. 이렇게 구분한 판본을 빈티지(vintage)라고 합니다. 두 빈티지에서 지표와 기간을 일치시키면, 통계가 개정된 뒤에도 과거의 경기 흐름이 비슷하게 나타나는지 비교할 수 있습니다 <cite class="article-ref">(<a href="https://www.stlouisfed.org/research/economists/mccracken/fred-databases">세인트루이스 연방준비은행, FRED-MD</a>)</cite>.

연재 2편에서 소개한 주성분분석(principal component analysis, PCA)은 같은 달의 지표들에 서로 다른 가중치를 주어 합산합니다. 전체 지표의 변동을 많이 설명하는 조합부터 차례로 구합니다 <cite class="article-ref">(<a href="/post/ml_category/">송하윤, 2023</a>)</cite>. 이 조합의 월별 값으로 여러 부문의 경기를 얼마나 요약할 수 있는지, 각 조합이 주로 어느 부문의 움직임을 반영하는지 분석합니다. McCracken과 Ng는 FRED-MD에서 여러 지표의 공통 변동을 나타내는 요인(factor)을 여덟 개 선택했습니다. 두 연구자가 발표한 설명력과 비교하기 위해 먼저 요인 수를 여덟 개로 고정했습니다. 이어서 같은 자료에서 요인 수까지 추정하면 몇 개가 선택되는지 확인했습니다. 판본이나 코로나19 시기 관측값의 처리 방법에 따라 월별 점수에 나타난 경기 흐름이 어떻게 달라지는지도 비교했습니다.

## 1. 미국 거시지표에서 여덟 요인이 선택되는 조건

산업생산과 고용이 같은 달에 줄더라도 감소 폭이나 그 배경까지 같지는 않습니다. 특정 업종의 가동 차질은 산업생산에, 조사 방식의 변경은 고용 통계에 주로 나타날 수 있습니다. 반면 다른 부문의 지표들까지 여러 달 비슷하게 오르내린다면, 개별 지표의 사정만으로는 그 움직임을 설명하기 어렵습니다. 이처럼 여러 지표가 함께 움직이는 경향을 동행성(comovement)이라고 합니다. 요인모형에서는 각 지표의 변동을 공통성분과 나머지로 나눕니다. 공통성분은 여러 지표에 작용하는 공통요인(common factor)으로 설명되는 부분입니다. 일부 지표에서는 공통성분을 뺀 나머지도 함께 움직일 수 있습니다. 공통요인은 직접 관측할 수 없지만 같은 요인에 반응하는 지표를 여러 달 관측하면, 그 요인의 월별 경로를 추정할 수 있습니다.

주성분으로 그 움직임을 추정할 때에는 지표들의 척도를 먼저 맞춥니다. 각 지표의 분산은 월별 값이 표본평균 주위에 얼마나 흩어졌는지를 나타냅니다. 이 분산들을 더한 값이 전체 분산입니다. 같은 달의 지표에 가중치를 곱해 더하면 그달의 주성분 점수를 얻습니다. 가중치의 제곱합을 일정하게 두었을 때 점수의 분산이 가장 큰 조합이 제1주성분입니다. 제2주성분은 제1주성분 점수와 상관이 없는 조합 가운데 남은 변동을 가장 많이 설명합니다. 각 주성분의 가중치를 모든 달에 똑같이 적용하면 월별 점수 시계열이 생깁니다. 앞에서부터 몇 개의 주성분을 남겼을 때, 이들이 설명한 분산의 합을 전체 분산으로 나눈 값이 설명력입니다. 여덟 부문의 지표를 한데 모아 주성분을 구한 뒤, 각 주성분이 어느 부문의 움직임을 반영하는지 해석할 때 기존 부문 구분을 썼습니다.

McCracken과 Ng는 연은과 함께 FRED-MD를 개발하고 2015년에 이 자료에서 추정한 요인 수와 설명력을 발표했습니다. 당시 134개 지표에서 극단적인 관측값을 조정하자 여덟 요인이 선택됐습니다. 이 요인들이 전체 분산의 47.6%를 설명했습니다. 극단값을 그대로 두면 아홉 개가 선택됐습니다 <cite class="article-ref">(<a href="https://doi.org/10.20955/wp.2015.012">McCracken and Ng, 2015</a>)</cite>.

두 연구자는 2015년 4월 빈티지를 사용했습니다. 연은은 2024년에 산업주가지수 한 계열을 과거 빈티지에서도 삭제했습니다 <cite class="article-ref">(<a href="https://files.stlouisfed.org/files/htdocs/uploads/fredmdchanges0324.pdf">세인트루이스 연방준비은행, 2024</a>)</cite>. 현재 공개된 2015년 4월판에는 133개 계열이 남아 있습니다. 이 133개 계열에서도 어떤 조건에서 여덟 요인이 선택되는지, 요인 수를 여덟 개로 고정하면 설명력이 두 연구자의 발표값에 얼마나 가까운지 확인했습니다.

두 연구자가 분석한 기간에 맞춰 1960년 3월부터 2014년 12월까지의 자료를 사용했습니다. 각 계열을 성장률이나 전월과의 차이(차분) 등 연은이 권고한 형태로 바꾼 뒤 월별 관측값과 해당 계열의 표본 중앙값 사이의 거리를 구했습니다. 사분위범위(interquartile range, IQR)는 75백분위수에서 25백분위수를 뺀 값입니다. 중앙값으로부터의 거리가 이 범위의 열 배를 초과한 값을 이상치(outlier)로 정했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 (가)에서는 이상치로 판정한 칸을 비웠고 (나)에서는 그 칸의 원래 값을 사용했습니다. 비어 있는 칸에는 우선 같은 계열에서 값이 있는 달의 평균을 넣었습니다. 이어 요인 수를 고르고 주성분으로 빈칸의 값을 다시 추정하는 계산을 반복했습니다.

관측값에서 주성분으로 설명한 값을 빼면 잔차가 남습니다. 같은 자료에서 주성분을 하나 더 쓰면 잔차의 분산은 줄거나 그대로입니다. 잔차의 크기만으로는 요인을 몇 개까지 남길지 정하기 어렵습니다. Bai와 Ng의 선택 기준은 요인이 많아질수록 모형이 복잡해지는 점을 반영해 요인 하나를 추가할 때마다 비용을 매깁니다. 이 비용을 벌점(penalty)이라고 합니다. 여러 계열을 같은 기간에 관측한 자료를 패널이라고 합니다. 패널 \(C_p\) 기준(\(\mathrm{PC}_{p2}\))은 잔차분산에, 패널 정보기준(\(\mathrm{IC}_{p2}\))은 잔차분산의 로그에 벌점을 더해 각각 합이 가장 작은 요인 수를 고릅니다. 두 이름 끝의 2는 두 기준 모두 두 번째 방식으로 벌점을 계산한다는 표시입니다. \(\mathrm{PC}_{p2}\)에서는 후보에 넣은 최대 요인 수, 즉 탐색 상한에서 남은 잔차분산이 작을수록 요인 하나에 매기는 벌점도 작습니다 <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00273">Bai and Ng, 2002</a>)</cite>.

McCracken과 Ng는 2015년 논문에 \(\mathrm{PC}_{p2}\)를 썼다고 밝혔습니다. 연은이 공개한 2017년판 MATLAB 코드에도 <code>PCp2</code>라는 표기가 있지만 이 옵션은 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-6">[식 6]</a>의 \(\mathrm{IC}_{p2}\) 공식을 사용합니다. 코드의 기본 탐색 상한은 8개입니다 <cite class="article-ref">(<a href="https://www.stlouisfed.org/research/economists/mccracken/fred-databases">세인트루이스 연방준비은행, 2017</a>)</cite>. 기본 상한으로는 논문이 이상치 미조정 자료에서 보고한 아홉 개가 나올 수 없습니다. 두 연구자가 2015년에 실제로 쓴 프로그램과 상한은 확인할 수 없습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서는 현재 공개된 자료에 두 계산식을 각각 적용하고 탐색 상한을 8개에서 20개까지 바꿨습니다.

<div role="group" aria-labelledby="pca-table-1"><p class="display-title" id="pca-table-1">[표1-1] 이상치 처리와 요인 수의 탐색 상한에 따라 선택된 요인 수 (단위: 개)</p><div class="pca-panels"><table class="pca-table pca-grid"><caption>(가) 10 IQR 기준으로 이상치 조정</caption><thead><tr><th scope="col" rowspan="2">선택 기준</th><th scope="colgroup" colspan="5">요인 수의 탐색 상한(개)</th></tr><tr><th scope="col">8</th><th scope="col">9</th><th scope="col">10</th><th scope="col">15</th><th scope="col">20</th></tr></thead><tbody><tr><th scope="row">\(\mathrm{PC}_{p2}\)</th><td><span aria-label="8개, 탐색 상한 도달">8<sup>*</sup></span></td><td>8</td><td>9</td><td>11</td><td>15</td></tr><tr><th scope="row">\(\mathrm{IC}_{p2}\)</th><td><span aria-label="8개, 탐색 상한 도달">8<sup>*</sup></span></td><td>8</td><td>8</td><td>8</td><td>8</td></tr></tbody></table><table class="pca-table pca-grid"><caption>(나) 이상치 미조정</caption><thead><tr><th scope="col" rowspan="2">선택 기준</th><th scope="colgroup" colspan="5">요인 수의 탐색 상한(개)</th></tr><tr><th scope="col">8</th><th scope="col">9</th><th scope="col">10</th><th scope="col">15</th><th scope="col">20</th></tr></thead><tbody><tr><th scope="row">\(\mathrm{PC}_{p2}\)</th><td><span aria-label="8개, 탐색 상한 도달">8<sup>*</sup></span></td><td><span aria-label="9개, 탐색 상한 도달">9<sup>*</sup></span></td><td>9</td><td>11</td><td>15</td></tr><tr><th scope="row">\(\mathrm{IC}_{p2}\)</th><td><span aria-label="8개, 탐색 상한 도달">8<sup>*</sup></span></td><td>8</td><td>8</td><td>8</td><td>8</td></tr></tbody></table></div></div>

<p class="pca-note display-note"><span class="note-label">주:</span> <span class="note-text">열 머리의 숫자는 요인 수의 탐색 상한입니다. 각 칸에는 0개부터 해당 상한까지의 후보 중 선택한 요인 수를 표시했습니다. 별표(*)는 선택 수가 상한에 닿았음을 뜻합니다. 두 가지 이상치 처리, 두 기준, 다섯 상한을 조합한 20개 조건 모두에서 빈칸을 채우는 반복 계산이 수렴했습니다. 연속한 두 단계에서 공통 변동의 추정값이 달라진 정도가 정해 둔 허용 범위 안에 들었다는 뜻입니다. 그중 5개 조건에서 선택 수가 상한에 닿았습니다.</span></p>
<p class="pca-note display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2015년 4월 빈티지로 저자 계산.</p>

상한이 8개일 때는 네 가지 조합 모두 여덟 개를 골랐고 아홉째 요인은 후보에 없었습니다. 상한을 9개 이상으로 높이면 \(\mathrm{IC}_{p2}\)는 두 처리와 네 상한을 조합한 여덟 경우 모두에서 여덟 개를 골랐습니다. 같은 여덟 경우에 \(\mathrm{PC}_{p2}\)를 적용하면 이상치를 조정하고 상한을 9개로 둔 경우에만 여덟 개가 선택됐습니다. 이렇게 선택된 요인 수와 별도로, 같은 20개 조건에서 앞 여덟 주성분이 설명한 전체 분산의 비중을 계산하면 48.1~48.5%였습니다. 앞 여덟 주성분의 설명력은 비슷했지만 아홉째 주성분까지 남길지는 기준에 따라 달랐습니다.

<a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 미국 자료에서는 경제에 작용한 요인이 몇 개였고 그 값이 달마다 어떻게 변했는지 직접 확인할 수 없습니다. 그래서 요인 수와 월별 경로를 미리 정한 모의자료를 만들고 주성분으로 추정한 공통 변동이 어떤 조건에서 참값에 가까워지는지 비교했습니다. 실제 자료에서는 McCracken과 Ng가 발표한 설명력과 지표별 결과를 비교 기준으로 삼았습니다. 2015년 4월판과 2026년 10월판에 공통으로 들어 있는 기간에서는 자료를 개정한 뒤에도 과거 경기를 요약한 월별 시계열이 서로 닮았는지 비교했습니다.

---

## 2. 여러 지표의 동행성을 측정하는 주성분

### 2.1 지표의 단위와 공통 변동의 적합값

생산과 고용의 변화량을 그대로 더하면 측정 단위가 합계에 영향을 줍니다. 고용자 수를 천 명 단위로 기록하다가 한 명 단위로 바꾸면 실제 고용이 똑같이 변해도 합계에 반영되는 변화량의 절댓값이 커집니다. 이 분석에서는 연은이 권고한 형태로 변환한 각 계열에서 평균을 빼고 표준편차로 나눴습니다. 표준화한 고용 증가율이 −1이라면 그달의 증가율이 표본평균보다 1표준편차 낮았다는 뜻입니다. 각 달의 표준화 지표에 가중치를 하나씩 곱해 더한 값이 그달의 주성분 점수(principal component score)입니다. 지표별 가중치를 한 벡터로 모았을 때 이 벡터가 가리키는 방향을 주성분의 ‘축’이라고 합니다. 둘째 이후의 주성분은 새 점수 시계열과 앞서 구한 각 점수 시계열의 표본상관이 0이 되도록 가중치를 정합니다.

표준화한 \(N\)개 지표를 \(T\)개월에 걸쳐 관측한 패널을 행렬 \(X\)로 나타냅니다. 한 행은 한 달, 한 열은 한 지표에 해당합니다. 이 행렬에서 여러 열이 함께 변하는 부분은 월별 공통요인(common factor)으로 나타냅니다. 요인적재량(factor loading)은 그 요인이 각 지표에 어느 방향으로 얼마나 반영되는지를 나타내는 계수입니다. 어느 달 요인의 값이 2이고 산업생산의 적재량이 0.7이면 그달 표준화한 산업생산의 적합값에서 이 요인의 기여분은 1.4입니다. 이 곱은 관측된 변동 중 해당 요인으로 설명한 부분입니다. 이를 인과효과로 해석하려면 별도의 식별 가정이 필요합니다.

산업생산에서 한 요인의 기여분 1.4를 구한 계산은 다른 달과 지표에도 적용됩니다. 한 달의 각 요인값에 해당 지표의 적재량을 곱한 뒤 모두 더하면 그 칸의 적합값입니다. 요인 수를 \(r\)개로 정했을 때 주성분분석은 이 적합값이 관측값에 가깝도록 월별 요인 행렬 \(F\)와 계열별 적재행렬 \(\Lambda\)를 추정합니다. 이때 최소화하는 것은 빈칸을 채운 행렬 \(X\)와 적합값 \(F\Lambda'\) 사이의 칸당 평균제곱오차입니다. 아래첨자 \(F\)가 붙은 노름의 제곱은 모든 칸의 오차제곱합이고 분모 \(NT\)는 칸 수입니다.

이 오차를 가장 많이 줄이는 월별 경로부터 구하면 해를 고유벡터로 쓸 수 있습니다. \(XX'\)을 곱해도 일정한 배수로만 변하는 0이 아닌 벡터가 고유벡터(eigenvector)이고 그 배수가 고윳값(eigenvalue)입니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-1">[식 1]</a>에서 \(U_{1:r}\)은 길이가 1인 고유벡터를 고윳값이 큰 순서대로 \(r\)개 골라 열에 모은 행렬입니다. \(F'\)의 프라임은 전치를, \(\hat F\)의 모자는 추정값을 나타냅니다. \(r\)차 단위행렬은 \(I_r\)로 씁니다. \(V(r)\)는 앞 \(r\)개 주성분으로 적합한 뒤 남은 칸당 평균 잔차제곱입니다. 이 잔차제곱은 선택하지 않은 주성분들이 설명할 분산의 합입니다. \(\mu_j\)는 \(X'X/(NT)\)의 \(j\)번째로 큰 고윳값으로, 해당 주성분이 설명하는 분산을 칸당 평균 잔차제곱과 같은 척도로 잰 값입니다.

<div class="numbered-equation" id="eq-1">

<div class="equation-body">

$$
\min_{F,\Lambda}\frac{\lVert X-F\Lambda'\rVert_F^2}{NT},\quad
\frac{F'F}{T}=I_r,\qquad
\hat F=\sqrt T\,U_{1:r},\quad
\hat\Lambda=X'\hat F/T,\quad V(r)=\sum_{j>r}\mu_j .
$$

</div>

<div class="equation-number">[식 1]</div>

</div>

\(XX'\)의 고유벡터에는 \(T\)개월에 대응하는 값이 들어 있고 \(X'X\)의 고유벡터에는 \(N\)개 지표에 대응하는 가중치가 들어 있습니다. \(X'X\)의 제1고유벡터를 가중치로 써서 각 달의 표준화 지표를 더하면 제1주성분의 월별 점수를 얻습니다. 이 점수와 같은 성분에 대응하는 고유벡터를 택하고 부호와 길이를 맞추면 월별 점수 시계열은 \(XX'\)의 제1고유벡터로 구한 \(\hat F\)의 첫 열과 일치합니다. 둘째 주성분의 가중치 벡터는 첫째와 직각을 이룹니다. 서로 직교하는 이 조건 아래 잔차제곱을 가장 많이 줄이는 방향이 둘째 축입니다. 같은 행렬에서 요인을 \(r-1\)개에서 \(r\)개로 늘릴 때 칸당 평균 잔차제곱은 정확히 \(\mu_r\)만큼 줄어듭니다. 결측값을 다시 추정해 행렬이 달라지면 같은 순서의 주성분도 추가 설명력이 달라질 수 있습니다.

<a class="display-ref" href="/post/analysis_pca_fredmd/#eq-1">[식 1]</a>에서는 \(F^{\prime}F/T=I_r\)로 요인의 척도를 정합니다. 연은이 공개한 FRED-MD 계산 코드는 \(\Lambda^{\prime}\Lambda/N=I_r\)로 적재량의 척도를 정합니다. 한쪽의 척도 변화가 다른 쪽에서 상쇄되므로 두 방식에서 적합값 \(F\Lambda^{\prime}\)과 설명력은 같습니다.

### 2.2 지표의 구성과 관측 시점이 정하는 해석 범위

표준화해도 부문별 지표 수의 차이는 남습니다. 현재 공개된 2015년 4월판에는 노동시장 지표가 32개, 주식시장 지표가 3개 있습니다. 고용지표 열 개가 거의 함께 움직여도 잔차제곱합에는 열 개 지표의 오차가 각각 한 번씩 들어갑니다. 어떤 경제 부문의 변동이 제1주성분에 크게 반영될지는 그 부문에서 어떤 지표를 몇 개 포함했는지에도 달려 있습니다.

지표 구성이 같아도 어느 시점의 관측값을 짝지었느냐에 따라 동행성의 해석이 달라집니다. 두 지표 각각에서 표본평균을 빼고 같은 달의 두 편차를 곱하면, 두 지표가 모두 평균을 웃돌거나 모두 밑돈 달의 곱은 양수입니다. 이 곱들을 더해 관측한 달의 수에서 1을 뺀 값으로 나누면 두 지표의 표본 공분산(covariance)입니다. 모든 지표 쌍의 공분산을 모은 공분산행렬에서 대각의 값은 각 지표 자신의 분산입니다. 모든 열에서 월 순서를 똑같이 바꾸면 공분산은 그대로이고 같은 가중치로 구한 주성분 점수의 월 순서만 바뀝니다. 같은 달의 공분산만으로는 금리가 변한 뒤 몇 달 동안 생산이 어떻게 움직이는지 알 수 없습니다. 이 관계를 나타내려면 모형에 시차를 넣어야 합니다. Stock과 Watson처럼 다음 달의 예측 정확도를 평가하려면 추정에 쓰지 않은 기간의 실제 값과 예측값을 비교해야 합니다 <cite class="article-ref">(<a href="https://doi.org/10.1198/016214502388618960">Stock and Watson, 2002a</a>)</cite>.

---

## 3. 공통요인이 주성분에 나타나는 조건

### 3.1 지표 수가 늘어날 때 공통성분과 고유성분을 구별하는 방법

생산과 고용의 공분산에는 여러 부문에 걸친 경기 변동과 특정 부문에 국한된 움직임이 함께 들어갈 수 있습니다. 다른 부문의 지표도 함께 움직이는지 보면 두 변동을 구별할 단서를 얻을 수 있습니다. 근사 요인모형(approximate factor model)은 계열 \(i\)의 월 \(t\) 관측값을 여러 지표에 함께 나타나는 공통성분(common component) \(\lambda_i'F_t\)와 그 지표에 남는 고유성분(idiosyncratic component) \(e_{it}\)으로 나눕니다. 이 관계를 나타낸 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-2">[식 2]</a>에서 모든 계열에 같은 \(F_t\)가 들어가고 그 요인에 대한 적재량 \(\lambda_i\)는 계열마다 다릅니다.

<div class="numbered-equation" id="eq-2">

<div class="equation-body">

$$
x_{it}=\lambda_i'F_t+e_{it},\qquad X=F\Lambda'+e .
$$

</div>

<div class="equation-number">[식 2]</div>

</div>

고유성분에도 계열 간 의존(cross-sectional dependence)이 남을 수 있습니다. 같은 조사에서 나온 고용지표들은 표본 개편의 영향을 함께 받습니다. 인접 지역의 주택지표에는 두 지역에 공통된 사정이 남을 수 있습니다. 근사 요인모형은 여러 고유성분 사이의 이런 의존을 허용합니다. 지표를 늘릴수록 오차의 분산도 한 방향에서 계속 커진다면 그 변동을 공통요인과 구별하기 어렵습니다. 근사 요인모형에서는 고유성분 공분산행렬의 최대 고윳값이 계열 수와 무관한 상한을 넘지 않는다고 가정합니다 <cite class="article-ref">(<a href="https://doi.org/10.2307/1912275">Chamberlain and Rothschild, 1983</a>)</cite>.

공통요인과 고유성분의 크기를 비교하기 위해 분산이 1인 요인 하나가 모든 계열에 적재량 1로 작용한다고 가정합니다. 각 계열의 오차는 분산이 1이고 요인과 무상관이며 다른 계열의 오차와 독립이라고 가정합니다. 그러면 각 계열의 분산은 2, 서로 다른 두 계열의 공분산은 1입니다. 이 공분산행렬의 가장 큰 고윳값은 \(N+1\)이고 나머지 \(N-1\)개는 모두 1입니다. 계열을 10개에서 100개로 늘리면 가장 큰 고윳값은 11에서 101로 커집니다. 같은 요인에 반응하는 지표가 늘었으므로 지표별 적재량을 제곱해 더한 값도 계열 수와 함께 커집니다. 반면 한 공장의 특수 사정이 한 지표에만 나타나고 나머지 경제와 독립이라면, 다른 99개 계열을 추가해도 그 공장의 변동을 새로 측정할 수는 없습니다.

요인이 여럿이면 각각의 적재량 제곱합이 큰 것만으로 충분하지 않습니다. 두 요인이 모든 계열에서 같은 비율로 작용하면 자료에서는 그 둘의 한 조합만 드러나기 때문입니다. 강한 요인(strong factor) 모형은 \(\Lambda^{\prime}\Lambda/N\)의 극한과 요인 공분산행렬이 모두 양의 정부호(positive definite)라고 가정합니다. 계수 벡터가 0이 아니면 그 계수로 요인들을 결합한 변수의 분산은 양수입니다. 같은 방식으로 적재행렬의 열들을 결합하면 그 제곱길이를 계열 수로 나눈 값의 극한도 양수입니다. 공통성분과 고유성분이 직교하고 오차 사이의 의존도 충분히 약하면 관측 지표의 모집단 공분산행렬 \(\Sigma_N\)의 앞 \(r\)개 고윳값은 \(N\)과 함께 커지는 반면 그다음 고윳값은 일정한 상한 아래 머뭅니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-3">[식 3]</a>에서 \(\rho_j\)는 \(j\)번째로 큰 고윳값, \(c\)는 양의 상수, \(\bar\psi\)는 고유성분 공분산행렬의 최대 고윳값에 대한 상한입니다.

<div class="numbered-equation" id="eq-3">

<div class="equation-body">

$$
\rho_j(\Sigma_N)\ge cN\quad(j\le r),\qquad
\rho_{r+1}(\Sigma_N)\le\bar\psi .
$$

</div>

<div class="equation-number">[식 3]</div>

</div>

주택지표 10개에만 작용하는 변동도 현재 표본에서는 큰 고윳값을 낼 수 있습니다. 그 10개 지표와 적재량을 고정하고 다른 부문의 지표만 늘리면 해당 요인의 적재량 제곱합은 그대로입니다. 특정 부문의 지표에만 작용하는 이런 요인을 국소 요인(local factor)이라고 합니다 <cite class="article-ref">(<a href="https://simonfreyaldenhoven.github.io/papers/local_factors.pdf">Freyaldenhoven, 2022</a>)</cite>. 5.2절의 모의실험에서는 국소 요인과 여러 부문에 걸쳐 작용하는 전역 요인(global factor)을 구별해 자료를 생성했습니다.

여러 부문에 걸쳐 나타나는 변동이라도 그 배경에 있는 충격의 수까지 바로 알 수는 없습니다. 같은 달 관측한 지표들에 서로 다른 시점의 충격이 반영될 수 있기 때문입니다. 하나의 충격에 고용은 이번 달, 투자와 주택은 다음 달에 반응한다면 현재와 한 달 전 충격을 한 벡터에 넣어 각 지표의 당월 반응을 나타낼 수 있습니다. 동태 요인이 \(q\)개이고 적재량이 \(s\)시차까지 작용하면 이렇게 쌓은 벡터의 차원은 \(q(s+1)\)입니다. 같은 달에 관측한 지표들의 공통 변동을 나타내는 데 필요한 차원, 즉 정적 공통성분의 차원은 이 값 이하입니다. 쌓은 요인들의 공분산행렬에서도 그에 대응하는 적재행렬에서도 열들이 서로 선형 독립(full column rank)이면 정적 공통성분의 차원은 이 상한과 같습니다. 정적 주성분이 여덟 개라는 사실만으로 서로 독립인 구조 충격도 여덟 개였다고 판단할 수는 없습니다.

공통 변동을 주성분 두 개로 요약하더라도 다른 표본에서 첫째와 둘째를 각각 같은 경제적 움직임으로 식별할 수 있는지는 별개의 문제입니다. 각 주성분이 설명하는 분산의 크기는 공분산행렬의 첫 두 고윳값에 나타납니다. 첫 두 고윳값이 서로 가깝고 셋째와는 충분히 떨어져 있다면 두 주성분이 함께 설명하는 변동을 안정적으로 추정할 수 있어도 각 주성분의 지표별 가중치는 표본에 따라 달라질 수 있습니다.

### 3.2 두 차원의 공통 변동과 개별 축의 식별

지표에 널리 작용하는 요인이 두 개라고 가정합니다. 지표 간 공분산행렬의 첫 두 고유벡터가 이루는 평면에서 방향 하나를 골라 그 방향의 가중치로 지표를 합산합니다. 첫 두 고윳값이 같으면 이 평면 안에서 길이가 1인 어느 가중치 벡터를 골라도 점수의 분산이 같습니다. 이 평면 안에서는 자료만으로 한 방향을 유일한 제1축으로 지목할 수 없습니다. 두 고윳값이 정확히 같지 않아도 차이가 작으면 표본이 달라질 때 제1축의 방향이 크게 바뀔 수 있습니다. 반면 둘째 고윳값이 셋째보다 충분히 크면 두 축 중 하나를 평면 밖의 셋째 고유벡터 쪽으로 돌릴수록 두 축이 함께 설명하는 분산이 줄어듭니다. 이때는 개별 축보다 둘이 이루는 평면을 더 안정적으로 추정할 수 있습니다.

이 평면의 두 고유벡터에는 \(N\)개 지표 각각에 적용할 가중치가 들어 있습니다. 강한 요인 모형의 조건 아래 이들이 이루는 평면은 두 요인의 계열별 적재량이 만드는 적재 공간(loading space)에 가까워집니다. 이 가중치로 각 달의 지표를 합산하면 두 점수 시계열을 얻습니다. 이 시계열들이 \(T\)개월에 걸쳐 이루는 평면이 추정한 요인 공간(factor space)입니다. 4절의 모의실험에서는 자료를 생성할 때 사용한 요인, 즉 참요인(true factor)의 월별 값을 압니다. 이 월별 값을 기준으로 두 점수 시계열이 이루는 공간이 참요인 공간과 얼마나 겹치는지, 제1주성분 점수만으로 첫째 참요인을 얼마나 잘 추정하는지를 따로 측정할 수 있습니다.

---

## 4. 요인 공간과 개별 요인의 추정 정확도

### 4.1 좌표축을 돌려도 같은 적합값을 얻는 이유

산업생산과 고용의 변동을 설명하는 두 축에 ‘생산’과 ‘수요’라는 이름을 붙였다고 가정합니다. 두 축을 돌려 ‘경기’와 ‘부문 간 차이’로 다시 표현하더라도 적재량을 새 좌표계에 맞춰 바꾸면 모든 달과 지표에서 원래의 적합값을 얻습니다. 이 관계를 나타낸 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-4">[식 4]</a>에서 \(G\)는 역행렬이 존재해 원래 좌표로도 돌아갈 수 있는 변환입니다. 축의 회전은 이런 변환의 한 경우입니다. 4.3절의 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-5">[식 5]</a>에서 추정오차를 잴 때에는 참요인과 추정요인을 같은 좌표계에서 비교해야 합니다. 행렬 \(H\)로 참요인의 좌표를 추정요인의 좌표계에 맞춘 뒤 두 값을 비교합니다. \(\mathcal V_{NT}\)는 \(XX'/(NT)\)의 상위 \(r\)개 고윳값을 대각에 놓은 행렬입니다.

<div class="numbered-equation" id="eq-4">

<div class="equation-body">

$$
F\Lambda'=(FG)\big(\Lambda (G^{-1})'\big)',\qquad H=\frac{\Lambda'\Lambda}{N}\,\frac{F'\hat F}{T}\,\mathcal V_{NT}^{-1}.
$$

</div>

<div class="equation-number">[식 4]</div>

</div>

회전이 축별 설명력에 미치는 영향을 계산하기 위해 두 요인의 분산을 1로 놓고 두 요인끼리도 두 적재 벡터끼리도 서로 직교한다고 가정합니다. 한 축이 전체 분산의 60%, 다른 축이 20%를 설명하는 경우 두 축을 45도 돌리면 각 축의 몫은 40%가 됩니다. 이처럼 축마다 설명하는 분산이 달라져도 두 축이 함께 설명하는 80%와 월별 적합값은 그대로입니다.

개별 축을 대응시키려면 회전에 제한을 두어야 합니다. 참요인의 척도를 \(F^{\prime}F/T=I_r\)로 정하고 \(\Lambda^{\prime}\Lambda\)를 대각행렬로 두고 서로 다른 대각원소를 내림차순으로 배열하는 방법이 있습니다. 이 조건에서는 충분히 큰 표본에서 부호를 맞춰 추정한 월별 점수 시계열을 해당 참요인의 경로와 대응시킬 수 있습니다. 한 축의 요인과 적재량에 동시에 마이너스를 곱해도 적합값이 같기 때문입니다. 고윳값이 가까우면 표본에 따라 축의 순서가 뒤바뀔 수 있습니다. 고윳값이 같으면 해당 평면 안에서는 여러 회전이 가능합니다 <cite class="article-ref">(<a href="https://doi.org/10.1016/j.jeconom.2013.03.007">Bai and Ng, 2013</a>)</cite>.

### 4.2 두 요인의 분산비를 바꾼 모의실험

두 요인의 분산이 비슷할수록 개별 축을 구별하기 어려운지 비교했습니다. 모의실험에서 두 참요인의 월별 값은 각각 지난달 값의 절반에 새로운 충격을 더해 생성했습니다. 첫째 요인의 분산을 1로 고정하고 둘째 요인의 분산을 첫째 요인의 분산으로 나눈 비율 \(\nu\)를 0.30에서 1까지 바꿨습니다. 첫 계열 묶음은 주로 첫째 요인에, 둘째 묶음은 주로 둘째 요인에 반응하도록 했습니다. 반복마다 적재행렬의 두 열을 서로 직교시키고 길이도 같게 맞췄습니다. 이렇게 하면 두 참요인의 분산이 같을 때 적재량의 크기만으로 어느 한 요인이 제1주성분을 더 많이 설명하는 일을 막을 수 있습니다. 계열마다 분산을 1로 다시 맞추면 두 묶음에 부여한 분산 차이도 줄어들기 때문에 이 실험에서는 열별 표준화를 생략했습니다.

각 반복에서 두 참요인의 월별 시계열로 만들 수 있는 선형결합들이 하나의 평면을 이룹니다. 추정한 두 점수 시계열의 선형결합도 하나의 평면을 이룹니다. 한쪽 평면에서 시계열 두 개를 가중합하고 다른 쪽에서도 같은 방식으로 가중합해, 두 가중합의 상관이 최대가 되도록 합니다. 이 상관이 첫째 정준상관(canonical correlation)입니다. 각 평면에서 앞서 고른 시계열과 직교하도록 남은 방향을 택해 구한 상관이 둘째 정준상관입니다. 두 값 중 작은 값이 최소 정준상관입니다. 부록 A.3의 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-10">[식 10]</a>으로 구한 최소 정준상관이 1에 가까우면 가장 덜 겹치는 방향까지 잘 추정한 셈입니다. 평면 안에서 축이 돌아가 있으면 제1주성분 점수는 첫째 참요인의 경로와 다를 수 있습니다. 이 두 월별 경로를 직접 비교할 때는 절대상관을 구했습니다. 주성분 점수의 부호가 바뀌어도 절대상관은 같습니다.

이 실험에서는 첫 계열 묶음과 둘째 묶음이 주로 반응하는 요인을 달리했으므로, 적재량이 큰 계열들이 어느 묶음에 속하는지 보면 각 추정요인이 어느 참요인에 가까운지 짐작할 수 있습니다. 이 적재량의 차이로 개별 요인을 얼마나 잘 구별할 수 있는지 배리맥스 회전(varimax rotation)을 적용해 확인했습니다. 배리맥스는 축별로 적재량 제곱의 분산을 구하고 그 합이 커지는 방향으로 축을 돌리는 방법입니다 <cite class="article-ref">(<a href="https://doi.org/10.1007/BF02289233">Kaiser, 1958</a>)</cite>. 이 실험에서는 먼저 각 계열의 적재 벡터를 그 길이로 나누는 Kaiser 정규화를 했습니다. 회전한 두 점수 시계열은 두 참요인과 하나씩 짝지었습니다. 절대상관의 합이 가장 큰 조합을 택한 뒤 두 절대상관 중 작은 값을 기록했습니다.

<figure class="pca-fig" id="fig01_rotation_gap"><a href="/images/post/pca_fredmd/fig01_rotation_gap.png" class="pca-zoom" aria-label="[그림4-1] 확대"><img src="/images/post/pca_fredmd/fig01_rotation_gap.png" width="1920" height="1080" loading="lazy" alt="두 참요인의 분산이 같을 때 추정 공간과 참 공간의 최소 정준상관은 1,000회 반복 중앙값이 0.982였습니다. 제1주성분 점수와 첫째 참요인의 절대상관 중앙값은 0.723으로, 평면 전체와 특정 축의 정확도가 달랐습니다."></a><figcaption><span class="display-title">[그림4-1] 두 참요인의 분산비에 따른 월별 요인 공간과 개별 축의 추정 정확도</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">두 공통요인이 134계열 분산 합의 30%를 설명하도록 658개월의 자료를 생성했습니다. 가로축은 둘째 참요인의 분산을 첫째 참요인의 분산으로 나눈 비율입니다. 점과 음영은 각 분산비에서 1,000회 반복한 통계량의 중앙값과 10~90백분위 범위입니다. 추정한 두 점수 시계열과 두 참요인의 월별 경로가 이루는 공간은 두 정준상관 중 작은 값으로 비교했습니다. 개별 축의 경우 제1주성분 점수와 첫째 참요인의 절대상관을 구했습니다. Kaiser 정규화와 배리맥스 회전 뒤에는 두 점수 시계열을 참요인에 하나씩 대응시키고 두 절대상관 중 작은 값을 취했습니다. 수평 점선(약 0.707)은 두 참요인의 분산이 같고 추정한 제1축의 방향이 그 평면 안에서 균등하게 정해질 때, 제1주성분 점수와 첫째 참요인의 절대상관이 갖는 이론적 중앙값입니다.</span></span><span class="display-source">출처: 두 참요인의 분산비를 바꿔 설계한 저자 모의실험.</span></figcaption></figure>

두 참요인의 분산을 같게 둔 \(\nu=1\)에서 가장 작은 정준상관의 중앙값은 0.982였습니다. 두 참요인을 추정 평면에 투영한 제곱합을 두 참요인의 원래 제곱합으로 나눈 비율도 중앙값이 0.966이었습니다. 평면끼리는 잘 겹쳤지만 제1주성분 점수가 어느 참요인을 더 닮았는지는 표본에 따라 달라졌습니다. 1,000번의 반복에서 제1주성분 점수와 첫째 참요인의 절대상관은 중앙값이 0.723, 10백분위수와 90백분위수가 각각 0.166, 0.972였습니다. 두 분산을 1 대 0.30으로 벌리자 같은 절대상관의 중앙값은 0.989로 높아졌습니다. 이때 최소 정준상관의 중앙값은 0.964였습니다. 분산비에 더 민감했던 통계량은 제1주성분 점수와 첫째 참요인의 절대상관이었습니다.

평면 안에서 첫째 참요인과 추정한 제1축 사이의 회전각 \(\theta\)가 균등하다면 절대상관 \(|\cos\theta|\)의 평균은 \(2/\pi\)(약 0.637), 중앙값은 \(1/\sqrt2\)(약 0.707)입니다. \(\nu=1\)에서 모의실험으로 얻은 절대상관의 평균은 0.637이고 중앙값은 0.723(1,000회 반복으로 중앙값을 추정한 데 따른 몬테카를로 표준오차 0.017)이었습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig01_rotation_gap">[그림4-1]</a>은 반복값의 중앙값을 그렸으므로 점선에는 0.707을 표시했습니다. 모집단 고윳값 사이의 간격이 작으면 작은 표본 변동으로도 추정 축이 크게 돌아갈 수 있습니다. 공분산행렬의 변화에 따라 고유벡터의 방향이 얼마나 달라질 수 있는지 나타내는 이론적 상한에도 이 간격이 들어갑니다 <cite class="article-ref">(<a href="https://doi.org/10.1137/0707001">Davis and Kahan, 1970</a>)</cite>.

같은 \(\nu=1\)에서도 배리맥스 회전 뒤 두 참요인과 짝지은 절대상관 중 작은 값의 중앙값은 0.981이었습니다. 두 계열 묶음이 서로 다른 참요인에 주로 반응하도록 만든 실험이어서 적재량의 집중을 기준으로 축을 돌리면 그 구조가 드러났습니다. 실제 자료의 축에 경제적 이름을 붙일 때는 어떤 계열을 골랐고 어떤 회전 규칙을 적용했는지가 해석의 근거가 됩니다.

### 4.3 여러 달의 평균오차와 한 달의 추정오차

<a class="display-ref" href="/post/analysis_pca_fredmd/#fig01_rotation_gap">[그림4-1]</a>에서 두 월별 경로가 658개월에 걸쳐 비슷해도 어느 특정 달의 요인값은 크게 어긋날 수 있습니다. 그달의 요인값에 신뢰구간을 붙이려면 여러 달의 평균오차뿐 아니라 특정한 한 달의 추정오차가 어떤 분포를 따르는지도 알아야 합니다. Bai의 두 결과는 강한 요인 모형에서 참요인 수를 알고 변수의 거듭제곱에 대한 기댓값인 적률과 계열 및 시점 사이의 오차 의존이 일정한 조건을 충족할 때 성립합니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-5">[식 5]</a>의 왼쪽에 있는 평균제곱오차를 구하려면 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-4">[식 4]</a>의 행렬 \(H\)로 매달 참요인을 추정요인의 좌표계로 옮깁니다. 이 참요인 \(H'F_t\)와 추정요인 사이 거리의 제곱을 \(T\)개월에 걸쳐 평균합니다. 계열 수와 월수가 함께 늘면 이 오차는 확률적으로 0에 가까워집니다. \(O_p\)는 좌변을 괄호 안의 양으로 나눈 값이 확률적으로 유계라는 뜻입니다. \(\delta_{NT}=\min(\sqrt N,\sqrt T)\)입니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-5">[식 5]</a>의 오른쪽은 한 달을 고정한 결과입니다. 추가 조건 아래 그달의 추정오차에 계열 수의 제곱근을 곱한 값이 평균 0, 공분산행렬 \(\Omega_t\)인 정규분포로 수렴합니다 <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00392">Bai, 2003, 보조정리 A.1과 정리 1</a>)</cite>.

<div class="numbered-equation" id="eq-5">

<div class="equation-body">

$$
\frac1T\sum_t\lVert \hat F_t-H'F_t\rVert^2=O_p(\delta_{NT}^{-2}),
\qquad
\sqrt N(\hat F_t-H'F_t)\ \xrightarrow{d}\ \mathcal N(0,\Omega_t).
$$

</div>

<div class="equation-number">[식 5]</div>

</div>

특정 달의 추정오차에 해당하는 \(\Omega_t\)는 같은 달 여러 계열에서 얻는 정보에 따라 정해집니다. 고윳값 행렬의 극한을 \(\mathcal V\), \(\hat F'F/T\)의 확률극한을 \(\mathcal Q\)라 하면 \(\Omega_t=\mathcal V^{-1}\mathcal Q\Gamma_t\mathcal Q'\mathcal V^{-1}\)입니다. 여기서 \(\Gamma_t\)는 각 계열의 오차에 그 계열의 적재량을 곱해 더한 값 \(N^{-1/2}\sum_i\lambda_i e_{it}\)의 극한 공분산입니다.

특정 달 \(t\)의 요인은 그달의 여러 계열에서 추정합니다. 위 정규 극한은 \(\sqrt N/T\to0\) 등 계열 수와 기간의 상대 성장률 조건을 전제로 합니다. 적재량과 오차를 계열별로 곱해 더한 합에도 중심극한 조건이 적용돼야 합니다. 반대로 한 계열의 적재량은 여러 달의 자료에서 추정하므로 추정오차에 곱하는 값이 \(\sqrt T\)입니다. 이때는 \(\sqrt T/N\to0\) 등의 상대 성장률 조건이 성립하고 요인과 오차를 달마다 곱해 더한 합이 중심극한 조건을 충족해야 합니다.

여러 달의 평균제곱오차가 작아지는 속도만으로 특정 달의 신뢰구간 폭을 정할 수는 없습니다. Bai가 강한 요인 모형에 둔 가정 A–F에서는 특정 계열의 한 달에 대한 공통성분 추정오차가 \(O_p(1/\min(\sqrt N,\sqrt T))\)입니다 <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00392">Bai, 2003, 정리 3</a>)</cite>. 그 공통성분에 신뢰구간을 붙이려면 추정오차의 분산도 필요합니다. 이 결과들은 모두 요인의 수를 올바르게 정했을 때 성립합니다.

---

## 5. 추가 요인의 설명력과 요인 수의 선택

### 5.1 요인 하나를 추가할 때의 이득과 벌점

앞의 추정오차 이론은 참요인 수를 알고 있다고 전제했습니다. 실제 자료에서는 여덟 요인으로 충분한지, 아홉째를 더 남길지 결정해야 합니다. 같은 자료에서 아홉 번째 요인의 적재량을 모두 0으로 두면 여덟 요인의 적합값을 그대로 얻습니다. 아홉 요인으로 잔차제곱을 최소화하면 그 오차는 여덟 요인을 썼을 때보다 클 수 없습니다. 잔차제곱만 비교하면 요인 수를 상한까지 늘린 모형이 항상 최솟값을 얻습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 두 기준은 모두 요인 하나를 더하는 데 벌점을 매기지만 잔차가 줄어든 이득을 서로 다른 척도로 평가합니다.

<div class="numbered-equation" id="eq-6">

<div class="equation-body">

$$
\mathrm{PC}_{p2}(k)=V(k)+k\,V(k_{\max})g,\qquad
\mathrm{IC}_{p2}(k)=\ln V(k)+k\,g,\qquad
g=\frac{N+T}{NT}\ln\min(N,T).
$$

</div>

<div class="equation-number">[식 6]</div>

</div>

두 기준은 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-6">[식 6]</a>에서처럼 계열 수와 월수 \(N,T\)로 정한 벌점 계수 \(g\)를 공통으로 씁니다. 후보 요인 수를 \(k\), 탐색 상한을 \(k_{\max}\)라고 하면 \(\mathrm{PC}_{p2}\)는 칸당 평균 잔차제곱에 요인 하나당 \(V(k_{\max})g\)를 더합니다. \(\mathrm{IC}_{p2}\)에서는 잔차분산의 로그에 요인 하나당 \(g\)를 더합니다 <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00273">Bai and Ng, 2002</a>)</cite>. \(\mathrm{PC}_{p2}\)에는 잔차분산의 절대 감소량이, \(\mathrm{IC}_{p2}\)에는 직전 잔차분산에 대한 상대적 감소가 반영됩니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 133개 계열과 658개월에서 \(g\)는 약 0.0442입니다.

결측칸에 넣은 값을 고정한 채 요인을 \(k-1\)개에서 \(k\)개로 늘리면 칸당 평균 잔차제곱은 \(\mu_k\)만큼 줄어듭니다. \(\mathrm{PC}_{p2}\)에서는 이 값이 요인 하나의 벌점 \(V(k_{\max})g\)를 넘을 때 해당 주성분을 남깁니다. 고윳값을 큰 순서로 배열했으므로 상한 안에서 이 문턱을 넘는 고윳값의 개수가 선택된 요인 수입니다. 문턱과 같으면 작은 \(k\)를 택했습니다. 상한을 8에서 20으로 높이면 후보는 늘어나고 문턱을 정하는 잔차분산은 줄거나 그대로입니다. 같은 행렬에서는 이처럼 상한을 높여도 \(\mathrm{PC}_{p2}\)가 선택한 요인 수가 줄지 않습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서도 두 이상치 처리 모두 같은 양상이 나타났습니다. 다만 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서는 상한마다 결측값을 다시 추정했으므로 이 성질을 관측 결과의 유일한 이유로 삼을 수 없습니다.

\(\mathrm{IC}_{p2}\)는 이웃한 두 후보의 점수가 역전된 자리에서 탐색을 멈추면 최솟값을 놓칠 수 있습니다. 전체 분산을 1로 놓고 앞 8개 고윳값을 각각 0.0595, 9번째와 10번째를 각각 0.0224로 두며 나머지 분산을 123개 고윳값에 똑같이 나눈 예입니다. \(N=133,\ T=658\)일 때 요인 9개의 \(\mathrm{IC}_{p2}\)는 8개일 때보다 0.000513 높지만 10개면 8개일 때보다 0.000970 낮습니다. 실제 계산에서는 0부터 상한까지 모든 후보의 점수를 비교했습니다.

McCracken과 Ng가 발표한 선택 수는 이상치를 조정한 경우 여덟 개, 미조정한 경우 아홉 개였습니다 <cite class="article-ref">(<a href="https://doi.org/10.20955/wp.2015.012">McCracken and Ng, 2015</a>)</cite>. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 재추정에서 \(\mathrm{PC}_{p2}\)에 상한 9를 적용하면 두 수가 모두 일치합니다. 같은 상한에서 로그 잔차분산을 쓰는 \(\mathrm{IC}_{p2}\)는 두 처리 모두 여덟 개를 고릅니다. 논문에서 보고한 미조정 결과가 후보에 들려면 상한이 적어도 9여야 합니다. 상한 9에서 결과가 일치한 것만으로 두 연구자가 당시 어떤 상한과 프로그램을 썼는지 특정할 수는 없습니다.

### 5.2 전역 요인이 여덟 개일 때 국소 요인이 선택에 미치는 영향

<a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서 \(\mathrm{PC}_{p2}\)가 여덟 개를 넘어 고른 주성분이 경제 전반의 변동을 요약했는지, 특정 부문의 움직임을 요약했는지는 관측값만으로 가리기 어렵습니다. 두 번째 모의실험에서는 전역 요인을 여덟 개 넣고 여덟 부문에 각각 하나씩 해당 부문에서만 작용하는 국소 요인을 두었습니다. 여덟 국소 요인이 모두 작용하는 설정에는 전역 요인까지 모두 열여섯 요인이 있습니다. 전역 요인의 적재량과 계열별 고유분산은 현재 공개된 FRED-MD 2015년 4월판의 133개 계열에서 요인 수를 여덟으로 고정해 추정한 값으로 정했습니다. \(\kappa\)는 부문 안에서 척도를 맞춘 적재량에 곱하는 배율입니다. 한 계열에서 국소 요인이 설명할 분산이 그 계열의 고유분산을 넘지 않도록 적재량의 절댓값에 상한을 뒀습니다. 국소 신호의 분산을 더한 만큼 남은 고유분산을 줄여 각 계열의 총분산은 유지했습니다. 이렇게 하면 같은 부문의 계열들이 얼마나 강하게 함께 움직이는지에 따라 선택되는 요인의 수가 어떻게 달라지는지 비교할 수 있습니다.

여덟 전역 요인을 넣은 뒤에도 실제 자료에 남아 있던 변동의 크기에 맞춰 국소 요인의 강도를 정했습니다. 비교 대상은 2015년 4월판의 고정 8요인 모형으로 빈칸을 채운 뒤 구한 9~20번째 주성분입니다. 각 고윳값을 전체 고윳값의 합으로 나눈 뒤 열두 비중을 평균하면 0.01574입니다. 예비 실험에서는 후보 강도마다 모의자료를 100개씩 생성했습니다. 각 모의자료에서 고윳값을 전체 고윳값의 합으로 나눴습니다. 같은 순위의 비중을 100개 자료에서 평균한 뒤 9~20위에 해당하는 열두 평균을 다시 평균했습니다. \(\kappa=0\)에서는 0.00946이었습니다. 강도를 높여 가자 \(\kappa=0.50\)에서 0.01582로 처음 실제 자료의 평균을 넘어섰습니다. 두 값의 차이가 실제 자료 평균의 1% 이내여서 본 실험에는 이 강도와 새 난수를 썼습니다. 실제 자료의 값과 맞춘 것은 열두 주성분이 각각 설명하는 분산 비중의 평균입니다. 계열별 적재량과 선택 요인 수는 실제 자료와 달라질 수 있습니다.

국소 요인 때문에 일부 지표가 함께 움직이면 첫 여덟 주성분을 구한 뒤에도 설명할 공통 변동이 남을 수 있습니다. 추가 주성분의 설명력을 벌점과 비교해 요인 수를 골랐을 때와, 잇따른 두 주성분 사이에서 설명력이 가장 두드러지게 떨어지는 자리를 찾았을 때의 선택 수를 비교했습니다. 고윳값 비율 기준(eigenvalue ratio, \(\mathrm{ER}\))은 연속한 두 고윳값 중 앞의 값을 뒤의 값으로 나눈 비가 가장 큰 경계를 고릅니다. 성장률 비율 기준(growth ratio, \(\mathrm{GR}\))은 요인을 하나 추가할 때 로그 잔차분산이 줄어든 폭을 구한 뒤 연속한 두 감소폭의 비가 가장 큰 경계를 찾습니다. 두 기준 모두 0개도 후보에 넣기 위해 첫 고윳값 앞에 보조값을 둡니다 <cite class="article-ref">(<a href="https://doi.org/10.3982/ECTA8968">Ahn and Horenstein, 2013</a>)</cite>.

<figure class="pca-fig" id="fig03_count_kmax_sim"><a href="/images/post/pca_fredmd/fig03_count_kmax_sim.png" class="pca-zoom" aria-label="[그림5-1] 확대"><img src="/images/post/pca_fredmd/fig03_count_kmax_sim.png" width="1920" height="1080" loading="lazy" alt="전역 요인 8개와 강도 0.50인 국소 요인을 넣은 모의자료입니다. 1,000회 반복에서 PCp2의 평균 선택 수는 탐색 상한 8에서 8개, 상한 20에서 약 14개였습니다."></a><figcaption><span class="display-title">[그림5-1] 전역 요인 여덟 개와 국소 요인이 있을 때 기준별로 선택한 요인 수</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">133계열, 658개월의 자료에 전역 요인 8개와 강도 0.50인 국소 요인 8개를 넣었습니다. 수평선은 전역 요인 수(8)와 전체 요인 수(16), 오른쪽으로 올라가는 점선은 선택 수가 탐색 상한에 닿는 경우입니다. 점은 각 조건에서 1,000회 반복한 선택 수의 평균, 세로선은 10~90백분위 범위입니다. 점 위 백분율은 1,000회 중 \(\mathrm{PC}_{p2}\)가 상한을 고른 비율입니다. \(\mathrm{ER}\)은 고윳값 비율 기준, \(\mathrm{GR}\)은 로그 잔차분산 감소폭을 비교하는 성장률 비율 기준입니다.</span></span><span class="display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2015년 4월 자료에 맞춰 보정한 저자 모의실험.</span></figcaption></figure>

전역 요인 여덟 개를 전 계열에 작용시키고 658개월의 자료를 생성했습니다. 국소 강도가 0이고 상한이 15일 때 \(\mathrm{PC}_{p2}\)와 \(\mathrm{IC}_{p2}\)는 1,000회 모두 여덟 개를 골랐습니다. 같은 상한에서 국소 강도를 보정값 0.50으로 올리면 평균 선택 수는 \(\mathrm{PC}_{p2}\)가 13.804, \(\mathrm{IC}_{p2}\)가 13.648이었습니다. 상한을 8로 좁히면 두 기준 모두 1,000회 내내 여덟 개를 골랐습니다. 이때는 아홉 개 이상이 처음부터 후보에 없었으므로 개수가 전역 요인 수와 일치해도 전역 요인과 국소 요인을 구별해 냈다고 평가하기 어렵습니다. 국소 강도 0.50에서 상한을 20으로 넓히면 평균 선택 수는 \(\mathrm{PC}_{p2}\)가 13.978, \(\mathrm{IC}_{p2}\)가 13.648이었습니다. 실제 자료에서 상한을 넓혀도 여덟 개를 고른 \(\mathrm{IC}_{p2}\)가 이 실험에서는 국소 신호에도 반응했습니다.

상한 15, 국소 강도 0.50에서 평균 선택 수는 \(\mathrm{ER}\)이 1.481, \(\mathrm{GR}\)이 2.636이었습니다. 국소 요인을 빼면 각각 7.734, 7.965였습니다. 같은 자료에서 고른 수가 크게 달라도 그 수만으로 어떤 전역 요인이나 부문 요인이 선택됐는지 알 수는 없습니다.

\(\mathrm{PC}_{p2}\)처럼 잔차분산에 벌점을 더하는 \(\mathrm{PC}\)형 기준과 \(\mathrm{IC}_{p2}\)처럼 로그 잔차분산을 쓰는 \(\mathrm{IC}\)형 기준이 참요인 수(참 차원)를 고른다는 이론은 강한 요인 모형에 관한 결과입니다. 필요한 적률과 오차 의존에 관한 조건이 성립하고 참 차원이 고정된 유한 상한 안에 있으며 벌점 계수가 \(g\to0\), \(\min(N,T)g\to\infty\)를 만족하면 계열 수와 기간이 늘 때 참 차원을 고를 확률이 1에 가까워집니다 <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00273">Bai and Ng, 2002, 정리 2와 따름정리 1</a>)</cite>. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig03_count_kmax_sim">[그림5-1]</a>은 전역 요인과 국소 요인을 함께 넣은 133개 계열의 유한표본에서 얻었습니다. 이 실험에서 한 전역 요인이 뚜렷하게 작용하는 범위를 소수 계열로 좁히면, 이 요인을 식별할 정보가 패널 전체의 크기에 비례해 늘지는 않을 수 있습니다.

---

## 6. 일부 지표의 변동이 전체 요인 추정에 미치는 영향

### 6.1 소수 계열에 작용하는 요인의 추정오차

주택지표 다섯 개를 모은 자료에 제조업 지표만 추가하면 여러 부문에 공통된 경기 변동을 추정하는 데 쓸 정보는 늘어납니다. 그러나 주택지표 다섯 개에만 나타나는 변동에 관한 정보는 거의 늘지 않습니다. 주택 부문의 건전성을 판단하는 데 중요한 변동도 전체 패널의 주성분에서는 작게 나타날 수 있습니다. 5.2절의 여덟째 전역 요인은 기본 설정에서 모든 계열에 작용합니다. 그 요인에 반응하는 계열 수를 줄인 뒤 요인 수 선택 기준이 몇 개를 고르는지 비교했습니다.

계열이 늘어날 때 각 요인의 적재량 제곱합이 \(N^\alpha\)와 같은 차수로 증가한다고 가정하면, 지수 \(\alpha\)로 요인의 강도를 나타낼 수 있습니다. 여기서 같은 차수란 두 양이 계열 수와 함께 같은 속도로 커진다는 뜻입니다. \(\alpha=1\)이면 제곱합이 계열 수에 비례해 커지고 \(0<\alpha<1\)이면 그보다 느리게 커집니다. Bai와 Ng가 적재량의 정규화, 적률 및 오차 의존에 둔 가정 A와 \(N^{1-\alpha}/T\to0\)가 성립할 때, 참요인을 추정요인의 좌표계에 맞춘 뒤 월별 추정오차의 제곱을 평균한 값에는 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-7">[식 7]</a>의 확률적 상계가 성립합니다 <cite class="article-ref">(<a href="https://arxiv.org/abs/2109.03773v4">Bai and Ng, 2023, 명제 1</a>)</cite>. \(\tilde F\)는 추정요인, \(F H\)는 추정요인의 좌표계에 맞춘 참요인, \(\lVert\cdot\rVert_F\)는 모든 원소 제곱합의 제곱근입니다.

<div class="numbered-equation" id="eq-7">

<div class="equation-body">

$$
\frac{1}{T}\lVert\tilde F-FH\rVert_F^2
  = O_p(N^{-\alpha})+O_p\!\left(\frac{N^{2(1-\alpha)}}{T^2}\right).
$$

</div>

<div class="equation-number">[식 7]</div>

</div>

<a class="display-ref" href="/post/analysis_pca_fredmd/#eq-7">[식 7]</a> 오른쪽의 첫 항은 계열 수가 늘 때 오차가 줄어드는 속도를, 둘째 항은 계열 수와 기간의 상대적 증가 속도가 오차에 미치는 영향을 나타냅니다. 같은 모형에서 공통성분의 제곱오차를 전체 관측칸에 걸쳐 평균하면 \(O_p(1/\min(N,T))\)입니다 <cite class="article-ref">(<a href="https://arxiv.org/abs/2109.03773v4">Bai and Ng, 2023, 명제 3</a>)</cite>. 약한 요인의 방향을 잘 찾지 못해도 그 요인이 거의 작용하지 않는 다수의 계열에서는 적합 오차가 작을 수 있습니다.

한 달의 요인이나 한 계열의 적재량에 신뢰구간을 붙이려면 각각의 추정오차가 어떤 분포를 따르는지 알아야 합니다. 이런 점별 추정량의 정규 극한에는 더 강한 적률 조건과 중심극한 조건, \(\alpha>1/2\)와 대상별 상대 성장률 조건이 따릅니다. 적재량 제곱합이 유계인 \(\alpha=0\)은 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-7">[식 7]</a>의 적용 범위 밖입니다. Onatski는 공통요인의 신호가 고유오차에 비해 충분히 강해지지 않는 모형에서 표본이 커져도 주성분 방향의 추정오차가 사라지지 않을 수 있음을 보였습니다 <cite class="article-ref">(<a href="https://doi.org/10.1016/j.jeconom.2012.01.034">Onatski, 2012</a>)</cite>.

약한 요인은 개수를 고르는 단계에서도 빠질 수 있습니다. 전체 분산에서 차지하는 비중이 \(N^{\alpha-1}\) 차수로 낮아져 벌점보다 빨리 작아지면, 그 방향을 빼서 잃는 설명력이 요인 하나의 벌점보다 작아지기 때문입니다. 모의실험에서 여덟째 요인이 작용하는 범위를 전 계열에서 51개, 19개로 좁혔습니다. 국소 강도 0.50, 658개월, 상한 15에서 \(\mathrm{IC}_{p2}\)의 평균 선택 수는 차례로 13.648, 12.758, 12.668이었습니다. 약한 전역 요인 하나를 놓쳐도 여러 국소 요인을 더 고를 수 있으므로, 평균 선택 수가 8을 넘는다는 결과만으로 여덟 참요인을 모두 되찾았는지 판단할 수 없습니다.

### 6.2 석 달의 충격이 충격 전 요인 공간의 추정에 미치는 영향

한 부문에 약하게 나타나는 변동은 주성분에 충분히 반영되지 않을 수 있습니다. 반대로 일부 지표에서 같은 몇 달에 유난히 큰 값이 관측되면, 그 몇 달의 관측값이 지표 간 공분산과 주성분의 가중치를 좌우할 수 있습니다. 세 번째 실험에서는 2015년 패널에서 구한 전역 적재량과 5.2절에서 보정한 국소 강도로 799개월의 자료를 만들고 추정할 요인 수를 여덟 개로 고정했습니다. 721번째 달부터 일부 계열에 석 달의 충격을 더했습니다. 첫 달에 하락하고 다음 두 달에는 첫 하락 폭의 60%와 30%만큼 각각 반등하는 형태입니다. 계열별 배율은 0.5와 1.5 사이에서 뽑았습니다. 전체 충격 배율 \(M\)의 단위는 충격 전 계열의 모형상 표준편차(1)입니다. 모의 달력의 첫 충격은 2020년 3월에 해당합니다. 8.4절에서는 미국의 실제 자료를 사용해 이 시기 관측값의 처리 방식에 따라 제1주성분 점수의 월별 경로가 어떻게 달라졌는지 비교했습니다.

충격 이후까지 자료를 사용해 구한 요인으로 그 이전의 경기 변동을 다시 추정하면 결과가 얼마나 달라지는지 비교했습니다. 모의실험에서는 네 가지 처리 방법을 비교했습니다. 8.4절의 실제 자료에서도 각 방법을 같은 기호로 표시합니다. C0은 충격을 받은 관측값을 그대로 사용했습니다. C1에서는 각 계열의 중앙값에서 10 IQR을 초과해 떨어진 관측값을 결측 처리한 뒤 여덟 요인으로 결측값 대치를 시도했습니다. 코로나19 기간에만 이상치 문턱을 더 낮추는 C2는 8.4절의 실제 자료에서 다룹니다. C3은 2019년 12월까지 718개월만 사용했습니다. C4는 2020년 3~12월을 제외한 나머지 달의 계열별 평균으로 그 열 달의 값을 대치했습니다. C0, C1, C4의 추정 기간은 799개월입니다. 각 방법에서 수렴한 반복만 사용해 1960년 3월~2019년 12월의 같은 718개월에서 추정 공간과 여덟 참요인의 공간을 비교했습니다. 충격 직전인 2020년 1~2월도 이 비교에서는 제외했습니다. 충격 크기 0에서도 모의자료에는 전역 요인 이외에 부문별 요인과 계열별 고유오차가 들어 있습니다. 이 때문에 추정한 여덟 방향 중 참 전역 요인 공간과 가장 덜 겹치는 방향의 상관은 처음부터 낮을 수 있습니다.

<figure class="pca-fig" id="fig04_shock_threshold_sim"><a href="/images/post/pca_fredmd/fig04_shock_threshold_sim.png" class="pca-zoom" aria-label="[그림6-1] 확대"><img src="/images/post/pca_fredmd/fig04_shock_threshold_sim.png" width="1920" height="1080" loading="lazy" alt="63개 계열에 석 달의 충격을 준 뒤 충격 전에 해당하는 718개월에서 추정 공간과 참 공간을 비교했습니다. 충격 크기 50의 관측값을 그대로 두었을 때 500회 반복의 최소 정준상관 중앙값은 0.058이었습니다."></a><figcaption><span class="display-title">[그림6-1] 석 달의 충격에 따른 충격 이전 월별 요인 공간의 추정 정확도</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">133계열, 799개월의 모의자료에서 63개 계열에 석 달간 충격을 더했습니다. 네 처리 모두 2019년 12월까지 같은 718개월에서 추정 공간과 여덟 참요인 공간의 최소 정준상관을 구했습니다. 선과 띠는 수렴한 반복에서 얻은 상관의 중앙값과 10~90백분위 범위입니다. 각 조건에서 500회 반복했고 10 IQR 조정 이외의 처리는 모두 수렴했습니다. 10 IQR 조정은 충격 크기 0, 3, 5, 8, 10, 13.5, 20, 30, 50에서 각각 500, 500, 500, 500, 499, 498, 252, 328, 364회 수렴했습니다. 세로 점선은 계열별 충격 배율이 1일 때 석 달의 충격이 한 계열 전체 분산의 약 25%를 차지하는 예의 충격 크기 13.5입니다(부록 A.6). 충격 크기마다 새 표본을 뽑았으므로 2019년 말까지만 추정한 결과에도 차이가 있습니다.</span></span><span class="display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2015년 4월 자료에 맞춰 보정한 저자 모의실험.</span></figcaption></figure>

<a class="display-ref" href="/post/analysis_pca_fredmd/#fig04_shock_threshold_sim">[그림6-1]</a>의 모의실험에서는 세 부문의 63개 계열에 같은 달 충격을 줬습니다. 산출과 소득에 관한 지표 17개, 노동시장 지표 32개, 소비와 주문 및 재고에 관한 지표 14개가 그 대상입니다. 이 조건에서 충격 크기별로 자료를 500회씩 생성했습니다. 이상치를 그대로 두면 충격이 없어도 최소 정준상관의 중앙값은 0.132였습니다. 여덟 방향 가운데 참요인 공간과 잘 겹치지 않는 방향이 자주 나왔습니다. 충격 크기를 13.5, 30, 50으로 바꾸면 중앙값은 각각 0.160, 0.100, 0.058이었습니다. 매 반복에서 같은 모의자료에 충격을 넣은 경우와 넣지 않은 경우의 최소 정준상관 차이도 구했습니다. 그 차이의 중앙값은 차례로 +0.021, −0.020, −0.073이었습니다. 충격을 키울 때 상관이 일률적으로 낮아지지는 않았습니다. 크기 50의 0.058은 반복마다 가장 덜 겹친 방향의 상관을 골라 500개 상관의 중앙값을 낸 결과입니다. 나머지 일곱 방향이 얼마나 정확했는지는 이 수치에 나타나지 않습니다.

같은 반복에서 충격 전 관측값은 그대로였지만 이상치를 조정하지 않은 경우에도 과거의 요인 공간을 다시 추정한 결과가 달라졌습니다. 월별 점수에 쓰는 가중치를 충격 이후까지 포함한 799개월 전체로 추정했기 때문입니다. 충격을 준 석 달의 제1주성분 점수 제곱합을 799개월 전체의 점수 제곱합으로 나눠, 점수의 변동이 그 석 달에 얼마나 집중됐는지 계산했습니다. 반복별 비중의 중앙값은 충격이 없을 때 0.24%, 크기 13.5에서 46.61%, 크기 50에서 95.63%였습니다. 나머지 796개월의 값이 그대로여도 석 달 동안 여러 지표가 같은 방향으로 크게 움직이면 계열 사이의 공분산이 달라집니다.

점수가 석 달에 집중됐다는 사실만으로는 지표들이 충격에 반응한 방향이 원래의 전역 요인들로 표현되는 방향인지 알 수 없습니다. 이를 구별하기 위해 충격 크기 50에서 계열마다 충격 배율과 여덟 전역 요인의 적재량을 모두 충격 후 표준편차로 나눴습니다. 이렇게 척도를 맞춘 충격 방향을 여덟 전역 요인의 적재 공간에 투영했습니다. 충격 방향의 전체 제곱길이 중 공간 밖에 남은 비율은 500회 반복에서 중앙값이 0.580이었습니다.

0.580은 충격이 향한 방향에 관한 비율입니다. 적재 공간 밖에 남은 충격이 전체 관측칸에서 어느 정도 크기였는지 재려면, 계열별 방향뿐 아니라 충격이 얼마나 컸고 몇 달이나 지속됐는지도 반영해야 합니다. 시간벡터 \(p\)에는 하락과 두 달의 반등을 넣고 나머지 달에는 0을 넣습니다. 벡터 \(w\)는 계열별 충격 배율이며 충격을 받지 않은 계열의 값은 0입니다. \(b\)를 여덟 전역 요인에 곱할 계수 벡터로 놓습니다. 충격 방향이 전역 적재 벡터의 선형결합이어서 \(w=\Lambda b\)라고 쓸 수 있으면, 충격 \(Mp w^{\prime}\)를 더한 전역 신호는 \((F+Mp b^{\prime})\Lambda^{\prime}\)입니다. 이 경우 월별 요인 경로가 달라져도 계열 방향의 적재 공간은 유지됩니다. 실험에서는 계열마다 충격에서 시간평균을 빼고 충격 후 표준편차로 나눈 뒤 적재 공간 안팎의 성분으로 나눴습니다. 공간 밖에 남은 충격을 제곱해 799개월과 133계열 전체에서 평균한 값의 반복별 중앙값은 \(M=13.5\)에서 0.065, \(M=50\)에서 0.217이었습니다.

10 IQR 조정에서는 첫 달의 큰 하락만 이상치로 걸러지고 이후의 작은 반등은 남을 수 있습니다. 충격 크기 13.5에서 500회 모두에 대해 이상치로 표시된 칸을 셌습니다. 반복별 개수의 중앙값은 799개월 전체에서 32개, 처음 하락한 달에 31개, 뒤의 두 달을 합쳐 0개였습니다. 표시한 칸을 비운 뒤 대치하는 계산은 이 중 498회에서 수렴했습니다. 크기 50에서는 수렴한 364회에서 최소 정준상관의 중앙값이 0.134, 석 달 집중도의 중앙값이 19.55%였습니다. 미조정 결과의 중앙값에는 500회 모두가 들어가지만 조정 결과의 중앙값은 수렴한 364회에서 구했습니다. 미수렴 반복의 추정 정확도는 평가할 수 없었습니다. 충격 대상을 108계열로 넓히고 크기를 20으로 두자 조정은 14/500회에서만 수렴했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig04_shock_threshold_sim">[그림6-1]</a>의 10 IQR 곡선에서 각 점을 구하는 데 쓰인 반복 수는 이처럼 충격 크기에 따라 다릅니다.

어떤 관측값을 결측으로 처리했는지는 결과에 적용할 이론도 바꿉니다. Jin, Miao와 Su는 어떤 칸이 비는지 무작위로 정해진다고 가정하고 빈칸과 요인 추정을 번갈아 갱신하는 기대–최대화(expectation–maximization, EM) 추정량의 분포를 분석했습니다 <cite class="article-ref">(<a href="https://doi.org/10.1016/j.jeconom.2020.08.002">Jin, Miao and Su, 2021</a>)</cite>. Xiong과 Pelger는 계열의 시작이나 끝에 빈칸이 몰린 자료를 다루면서 관측 패턴이 요인 및 오차와 독립이라는 가정, 두 계열이 동시에 관측되는 비율 등에 조건을 둡니다 <cite class="article-ref">(<a href="https://arxiv.org/abs/1910.08273v6">Xiong and Pelger, 2023</a>)</cite>. 이 실험의 10 IQR 조정에서는 관측값의 크기가 어느 칸을 비울지 결정합니다. 이처럼 극단값을 골라 비운 자료에는 무작위 또는 독립적인 결측을 전제로 한 결과를 그대로 적용하기 어렵습니다. 실제 FRED-MD에서는 처음부터 관측되지 않은 칸과 이상치로 판정해 비운 칸을 구분해 집계했습니다.

---

## 7. 2015년 미국 자료에서 여덟 주성분이 설명한 변동

### 7.1 원자료의 변경과 결측값 추정

모의실험에서는 추정한 월별 경로와 참요인을 직접 비교할 수 있었습니다. 실제 미국 경제에서는 참요인을 관측할 수 없으므로 McCracken과 Ng가 발표한 여덟 요인의 설명력과 각 요인이 주로 설명한 지표를 비교 기준으로 삼았습니다. 현재 공개된 2015년 4월판은 1959년 1월부터 2015년 3월까지 675개월에 걸쳐 미국 경제지표 133개의 관측값을 담고 있습니다 <cite class="article-ref">(<a href="https://www.stlouisfed.org/research/economists/mccracken/fred-databases">세인트루이스 연방준비은행, FRED-MD</a>)</cite>.

선행연구가 사용한 134개 계열 가운데 빠진 것은 산업주가지수(S&P: indust)입니다. 연은은 2024년 4월부터 모든 빈티지에서 이 계열을 소급 삭제했습니다 <cite class="article-ref">(<a href="https://files.stlouisfed.org/files/htdocs/uploads/fredmdchanges0324.pdf">세인트루이스 연방준비은행, 2024</a>)</cite>. S&P 500 지수, 배당수익률, 주가수익비율은 남아 있습니다. 삭제된 열 뒤에 있었던 지표는 열 번호가 하나씩 앞당겨졌습니다. 두 자료에서 각 주성분이 어느 지표의 변동을 많이 설명했는지 비교할 때는 계열 이름과 변환 코드를 확인해 같은 지표끼리 연결했습니다.

각 계열에 연은이 권고한 차분이나 로그 등의 변환을 적용한 뒤 1960년 3월~2014년 12월의 658개월을 사용했습니다. 1960년 1~2월의 값은 3월 차분값을 계산하는 데 쓰였습니다. 133개 계열과 658개월을 곱한 87,514개 칸 가운데 변환 뒤 이미 비어 있던 칸은 852개였습니다. 같은 기간의 중앙값과 사분위범위로 이상치를 판정하면 76개가 더 비었습니다. 비차입준비금(NONBORRES)에서는 14개, 세인트루이스 연은의 조정 본원통화(AMBSL)에서는 8개, 실효 연방기금금리(FEDFUNDS)에서는 7개가 이상치로 분류됐습니다.

원래의 빈칸과 이상치로 비운 칸은 EM 방식으로 추정했습니다 <cite class="article-ref">(<a href="https://www.princeton.edu/~mwatson/papers/Stock_Watson_JBES_2002.pdf">Stock and Watson, 2002b</a>)</cite>. 먼저 계열별 평균으로 빈칸을 채운 행렬을 표준화해 주성분을 구했습니다. 이 주성분이 설명하는 공통성분을 원래 단위로 되돌리고 빈칸의 값만 갱신했습니다. 빈칸을 새 값으로 채울 때마다 계열별 평균과 표준편차도 다시 구했습니다. 그 값으로 표준화한 행렬에서 주성분과 적재량을 다시 추정했습니다. 처음부터 관측값이 있던 칸은 이 과정에서도 원래 값을 유지했습니다.

어떤 요인 수가 선택되는지 비교한 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서는 반복할 때마다 요인 수도 다시 골랐습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-7-1">[표7-1]</a>에서는 선행연구가 발표한 여덟 주성분의 설명력과 비교하기 위해 처음부터 요인 수를 여덟 개로 고정했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig05_scree_2015">[그림7-1]</a>과 <a class="display-ref" href="/post/analysis_pca_fredmd/#fig06_group_mr2_2015">[그림7-2]</a>에도 이때 완성한 행렬을 썼습니다. 10 IQR 조정을 적용한 이 고정 8요인 추정은 23회 만에 수렴했습니다. 마지막 두 단계 사이 공통성분 변화량의 제곱합을 직전 공통성분의 제곱합으로 나눈 값은 약 \(9.44\times10^{-7}\)로, 수렴 기준 \(10^{-6}\) 이하였습니다.

### 7.2 전체 분산과 개별 지표에서 재현된 설명력

앞 \(k\)개 주성분이 계열 \(i\)의 분산을 얼마나 설명하는지 그 비율을 \(R_i^2(k)\)로 나타냅니다. 앞선 주성분들로 설명한 비율에 마지막 주성분이 더한 몫을 한계 설명력(marginal \(R^2\))이라고 합니다. 빈칸을 채우고 각 열을 표준화한 패널에서 한 주성분의 한계 설명력을 전 계열에 걸쳐 평균하면, 해당 주성분의 고윳값을 전체 고윳값의 합으로 나눈 비중과 같습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-7-1">[표7-1]</a>의 ‘8요인 총설명력’은 앞 여덟 주성분의 비중을 더한 값입니다. 그 아래 여덟 행에는 각 주성분이 설명한 비중을 하나씩 표시했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-8">[식 8]</a>에서 \(V(0)\)은 주성분을 하나도 남기지 않았을 때의 칸당 평균 잔차제곱이고 \(R_T^2(8)\)은 여덟 주성분의 총설명력입니다.

<div class="numbered-equation" id="eq-8">

<div class="equation-body">

$$
mR_i^2(k)=R_i^2(k)-R_i^2(k-1),\qquad
mR^2(k)=\frac{1}{N}\sum_{i=1}^N mR_i^2(k)=\frac{\mu_k}{V(0)},\qquad
R_T^2(8)=\sum_{k=1}^8 mR^2(k).
$$

</div>

<div class="equation-number">[식 8]</div>

</div>

<table class="pca-table pca-wp" id="pca-table-7-1"><caption class="display-title">[표7-1] McCracken과 Ng의 2015년 발표와 공개 빈티지 재추정에서 얻은 요인 수와 설명력</caption><thead><tr><th scope="col">비교 항목</th><th scope="col">선행연구 (134개 계열)</th><th scope="col">재추정 (133개 계열)</th><th scope="col">재추정값 − 선행연구값</th></tr></thead><tbody><tr><th scope="row">선택한 요인 수</th><td>조정 8개<br>미조정 9개</td><td>조정 8–15개 (수렴 10/10, 미수렴 0, 상한 도달 2건)<br>미조정 8–15개 (수렴 10/10, 미수렴 0, 상한 도달 3건)</td><td>해당 없음</td></tr><tr><th scope="row">8요인 총설명력</th><td>0.476</td><td>0.484</td><td>+0.008</td></tr><tr><th scope="row">1번 축 한계 설명력</th><td>0.159</td><td>0.163</td><td>+0.004</td></tr><tr><th scope="row">2번 축 한계 설명력</th><td>0.069</td><td>0.070</td><td>+0.001</td></tr><tr><th scope="row">3번 축 한계 설명력</th><td>0.066</td><td>0.065</td><td>−0.001</td></tr><tr><th scope="row">4번 축 한계 설명력</th><td>0.051</td><td>0.054</td><td>+0.003</td></tr><tr><th scope="row">5번 축 한계 설명력</th><td>0.041</td><td>0.043</td><td>+0.002</td></tr><tr><th scope="row">6번 축 한계 설명력</th><td>0.036</td><td>0.036</td><td>0.000</td></tr><tr><th scope="row">7번 축 한계 설명력</th><td>0.029</td><td>0.027</td><td>−0.002</td></tr><tr><th scope="row">8번 축 한계 설명력</th><td>0.024</td><td>0.026</td><td>+0.002</td></tr></tbody></table>

<p class="pca-note display-note"><span class="note-label">주:</span> <span class="note-text">첫 행은 McCracken과 Ng가 보고한 선택 수와 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 처리별 선택 범위입니다. 나머지 행의 재추정값은 10 IQR 조정 뒤 요인 수를 여덟 개로 고정해 구한 분산 비율입니다. 차이는 재추정값에서 발표값을 뺀 뒤 소수 셋째 자리까지 반올림했습니다. 논문의 축별 표시값 합은 0.475이고 별도로 보고된 총설명력은 0.476입니다.</span></p>
<p class="pca-note display-source">출처: McCracken and Ng (2015)의 표 1과 3절. 재추정값은 세인트루이스 연방준비은행 FRED-MD 2015년 4월 빈티지로 저자 계산.</p>

여덟 축의 총설명력은 공개 자료에서 0.484, 선행연구에서 0.476이었습니다. 반올림한 두 값의 차이는 0.8%포인트입니다. 개별 축도 같은 지표를 설명했는지 확인하기 위해, 축마다 한계 설명력 상위 10개 계열을 골라 McCracken과 Ng의 표 1에서 순서가 같은 축과 대조했습니다. 겹친 계열은 차례로 10/10, 9/10, 10/10, 8/10, 8/10, 10/10, 0/9, 2/10이었습니다. 분모는 선행연구가 고른 상위 10개 가운데 현재 공개 파일에서도 확인되는 계열 수입니다. 원래 일곱째 축의 1위 계열은 공개 파일에 없어 분모가 9입니다. 축 번호가 달라도 짝지을 수 있도록 하고 여덟 쌍을 통틀어 겹치는 계열 수가 가장 많아지도록 대응시키자, 재추정한 일곱째 축은 선행연구의 여덟째와 9/10, 재추정한 여덟째 축은 선행연구의 일곱째와 6/9가 겹쳤습니다. 뒤쪽 두 축의 순서가 달라진 원인까지 이 한 계열의 삭제로 돌릴 수는 없습니다.

여덟 요인의 설명력은 개별 지표마다 달랐습니다. 선행연구는 설명력이 0.5를 넘는 계열을 68개, 0.25와 0.5 사이인 계열을 27개로 보고했습니다. 고유성분이 변동의 90%를 설명한다고 보고한 계열은 22개였습니다 <cite class="article-ref">(<a href="https://doi.org/10.20955/wp.2015.012">McCracken and Ng, 2015</a>)</cite>. 원문은 90%에 경곗값을 포함했는지, 비율을 반올림했는지 밝히지 않았습니다. 공개 파일에서는 설명력이 0.5 초과인 계열이 67개, 0.25 이상 0.5 이하인 계열이 30개, 고유성분 비중이 90% 이상인 계열이 17개였습니다. 마지막 범주는 여덟 요인의 설명력이 0.10 이하인 계열입니다. 설명력이 0.10 초과 0.25 미만인 계열은 세 범주 어디에도 들지 않습니다. 선행연구의 분모는 134개, 재추정의 분모는 133개 계열입니다.

### 7.3 같은 자료에서 아홉째 축의 이득과 벌점을 비교한 결과

<a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-7-1">[표7-1]</a>에서는 요인 수를 여덟 개로 고정한 설명력이 발표값과 비슷했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>처럼 요인 수까지 자료에서 고르면 상한에 따라 아홉 개 이상이 선택되기도 했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서는 상한을 바꿀 때마다 빈칸의 추정값까지 달라질 수 있습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig05_scree_2015">[그림7-1]</a>에서는 여덟 요인으로 빈칸을 채운 하나의 행렬을 사용했습니다. 이렇게 하면 아홉째 주성분이 추가로 설명하는 분산을 고정해 놓고 상한에 따라 아홉째가 후보에 드는지와 선택 문턱이 얼마나 달라지는지를 따로 확인할 수 있습니다.

<figure class="pca-fig" id="fig05_scree_2015"><a href="/images/post/pca_fredmd/fig05_scree_2015.png" class="pca-zoom" aria-label="[그림7-1] 확대"><img src="/images/post/pca_fredmd/fig05_scree_2015.png" width="1920" height="1080" loading="lazy" alt="여덟 요인으로 빈칸을 채운 같은 자료에서 PCp2는 상한이 8개와 9개일 때 각각 8개를, 상한이 20개일 때 15개를 골랐습니다."></a><figcaption><span class="display-title">[그림7-1] 같은 2015년 자료에서 비교한 주성분별 설명력과 \(\mathrm{PC}_{p2}\)의 선택 문턱</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">133계열, 658개월에 10 IQR 조정을 적용하고 요인 수를 여덟 개로 고정해 결측값을 채웠습니다. 막대는 각 주성분이 전체 분산에서 차지하는 비중(%)입니다. 수평선은 \(\mathrm{PC}_{p2}\)의 상한별 문턱을 요인 0개일 때의 칸당 평균 잔차제곱으로 나눠 백분율로 표시한 값입니다. 각 선은 해당 탐색 상한에서 끝납니다.</span></span><span class="display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2015년 4월 빈티지로 저자 계산.</span></figcaption></figure>

아홉째 축은 전체 분산의 2.112%(비율 0.02112)를 설명합니다. 상한이 아홉 개일 때 같은 척도로 환산한 \(\mathrm{PC}_{p2}\)의 문턱은 0.02187로 아홉째 축의 설명력보다 높습니다. 상한을 스무 개로 늘리면 문턱은 0.01445로 낮아지고 열다섯째 축까지 선택됩니다. 상한이 여덟 개일 때 문턱은 0.02280이고 아홉째 축은 비교 대상에서 빠집니다. 같은 행렬에서 아홉째 주성분의 설명력은 그대로입니다. 상한을 바꾸면 아홉째 주성분을 비교할 수 있는지와 이를 선택하는 데 필요한 설명력이 달라집니다.

여덟째 주성분을 추가할 때 선택 기준값이 얼마나 낮아지는지는 어느 칸에서 잔차를 평가하는지에 따라서도 달랐습니다. 상한을 8로 고정하고 전체 87,514칸의 잔차제곱을 평균한 경우와 이상치 조정 뒤 값이 남은 86,586칸에서만 평균한 경우를 비교했습니다. 7요인 모형의 기준값에서 8요인 모형의 기준값을 뺀 차이는 \(\mathrm{IC}_{p2}\)가 전체 칸에서 0.00488, 관측칸에서 0.00345였고 \(\mathrm{PC}_{p2}\)는 각각 0.00314, 0.00239였습니다. 네 경우 모두 8요인 모형의 기준값이 7요인 모형보다 낮았습니다. 이 차이는 두 후보 사이의 우열만 가려 줍니다. 전체 최솟값을 찾으려면 0부터 상한까지 모든 후보의 기준값을 비교해야 합니다.

### 7.4 지표군별 설명력과 축의 경제적 이름

여덟 축이 함께 설명한 분산이 선행연구와 비슷해도 어느 축에 생산이나 고용이라는 이름을 붙일지는 별개의 문제입니다. 제1주성분이 설명한 분산의 비율이 가장 높은 개별 지표 세 개는 모두 고용지표였습니다. 부문마다 지표 수가 다르므로, 부문 안에서 지표별 한계 설명력을 같은 가중치로 평균했을 때도 노동시장이 앞서는지 비교했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig06_group_mr2_2015">[그림7-2]</a>는 회전하기 전 여덟 주성분에서 구한 부문별 평균입니다.

<figure class="pca-fig" id="fig06_group_mr2_2015"><a href="/images/post/pca_fredmd/fig06_group_mr2_2015.png" class="pca-zoom" aria-label="[그림7-2] 확대"><img src="/images/post/pca_fredmd/fig06_group_mr2_2015.png" width="1920" height="1080" loading="lazy" alt="회전 전 주성분에서 지표군별 평균 한계 설명력은 제1주성분의 산출과 소득이 0.360, 셋째 주성분의 물가가 0.325, 여덟째 주성분의 주식시장 세 계열이 0.275였습니다."></a><figcaption><span class="display-title">[그림7-2] 여덟 주성분이 지표군별로 추가 설명한 분산 비율</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">133계열, 658개월에 10 IQR 조정을 적용하고 여덟 요인으로 결측값을 채웠습니다. 열은 왼쪽부터 회전 전 제1주성분에서 제8주성분까지 순서대로 놓았습니다. 각 칸은 해당 지표군 안에서 계열별 한계 설명력을 같은 가중치로 평균해 소수 둘째 자리까지 나타낸 값입니다. 각 열의 주성분 이름 아래 숫자는 133개 전 계열의 분산 합에서 그 주성분이 설명한 비중이며 계열별 한계 설명력의 평균과 같습니다. 열 아래에는 지표군별 평균이 가장 높은 부문을 표시하고 2위의 평균이 1위의 80% 이상이면 두 부문을 함께 적었습니다.</span></span><span class="display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2015년 4월 빈티지로 저자 계산.</span></figcaption></figure>

제1주성분의 한계 설명력은 ‘산출과 소득’ 지표군에서 평균 0.360으로 가장 높았습니다. ‘노동시장’은 0.256, ‘주택’은 0.249였습니다. 개별 지표로 돌아가면 상위 세 계열은 재화생산업 고용(USGOOD), 비농업 부문 고용(PAYEMS), 제조업 고용(MANEMP)이었습니다. 제1주성분이 설명한 분산의 비율을 부문별로 평균했을 때 ‘산출과 소득’이 가장 높아서 제1주성분에 그 이름을 붙였습니다.

같은 방식으로 부문별 평균을 비교하면 둘째 축에서는 ‘금리와 환율’, 셋째 축에서는 ‘물가’가 가장 높았습니다. 넷째 축에서는 ‘주택’이 0.197로 가장 높았지만 ‘금리와 환율’도 0.178이었습니다. 2위의 평균이 1위 평균의 80% 이상이어서 <a class="display-ref" href="/post/analysis_pca_fredmd/#fig06_group_mr2_2015">[그림7-2]</a>에는 두 부문의 이름을 함께 적었습니다. 여섯째 축에서도 ‘소비, 주문 및 재고’의 평균은 0.087, ‘산출과 소득’은 0.086으로 가까워 두 이름이 함께 붙었습니다. 여덟째 축에서 ‘주식시장’의 0.275는 공개 파일에 남은 주식시장 세 계열의 평균입니다. 이런 부문명은 해당 주성분이 어떤 지표의 변동을 많이 설명했는지 나타냅니다. 예컨대 제1주성분에서 생산을 외생적으로 움직인 충격을 식별하려면 적재량이나 설명력과 별개의 근거가 필요합니다.

---

## 8. 추정 기간과 자료 개정에 따른 결과의 차이

### 8.1 이상치 판정 기간과 요인 수 선택 기준

<a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>과 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-7-1">[표7-1]</a>의 재추정에서는 McCracken과 Ng가 쓴 기간을 그대로 유지했습니다. 2015년 4월 빈티지에서 이상치 판정 기간을 넓히면 같은 달의 관측값에도 새로 구한 중앙값과 사분위범위가 적용됩니다. 추정 기간까지 넓히면 공분산을 계산하는 데 쓰는 달도 늘어납니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ①~⑤는 같은 2015년 4월판 안에서 바꾼 조건입니다. ⑥은 현재 보관된 2015년 4월판과 2026년 10월판에서 같은 과거 기간을 대조한 결과입니다. ⑦과 ⑧에서는 2026년 10월판 하나로 표본 종료월 또는 코로나19 시기의 관측값 처리 방법을 바꿨습니다.

<a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>에서 이상치 처리 여부에 따라 \(\mathrm{PC}_{p2}\)의 선택이 달라진 것은 상한이 9인 경우였습니다. 조정했을 때는 8개, 그대로 두었을 때는 9개가 선택됐습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ④에서는 추정 기간을 658개월로 유지하되 이상치 판정에만 1959년 3월~2015년 3월의 긴 구간을 사용했습니다. 10개 명세 모두 수렴했고 선택 수는 8~15개였습니다.

<a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ③에서는 추정 기간도 1959년 3월~2015년 3월의 673개월로 늘렸습니다. 1960년 이전에 비어 있던 주택허가 통계와 2015년 초 아직 발표되지 않은 자료를 포함해 이상치 조정 전 결측칸이 970개였습니다. 연은 코드의 기본값인 로그형 기준과 상한 8에서 여덟 개가 선택됐고 앞 여덟 축의 설명력은 0.481이었습니다. 658개월 표본에서 같은 기준과 상한을 적용한 값은 0.484였습니다. 두 경우는 추정 기간과 이상치 판정 기간이 모두 달라 어느 쪽이 설명력 차이를 낳았는지 이 비교만으로는 알 수 없습니다.

<table class="pca-table pca-sensitivity" id="pca-table-8-1"><caption class="display-title">[표8-1] 표본과 자료 판본, 선택 기준에 따른 요인 수와 앞 여덟 주성분의 누적 설명력</caption><thead><tr><th scope="col">자료와 추정 조건</th><th scope="col">요인 수 선택과 수렴 여부</th><th scope="col">앞 여덟 주성분의 누적 설명력</th></tr></thead><tbody><tr><th scope="row">① 기본 표본에서 이상치 조정</th><td>8–15개 (수렴 10/10, 미수렴 0, 상한 도달 2건)</td><td>0.484–0.485</td></tr><tr><th scope="row">② 기본 표본에서 이상치 미조정</th><td>8–15개 (수렴 10/10, 미수렴 0, 상한 도달 3건)</td><td>0.481–0.482</td></tr><tr><th scope="row">③ 연은 코드의 기본 표본 (\(\mathrm{IC}_{p2}\), 상한 8개)</th><td>8개 (수렴 1/1, 미수렴 0, 상한 도달 1건)</td><td>0.481</td></tr><tr><th scope="row">④ 이상치 판정 기간만 연장</th><td>8–15개 (수렴 10/10, 미수렴 0, 상한 도달 2건)</td><td>0.483–0.485</td></tr><tr><th scope="row">⑤ \(\mathrm{PC}\)형과 \(\mathrm{IC}\)형 × 벌점 3종 × 상한 8종</th><td>6–20개 (수렴 47/48, 미수렴 1, 상한 도달 21건)</td><td>0.481–0.485</td></tr><tr><th scope="row">⑥ 두 빈티지에 공통인 117개 계열</th><td>2015년 4월판: 7–15개 (수렴 10/10, 미수렴 0, 상한 도달 1건)<br>2026년 10월판: 7–15개 (수렴 10/10, 미수렴 0, 상한 도달 1건)</td><td>2015년 4월판: 0.486–0.488<br>2026년 10월판: 0.489–0.490</td></tr><tr><th scope="row">⑦ 2026년 10월판에서 표본 종료월 변경</th><td>2014년 12월까지: 8–11개 (수렴 3/3, 미수렴 0, 상한 도달 1건)<br>2019년 12월까지: 7–11개 (수렴 3/3, 미수렴 0, 상한 도달 1건)<br>2026년 9월까지: 7–13개 (수렴 3/3, 미수렴 0, 상한 도달 1건)</td><td>2014년 12월까지: 0.481–0.482<br>2019년 12월까지: 0.475–0.478<br>2026년 9월까지: 0.491–0.500</td></tr><tr><th scope="row">⑧ 2026년 10월판에서 코로나19 시기 처리 변경</th><td>C0: 대치 수렴, \(\mathrm{PC}_{p2}\) 15개, \(\mathrm{IC}_{p2}\) 9개<br>C1: 대치 수렴, \(\mathrm{PC}_{p2}\) 12개, \(\mathrm{IC}_{p2}\) 8개<br>C2: 대치 미수렴으로 두 기준 모두 산출 보류<br>C3: 대치 수렴, \(\mathrm{PC}_{p2}\) 11개, \(\mathrm{IC}_{p2}\) 8개<br>C4: 대치 수렴, \(\mathrm{PC}_{p2}\) 11개, \(\mathrm{IC}_{p2}\) 8개</td><td>C0: 0.519<br>C1: 0.500<br>C2: 산출 보류<br>C3: 0.476<br>C4: 0.470</td></tr></tbody></table>

<p class="pca-note display-note"><span class="note-label">주:</span> <span class="note-text">①~⑤는 2015년 4월 빈티지를 사용했습니다. ①과 ②의 기본 표본은 1960년 3월~2014년 12월, ③의 연은 코드 기본 표본은 1959년 3월~2015년 3월입니다. ①과 ②의 20개 명세는 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>과 같습니다. ⑥은 두 빈티지가 같은 658개월을 포함하도록 맞췄습니다. ⑦과 ⑧은 2026년 10월 빈티지입니다. ①~⑦의 선택 범위와 상한 도달 횟수는 수렴한 \(\mathrm{PC}\)형과 \(\mathrm{IC}\)형 명세로 계산했습니다. 누적 설명력은 각 명세에서 실제 선택한 수와 별개로 앞 여덟 축이 설명한 분산의 비율입니다. ⑦은 \(\mathrm{PC}_{p2}\)에 상한 8과 15, \(\mathrm{IC}_{p2}\)에 상한 15를 적용했습니다. ⑧은 C0(미조정), C1(10 IQR 조정), C2(2020년 3월~2021년 6월은 5 IQR, 다른 달은 10 IQR), C3(2019년 말까지), C4(2020년 3~12월을 그 기간 밖의 계열별 평균으로 대치)를 비교합니다. 여덟 요인으로 결측값 대치가 수렴한 경우에만 같은 자료에서 상한 15로 선택 수를 계산했습니다.</span></p>
<p class="pca-note display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2015년 4월 및 2026년 10월 빈티지로 저자 계산.</p>

2015년 자료에서 \(\mathrm{PC}\)형과 \(\mathrm{IC}\)형 각각에 세 가지 벌점과 여덟 가지 상한을 조합한 결과가 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ⑤입니다. 48개 명세 가운데 47개가 수렴해 6–20개를 골랐고 그중 21개는 상한에 닿았습니다. 잔차분산에 세 번째 규격의 벌점을 더하는 \(\mathrm{PC}_{p3}\)의 상한이 25개일 때는 50회 안에 수렴하지 않았습니다. 이 48개 명세와 별도로 5.2절의 비율 기준 \(\mathrm{ER}\)과 \(\mathrm{GR}\)을 같은 자료에 적용했을 때는 각각 여덟 상한 모두 1개를 골랐습니다. 자료와 추정 기간을 같게 두어도 새 요인이 설명하는 변동을 어떤 기준으로 평가하느냐에 따라 선택 수가 달라집니다.

### 8.2 같은 658개월을 두 빈티지에서 비교한 결과

과거의 경제를 기술하는 요인도 통계가 개정되면 달라질 수 있습니다. 2014년까지의 같은 기간에 대해 2015년 4월 파일(133계열)과 2026년 10월 파일(126계열)을 비교했습니다. 두 파일에서 이름이 같은 117개 계열은 변환 코드도 모두 같았습니다. 2015년 파일에만 있는 이름 16개 가운데 일곱 개는 2016년 6월 공급관리협회(ISM)의 요청으로 빠진 지표입니다 <cite class="article-ref">(<a href="https://files.stlouisfed.org/files/htdocs/fred-databases/fredmdchanges.pdf">세인트루이스 연방준비은행, 계열 변경 기록</a>)</cite>. 2026년 파일에만 있는 이름은 9개였습니다.

두 빈티지에서 공통 117개 계열과 1960년 3월~2014년 12월의 같은 기간을 남기자 각각 10개 명세가 모두 수렴해 7–15개를 골랐습니다. 앞 여덟 축의 총설명력도 2015년 파일에서 0.486–0.488, 2026년 파일에서 0.489–0.490으로 가까웠습니다. 설명한 분산의 비중이 비슷하다는 사실만으로는 두 빈티지의 주성분 점수가 같은 달에 함께 오르내렸는지 알 수 없습니다. 두 빈티지에서 구한 앞 여덟 점수 시계열을 같은 달끼리 비교했습니다. 요인을 7개 고른 명세에서도 결측값을 대치한 행렬에서 여덟 점수 시계열을 구해 비교 차원을 맞췄습니다.

\(\mathrm{PC}_{p2}\)의 상한이 20인 명세에서는 두 빈티지의 월별 요인 공간이 가장 잘 겹치는 방향에서 정준상관이 0.9999, 가장 덜 겹치는 방향에서 0.394였습니다. 열 개 명세 쌍에서 여덟 개씩 구한 정준상관 80개 전체의 범위는 0.3941~0.9999였습니다. 명세마다 가장 작은 값 하나씩을 취하면 그 10개 값의 범위는 0.394~0.973이었습니다. 정준상관으로는 각 빈티지에서 첫째나 둘째로 추정된 주성분이 순서대로 대응하는지 알 수 없습니다. 개별 주성분을 비교할 때는 두 빈티지에서 구한 월별 점수 시계열을 일대일로 짝지어 절대상관의 합이 가장 큰 조합을 골랐습니다. 열 가지 명세 쌍 전체에서 그렇게 짝지은 두 시계열 사이의 절대상관은 가장 낮은 경우 0.397이었습니다. 두 빈티지에서 선택된 요인 수의 범위와 총설명력이 비슷해도 개별 주성분의 월별 점수는 이처럼 다르게 움직일 수 있습니다.

이 비교는 어떤 지표를 같은 계열로 연결하는지에도 민감합니다. 연은의 변경 기록에는 생산자물가 네 계열, 본원통화, 달러 지수의 대체 관계와 소비자물가 두 계열의 계절조정 방식 변경이 기록돼 있습니다 <cite class="article-ref">(<a href="https://www.stlouisfed.org/-/media/project/frbstl/stlouisfed/research/fred-md/fredmdchanges0324.pdf?sc_lang=en&amp;hash=4CC75807566F1F6F1BCC7FB312484BA0">세인트루이스 연방준비은행, 2024</a>)</cite>. 서로 대체된 여섯 쌍까지 연결한 123계열에서는 명세마다 여덟 정준상관의 최솟값을 구했습니다. 열 개 명세에서 얻은 최솟값의 범위는 0.960–0.982였습니다. 계절조정 방식이 바뀐 소비자물가 두 쌍까지 연결한 125계열에서는 0.956–0.981이었습니다. 계열을 잇는 규칙을 바꾸면 두 빈티지에서 비교하는 지표의 구성도 달라집니다.

### 8.3 한 빈티지 안에서 표본 종료월을 늦춘 결과

빈티지를 2026년 10월 자료로 고정하고 추정 종료월을 늦추면 표본에 들어오는 기간의 영향을 비교할 수 있습니다. 변환 뒤 결측률이 10% 이하인 마지막 달은 2026년 9월이었습니다. 이달에는 126개 중 12개 값이 비어 있었습니다. 1960년 3월에 시작해 2014년 말, 2019년 말, 2026년 9월에서 각각 끝낸 표본에서 상한 15의 \(\mathrm{PC}_{p2}\)는 차례로 11개, 11개, 13개를 골랐습니다. \(\mathrm{IC}_{p2}\)는 같은 순서로 8개, 7개, 7개였습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ⑦은 세 종료월 모두에서 2026년 10월에 읽을 수 있던 수정 자료를 사용합니다. 과거 시점의 전망을 평가하려면 그때 이용할 수 있었던 빈티지가 필요합니다. 주영민이 소개한 거시예측 모형 MACROCAST는 FRED-MD의 당시 판본으로 미국 경제지표를 예측하고 그 후의 실제 값과 비교한 사례입니다 <cite class="article-ref">(<a href="/post/recent-research-econometrics/#ko-s6-3">주영민, 2026, 6절</a>)</cite>.

세 종료월의 결과가 다른 시점에도 나타나는지 확인하기 위해 같은 빈티지에서 표본을 한 달씩 늘렸습니다. 초기의 짧은 구간에는 관측값이 부족한 계열이 있어 먼저 각 계열에서 값이 있는 달이 얼마나 되는지 확인했습니다. 시작월부터 그 종료월까지 값이 있는 달이 60개월 이상이고 동시에 전체 달의 3분의 1 이상인 계열을 남겼습니다. 종료월에 따라 122–126개 계열이 남았습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 세 종료월에는 모두 126개였습니다. 이 월별 비교에는 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a> ⑦의 세 명세에 고윳값 비율 기준 \(\mathrm{ER}\)(상한 15)을 더했습니다. 1970년 1월부터 센 681개 종료월 중 254개에서는 이상치를 거른 뒤 유가 변동값이 모두 같아 유가를 표준화할 수 없었습니다. 이 254개 구간에서는 네 가지 명세 모두 추정을 시작할 수 없었습니다. 남은 427개 중 363개에서는 네 명세 모두 수렴했고 64개에서는 일부가 50회 안에 수렴하지 않았습니다. 유가를 제외해 다시 계산하자 1970년대의 120개 구간 모두에서 \(\mathrm{IC}_{p2}\)(상한 15)가 수렴해 2–6개를 골랐습니다.

### 8.4 코로나19 시기 관측값과 제1주성분의 월별 경로

표본을 2026년까지 늘리면 2020년 봄 여러 지표가 같은 달에 크게 움직인 관측값도 주성분의 가중치를 추정하는 데 쓰입니다. 6.2절의 모의실험에서처럼 이런 달을 다루는 방법을 바꿔, 실제 미국 자료를 요약한 월별 경로가 얼마나 달라지는지 비교했습니다. C0은 이상치를 유지했고 C1은 전 기간에 10 IQR을 적용했습니다. C2는 2020년 3월~2021년 6월에만 문턱을 5 IQR로 낮췄습니다. C3은 2019년 12월까지의 자료만 사용했습니다. C4는 2020년 3~12월의 값을 그 열 달 밖에서 구한 계열별 평균으로 대치했습니다. 다섯 처리 모두 원래의 결측값이 있어 여덟 요인으로 대치를 시도했습니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ⑧에서는 대치가 수렴한 네 처리에서만 완성된 행렬을 사용해 상한 15로 요인 수를 골랐습니다. ⑦에서는 빈칸을 채우는 반복 때마다 요인 수를 다시 골랐습니다. ⑧에 실린 \(\mathrm{PC}_{p2}\)와 \(\mathrm{IC}_{p2}\) 이외에 \(\mathrm{ER}\)과 \(\mathrm{GR}\)도 계산했는데, 두 기준은 수렴한 네 처리 모두에서 하나의 요인을 골랐습니다.

<figure class="pca-fig" id="fig08_covid_f1"><a href="/images/post/pca_fredmd/fig08_covid_f1.png" class="pca-zoom" aria-label="[그림8-1] 확대"><img src="/images/post/pca_fredmd/fig08_covid_f1.png" width="1920" height="1080" loading="lazy" alt="관측값을 그대로 둔 경우와 10 IQR로 조정한 경우 모두 제1주성분 점수는 2020년 봄에 급락했습니다. 799개월 전체 점수 제곱합에서 3~6월 네 달의 비중은 각각 62.51%, 40.09%였습니다. C2에는 수렴한 추정값이 없고 C3은 2019년 말에 끝납니다. C4에서는 2020년 3~12월을 계열별 평균으로 대치해 열 달간 점수가 일정합니다."></a><figcaption><span class="display-title">[그림8-1] 코로나19 시기 관측값 처리에 따른 제1주성분 점수의 월별 경로</span><span class="display-note"><span class="note-label">주:</span> <span class="note-text">2026년 10월 빈티지의 126개 계열을 사용했습니다. C0, C1, C4는 1960년 3월~2026년 9월의 799개월, C3은 2019년 12월까지 718개월로 추정했고 여기에는 2018~2023년을 표시했습니다. 각 처리에서 제1주성분 점수와 산업생산지수의 전월 대비 로그변화율 사이의 상관이 양수가 되도록 부호를 맞췄습니다. C4의 2020년 3~12월은 나머지 달에서 구한 계열별 평균으로 대치해 점수가 일정합니다. C2는 50회 안에 수렴하지 않아 표시할 시계열이 없습니다.</span></span><span class="display-source">출처: 세인트루이스 연방준비은행 FRED-MD 2026년 10월 빈티지로 저자 계산.</span></figcaption></figure>

<a class="display-ref" href="/post/analysis_pca_fredmd/#fig08_covid_f1">[그림8-1]</a>에서 이상치를 그대로 둔 C0과 10 IQR로 조정한 C1의 제1주성분 점수는 모두 2020년 봄에 급락했습니다. 799개월 전체 점수의 제곱합에서 3~6월 네 달이 차지한 비중은 C0에서 62.51%, C1에서 40.09%였습니다. C3은 2019년 말에 끝나 이 비중이 정의되지 않습니다. 열 달을 계열별 평균으로 대치한 C4에서는 소수 둘째 자리로 반올림해 0.00%였습니다. C2는 50회 안에 수렴하지 않았습니다. 6.2절에서는 모의 충격을 준 석 달의 점수 제곱합을, 여기서는 실제 자료에서 네 달의 점수 제곱합을 구해 각각 해당 처리의 전 표본 점수 제곱합으로 나눴습니다. 이 비율은 제1주성분의 변동이 그 기간에 얼마나 집중됐는지를 나타냅니다. 코로나19가 경제 전체의 변동 가운데 얼마를 일으켰는지는 이 비율로 추정할 수 없습니다.

충격을 처리하는 방법은 코로나19 이전 경기의 요약에도 영향을 주었습니다. 같은 718개월(2019년 말까지)에서 각 처리로 추정한 여덟 점수 시계열의 공간을 C3의 공간과 비교했습니다. 최소 정준상관은 C0이 0.681, C1이 0.912, C4가 0.958이었습니다. C3을 자신과 비교하면 1입니다. C3은 2019년 말까지의 자료로 축을 추정했고 다른 세 처리는 그 이후 자료도 이용했습니다. 관측값의 처리와 추정 기간에 따라 과거 경기의 요약이 바뀌었다고 해서 당시 고용이나 생산의 큰 변화가 측정 오류였다고 판정할 수는 없습니다.

<a class="display-ref" href="/post/analysis_pca_fredmd/#fig08_covid_f1">[그림8-1]</a>에서는 코로나19 시기 관측값의 처리 방법과 추정 기간을 달리했습니다. 각 지표에는 연은이 권고한 변환을 똑같이 적용했습니다. 장기 추세를 처리하는 방법까지 바꾸면 주성분이 요약하는 변동의 의미도 달라집니다. Hamilton, Ma와 Xi는 각 계열의 과거 값으로 \(h\)기 뒤의 값을 예측합니다. 여기서 \(h\)는 예측 시점부터 목표 시점까지의 기간인 예측 지평(forecast horizon)입니다. 실제 값에서 예측값을 빼고 이 예측오차에 주성분분석을 적용해 여러 지표에서 함께 나타난 순환 변동을 추정합니다. 이들의 정리 3은 평균과 분산이 일정하고 공분산은 시차에만 의존하는 정상 계열과, 한 번 차분하면 정상인 1차 적분 계열이 섞인 경우를 다룹니다. 정상인 수준값 또는 차분값이 과거와 현재 충격의 선형결합으로 표현되고 적률과 공통 순환성분에 관한 조건을 충족한다고 가정합니다. 계열 수에 비해 관측 기간이 충분히 빨리 늘어 \(N(\log N)^{12}/T\to0\)이면 부호를 맞춘 주성분 점수는 참 순환요인의 값에 확률적으로 가까워집니다 <cite class="article-ref">(<a href="https://arxiv.org/html/2608.23732v1">Hamilton, Ma and Xi, 2026, 정리 3</a>)</cite>.

---

## 9. 추정한 요인으로 판단할 수 있는 경제적 관계

### 9.1 추정 대상에 따라 달라지는 근거

두 빈티지에서 같은 117개 지표를 비교한 결과, 여덟 주성분의 총설명력은 비슷했지만 개별 주성분의 월별 점수에는 차이가 있었습니다. 코로나19 시기 관측값의 처리 방법에 따라, 제1주성분의 변동이 몇 달에 얼마나 집중되는지도 달라졌습니다. 전체 분산을 얼마나 설명했는지, 어느 달의 경기를 어떻게 요약했는지는 이처럼 다른 근거로 판단합니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-9-1">[표9-1]</a>에서는 요인 수, 여러 요인이 함께 설명하는 변동, 개별 요인의 월별 경로를 구분했습니다. 각각에 필요한 조건과 확인한 결과도 정리했습니다.


<table id="pca-table-9-1"><caption class="display-title">[표9-1] 주성분으로 추정하는 대상과 경제적 해석에 필요한 조건</caption><thead><tr><th scope="col">분석 대상</th><th scope="col">필요한 조건 또는 근거</th><th scope="col">이론과 자료에서 확인한 범위</th></tr></thead><tbody><tr><th scope="row">요인 공간과 적재 공간, 패널 전체의 적합값</th><td>올바른 차원, 충분한 요인 강도, 적률과 오차 의존 및 상대 성장률에 관한 조건</td><td>강한 요인 모형에서는 앞 두 고윳값이 같아도 셋째와 충분히 떨어져 있으면 앞의 두 축이 이루는 평면을 추정할 수 있습니다. 6.1절의 약한 요인 모형에서는 약한 방향의 추정오차가 커도 공통성분의 제곱오차를 전체 칸에 걸쳐 평균한 값은 작을 수 있습니다.</td></tr><tr><th scope="row">한 축의 월별 경로</th><td>정규화, 분리된 고윳값, 같은 부호 규칙</td><td>두 참요인의 분산을 같게 둔 모의실험에서 제1주성분 점수와 첫째 참요인 시계열의 절대상관은 반복마다 크게 달랐습니다.</td></tr><tr><th scope="row">축에 붙인 경제적 이름</th><td>적재량과 지표군의 구성, 축의 회전 규칙</td><td>현재 공개된 2015년 4월 자료에서 제1주성분의 한계 설명력은 묶음별 평균으로는 산출과 소득이, 개별 계열로는 재화생산업 고용이 가장 높았습니다.</td></tr><tr><th scope="row">요인 수</th><td>참 차원을 포함한 후보 집합, 강한 요인과 적절한 벌점</td><td>2015년 공개 파일의 기본 20개 명세는 모두 수렴했고 그중 5개에서 선택 수가 상한에 닿았습니다. 벌점과 상한을 달리한 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-8-1">[표8-1]</a>의 ⑤에서는 48개 명세 중 1개가 수렴하지 않았습니다.</td></tr><tr><th scope="row">특정 달의 요인에 대한 추론</th><td>같은 달에 계열마다 적재량과 오차를 곱해 더합니다. 그 합에 적용할 중심극한 조건, 상대 성장률 조건과 적절한 분산 추정이 필요합니다.</td><td><a class="display-ref" href="/post/analysis_pca_fredmd/#eq-5">[식 5]</a>에서 여러 달의 평균제곱오차가 작아진다는 결과만으로는 특정 달의 신뢰구간을 구할 수 없습니다.</td></tr><tr><th scope="row">추정요인을 넣은 회귀계수</th><td>회귀 오차 조건과 생성된 회귀변수의 추정오차 통제</td><td>요인 모형에서 추정요인이 참값에 가까워져도, 이를 설명변수로 쓴 회귀계수에 통상적인 표준오차를 적용하려면 추가 조건이 필요합니다.</td></tr><tr><th scope="row">빈칸이 있는 표의 추정</th><td>결측을 만든 과정, 충분한 공동 관측, 계산 수렴 확인</td><td>FRED-MD의 일부 계열은 첫 관측월이 늦어 표본 앞부분이 비어 있습니다. 이상치 조정으로 비운 칸에는 원래 관측값이 있었습니다.</td></tr><tr><th scope="row">큰 충격을 포함한 해석</th><td>충격을 받은 지표, 충격의 기간과 강도, 처리 전후의 비교</td><td>모의실험에서는 추정 공간을 참요인 공간과 비교했습니다. 실제 코로나19 시기 자료에서는 참요인 공간을 관측할 수 없어 처리 방법별 추정 공간을 서로 비교했습니다.</td></tr></tbody></table>


<p class="pca-note display-note"><span class="note-label">주:</span> <span class="note-text">요인 공간은 월별 요인 시계열이 이루는 공간이고 적재 공간은 계열별 적재량이 이루는 공간입니다. 표본 전체의 평균오차와 특정 시점의 추정오차에는 서로 다른 조건이 필요합니다. ‘추정요인을 넣은 회귀’ 행에서는 월별 주성분 점수를 먼저 구한 뒤 이 점수를 다른 변수의 설명변수로 씁니다.</span></p>
<p class="pca-note display-source">출처: Bai (2003), Bai and Ng (2002, 2006, 2013, 2023)의 요인 이론, 6.2절에서 인용한 Jin, Miao and Su (2021) 및 Xiong and Pelger (2023)의 결측 연구, 본문의 FRED-MD 재추정과 저자 모의실험.</p>

### 9.2 예측과 정책효과에 필요한 추가 근거

시리즈 2편에서는 비지도학습 결과의 해석이 자료와 분석 방법에 달려 있음을 설명했습니다 <cite class="article-ref">(<a href="/post/ml_category/">송하윤, 2023</a>)</cite>. 월별 거시지표에서도 같은 적합값을 주는 여러 회전이 가능합니다. 금리와 생산이 같은 달에 함께 움직였다는 사실만으로 몇 달 뒤 생산의 반응은 정해지지 않습니다. 몇 달 뒤 생산을 얼마나 잘 예측하는지는 추정에 쓰지 않은 기간의 예측값과 실제 생산을 대조해 평가합니다. 금리를 다르게 정했을 때 생산이 얼마나 달라졌을지를 추정하려면 금리가 변한 원인을 구별할 근거도 있어야 합니다.

다음 분기 국내총생산(GDP) 성장률의 예측식에 이번 달 추정요인을 넣으면 첫 단계의 요인 추정오차도 회귀식에 들어갑니다. 강한 요인 모형에서 적률과 회귀모형에 관한 가정을 충족하고 \(\sqrt{T}/N\to0\)이면 회귀계수의 1차 점근분포에서 이 오차를 무시할 수 있습니다. 조건부 평균이나 개별 예측치에 구간을 붙이려면 각각에 맞는 분산식이 필요합니다 <cite class="article-ref">(<a href="https://doi.org/10.1111/j.1468-0262.2006.00696.x">Bai and Ng, 2006</a>)</cite>. 표본 밖에서 얼마나 잘 예측했는지는 추정에 쓰지 않은 기간의 예측오차로 평가할 수 있습니다.

그 예측오차를 실시간 전망의 성적으로 해석하려면 예측일 이후에 개정된 통계가 모형에 들어가지 않았는지도 확인해야 합니다. 예측일에 이용할 수 있던 지표로 모형을 추정하고 어느 시점에 발표된 목표 통계와 예측을 대조하는지 정해야 합니다 <cite class="article-ref">(<a href="/post/analysis_forecast_errors/">송하윤, 2026년 7월, 「경제 전망은 왜 빗나가는가」</a>)</cite>. 한국에서는 거시경제 데이터베이스 KRED를 이런 예측 비교에 활용할 수 있습니다. KRED는 한국은행 경제통계시스템(ECOS)과 국가통계포털(KOSIS) 등에서 모은 경제지표를 담고 있습니다 <cite class="article-ref">(<a href="https://arxiv.org/abs/2509.16115v4">Baek, Moon and Lee, 2026</a>)</cite>. 실시간 전망을 평가하려면 KRED에서도 각 예측일에 어떤 판본을 이용할 수 있었는지 확인해야 합니다.

정책효과를 추정할 때에는 예측 시점을 맞추는 것만으로 부족합니다. 연재 4편의 401(k) 분석에서는 가입 자격과 자산에 함께 영향을 주는 특성을 통제해 가입 자격의 효과를 추정했습니다 <cite class="article-ref">(<a href="/post/analysis_dml_401k/">송하윤, 2026년 8월</a>)</cite>. 거시지표를 요약한 뒤 정책 효과를 추정할 때에도 무엇이 정책 변화를 일으켰는지에 관한 가정이 필요합니다. 요인 보강 벡터자기회귀(factor-augmented vector autoregression, FAVAR)는 여러 지표의 정보를 요인으로 요약해 모형에 넣고 그 요인과 금리 등 각 변수의 움직임을 이 변수들의 과거 값으로 설명합니다. 이런 모형에서 통화정책 효과를 추정하려면 중앙은행이 경기에 반응해 금리를 바꾼 부분과 외생적인 금리 변화를 구별해야 합니다. 예측에 유용한 정보와 인과적 식별을 위한 가정의 차이는 시리즈 3편에서도 다뤘습니다 <cite class="article-ref">(<a href="/post/analysis_prediction_vs_causation/">송하윤, 2026년 7월, 「지도학습의 경제학」</a>)</cite>.

## 10. 결론

1960년 3월부터 2014년 12월까지 미국의 월별 거시지표가 보인 변동의 절반가량은 여덟 시계열로 요약할 수 있었습니다. McCracken과 Ng는 당시 134개 지표에서 여덟 요인이 전체 분산의 47.6%를 설명한다고 보고했습니다. 현재 공개된 2015년 4월판의 133개 지표에서 이상치를 조정하고 요인 수를 여덟 개로 고정하자, 여덟 요인은 표준화한 지표들의 분산 합 가운데 48.4%를 설명했습니다. 그러나 같은 자료에서 요인 수까지 선택하면 결과가 달라졌습니다. 이상치 처리 두 가지와 탐색 상한 다섯 가지를 조합한 열 가지 조건에서, \(\mathrm{IC}_{p2}\)는 언제나 여덟 개를, \(\mathrm{PC}_{p2}\)는 여덟 개에서 열다섯 개까지 골랐습니다. 상한을 15개로 둔 모의실험에서 여러 부문에 공통인 여덟 요인만 넣었을 때, 두 기준 모두 1,000회 내내 여덟 개를 골랐습니다. 여기에 부문 안에서만 작용하는 요인을 더하자, 1,000회 반복에서 두 기준이 선택한 수는 각각 평균 13개를 넘었습니다. 일부 지표에만 약하게 나타나는 변동은 선택 과정에서 빠질 수 있어, 요인 수만으로 공통요인을 모두 찾아냈다고 말하기 어렵습니다.

여덟 주성분이 어느 부문의 경기를 반영했는지는 지표별 설명력에서 드러났습니다. 회전 전 제1주성분이 각 지표의 분산에서 설명한 비율을 비교하면, 상위 세 계열은 모두 고용지표였습니다. 그 비율을 부문 안에서 같은 가중치로 평균했을 때는 ‘산출과 소득’이 36.0%로 가장 높았습니다. 제1주성분에는 고용과 생산 양쪽의 움직임이 담겨 있습니다. 주성분에 붙인 이름을 다른 표본에도 쓸 수 있는지는 그 방향이 얼마나 안정적인지에 달려 있습니다. 두 참요인의 분산을 같게 둔 모의실험에서는 두 월별 경로가 이루는 평면을 안정적으로 추정해도, 제1주성분 점수가 어느 참요인을 더 닮았는지는 표본에 따라 달랐습니다. 미국 자료에서는 재추정한 일곱째와 여덟째 주성분을 선행연구의 여덟째, 일곱째 주성분과 차례로 짝지었습니다. 같은 순서로 짝지었을 때보다 설명력이 높은 지표들이 더 많이 겹쳤습니다.

통계 개정 뒤에도 과거 경기 흐름이 비슷하게 나타나는지 비교할 때는, 2015년 4월판과 2026년 10월판에 공통인 117개 계열에서 같은 658개월만 남겼습니다. 열 가지 추정 조건에서 앞 여덟 주성분의 설명력은 두 판본 모두 약 49%였습니다. 각 조건에서 절대상관의 합이 가장 크도록 두 판본의 월별 점수 시계열을 여덟 쌍으로 짝지었습니다. 열 가지 조건을 통틀어 가장 낮은 절대상관은 0.397에 그쳤습니다. 여덟 주성분의 총설명력이 비슷한 두 판본이라도, 개별 주성분에 나타난 월별 경기 흐름은 달라질 수 있습니다.

같은 판본에서 추정 기간을 늘려도 결과가 달라졌습니다. 2026년 10월판에서 요인 수의 상한을 15개로 두고 잔차분산에 벌점을 더하는 기준을 적용했습니다. 표본 종료월을 2014년 12월에서 2026년 9월로 늦추자, 이 기준이 선택한 요인 수는 11개에서 13개로 늘었습니다. 새로 포함된 기간에는 여러 지표가 같은 달에 급락한 코로나19 초기의 관측값도 있습니다. 2026년 10월판의 126개 지표에서 구한 제1주성분 점수의 제곱을 799개월에 걸쳐 더했습니다. 그 합에서 2020년 3월부터 6월까지 넉 달이 차지한 비중은 이상치를 그대로 두면 62.51%, 조정하면 40.09%였습니다. 두 경우 모두 2020년 봄의 급락은 나타났습니다. 이 수치는 제1주성분으로 요약한 변동이 그 시기에 얼마나 집중됐는지를 나타냅니다. 이후 경기를 얼마나 잘 예측하는지는 추정에 쓰지 않은 기간의 예측오차로 평가할 수 있습니다. 정책이 경기에 미친 효과를 추정하려면 정책 변화의 원인까지 구별할 근거가 필요합니다.

2020년 봄에는 여러 경제지표에 경기 위축이 나타났고 첫 번째 주성분의 월별 점수도 급락했습니다. 미국 중앙은행이 당시 어떤 위험을 강조했는지는 경기지표만으로 단정하기 어렵습니다. 하편에서는 경제지표와 성명을 회의별로 대조해 경기 국면이 바뀔 때 중앙은행의 설명도 달라졌는지 분석합니다 <cite class="article-ref">(<a href="/post/analysis_cluster_text_fomc/">비지도학습의 경제학, 하편</a>)</cite>.

---


<details class="pca-appendix">
<summary>

## 부록 A. 수식의 해석과 유도 {#appendix-a}

</summary>

### A.1 선택하지 않은 고윳값과 칸당 평균 잔차제곱

2.1절에서 주성분을 월별 경로와 지표별 가중치로 따로 표현했습니다. 이 둘을 한꺼번에 구하는 방법이 특잇값 분해(singular value decomposition, SVD)입니다. 표준화한 월별 행렬을 \(X=U D W'\)로 쓰면 \(U\)의 각 열은 월별 경로의 단위 방향, \(W\)의 해당 열은 지표별 가중치의 단위 방향입니다. \(D\)의 대각에 큰 순서대로 놓인 특잇값은 두 방향을 짝지어 원자료를 나타낼 때 각 성분에 곱하는 크기입니다. 서로 다른 성분은 직교하므로 제곱합을 계산할 때 교차항이 사라집니다. 앞 \(k\)개 성분으로 근사하면 제외한 특잇값 제곱의 합이 잔차제곱합입니다. 같은 \(k\)개를 남기더라도 큰 특잇값의 성분을 빼고 작은 성분을 넣으면 그만큼 잔차제곱합이 커집니다. 따라서 큰 순서로 \(k\)개를 택할 때 잔차제곱합이 가장 작습니다. \(D\)의 대각원소를 \(d_j\)라 하면 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-1">[식 1]</a>의 칸당 평균 잔차제곱과 처음 \(k\)개 주성분의 누적 설명력을 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-9">[식 9]</a>와 같이 나타낼 수 있습니다.

<div class="numbered-equation" id="eq-9">

<div class="equation-body">

$$
\mu_j=d_j^2/(NT),\qquad V(k)=\sum_{j>k}\mu_j,\qquad
R_T^2(k)=1-\frac{V(k)}{V(0)}.
$$

</div>

<div class="equation-number">[식 9]</div>

</div>

표본표준편차의 분모를 \(T-1\), 오차함수의 분모를 \(NT\)로 두면 \(V(0)=(T-1)/T\)입니다. 이때 축 하나의 한계 설명력은 \(\mu_k/V(0)\)입니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig05_scree_2015">[그림7-1]</a>의 막대와 문턱은 모두 전체 분산 \(V(0)\)를 기준으로 환산했습니다. 같은 상한 안에서 문턱보다 높은 막대를 세면 \(\mathrm{PC}_{p2}\)의 선택 수입니다. 연은 코드처럼 \(\hat\Lambda=\sqrt N W_{1:r}\), \(\hat F=X\hat\Lambda/N\)로 척도를 정해도 적합값은 \(U_{1:r}D_{1:r}W_{1:r}^{\prime}\)입니다. 7.3절에서 관측칸만 비교할 때도 같은 축을 썼지만, 일부 칸에 대해서만 계산할 때에는 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-9">[식 9]</a>처럼 제외한 고윳값을 더해 잔차제곱을 구할 수 없습니다. 이 경우 \(k=0\)부터 관측칸의 잔차제곱을 직접 더하고 그 칸 수로 나눴습니다.

### A.2 강한 요인 모형에서 계열 수와 추정오차

각 계열의 평균을 뺀 자료에 요인 하나만 있고 모든 계열의 적재량이 1이라고 가정합니다. 매달 \(N\)개 계열을 평균하면 \(F_t\)와 \(N\)개 고유오차의 평균이 남습니다. 오차들이 독립이고 각 분산이 \(C\) 이하라면 평균 오차의 분산은 \(C/N\) 이하입니다. 오차끼리 상관되더라도 고유오차 공분산행렬의 최대 고윳값이 계열 수와 무관한 상수 이하라면 평균 오차의 분산은 그 상수를 계열 수로 나눈 값 이하입니다. 적재량을 모를 때에는 이 평균의 가중치도 주성분으로 추정하므로 자료를 모은 기간 \(T\)에 따른 오차까지 생깁니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-5">[식 5]</a>의 평균제곱오차에 나오는 \(1/\min(N,T)\)는 계열 수와 기간 중 정보가 더 부족한 쪽을 반영합니다.

공통성분과 고유성분이 서로 무상관이고 공통성분의 차원이 \(r\)일 때, 공통성분의 공분산행렬에서 \(r\)번째 고윳값이 \(cN\) 이상이고 고유성분 공분산행렬의 최대 고윳값이 \(\bar\psi\lt cN\)이면 Weyl의 부등식에 따라 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-3">[식 3]</a>에서처럼 전체 공분산행렬의 \(r+1\)번째 고윳값은 \(\bar\psi\) 이하입니다. 모집단 공분산행렬의 상위 고유공간과 적재 공간이 얼마나 가까운지는 두 공간에서 고른 방향 사이의 각도로 잽니다. 한 공간에서 방향을 하나 정하고 다른 공간에서 그에 가장 가까운 방향을 찾습니다. 이렇게 얻은 각도 가운데 가장 큰 값이 최대 주각입니다. Davis–Kahan의 섭동 경계에 따르면 최대 주각의 사인은 \(\bar\psi/(cN-\bar\psi)\) 이하입니다. 이는 지표 방향의 공간에 관한 경계입니다. 특정 달 \(t\)의 요인에 관한 추론에는 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-5">[식 5]</a>의 정규 극한에 필요한 중심극한 조건이 추가됩니다.

### A.3 회전에 대한 정준상관의 성질과 개별 축의 대응

두 요인 행렬 \(F_1,F_2\)의 각 열에서 시간평균을 빼고 각 열공간을 서로 직교하는 단위벡터들로 나타냅니다. 이 벡터들을 모은 두 행렬이 직교기저 \(Q_1,Q_2\)입니다. 두 공간에서 가장 가까운 방향을 먼저 하나씩 짝짓고 이미 고른 방향과 직교하는 범위에서 같은 방식으로 차례로 짝지을 수 있습니다. 짝을 이룬 방향 사이의 각을 주각(principal angle)이라고 합니다. \(\theta_j\)가 \(j\)번째 주각이고 \(\sigma_j\)가 \(j\)번째로 큰 특잇값이면, 주각의 코사인인 정준상관을 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-10">[식 10]</a>으로 계산할 수 있습니다.

<div class="numbered-equation" id="eq-10">

<div class="equation-body">

$$
\cos\theta_j=\sigma_j(Q_1'Q_2).
$$

</div>

<div class="equation-number">[식 10]</div>

</div>

어느 한쪽의 직교기저를 회전해도 곱의 특잇값은 바뀌지 않으므로 정준상관도 같습니다. 가장 작은 특잇값은 이렇게 차례로 짝지은 방향 가운데 가장 큰 각을 이루는 쌍의 상관입니다. 개별 점수 시계열끼리 구한 단순상관은 회전에 따라 달라질 수 있습니다. 8.2절에서는 두 빈티지 사이의 \(8\times8\) 절대상관행렬에서 일대일 대응을 정해 절대상관의 합을 최대화했습니다. 공통 117계열에서 \(\mathrm{PC}_{p2}\)의 상한이 20일 때 나온 0.394는 여덟 정준상관 중 가장 작은 값입니다. 월별 요인 경로를 짝지을 수 없는 경우에는 어떤 지표가 같은 축에서 높은 설명력을 보였는지 비교할 수 있습니다. 7.2절에서 선행연구와 공개 빈티지 재추정을 대조해 얻은 0/9가 그 예입니다. 선행연구의 일곱째 축에서 비교 가능한 상위 9개 계열 가운데 재추정한 일곱째 축의 상위 계열에도 든 지표가 0개였다는 뜻입니다.

6.1절의 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-7">[식 7]</a>에서도 추정 축과 참요인을 대응시키려면 좌표를 맞춰야 합니다. 6.1절에서 인용한 Bai와 Ng(2023)는 \(F^{\prime}F/T=I_r\)이고 \(\Lambda^{\prime}\Lambda\)가 대각행렬이 되도록 정규화합니다. 요인과 적재량 추정량의 극한분포를 구한 명제 4는 6.1절의 가정 A에 더해 가정 B의 중심극한 조건과 가정 C를 전제로 합니다. 가정 C의 네 조건은 \(\alpha>1/2\), \(\sqrt T/N^\alpha\to0\), \(N^{1-\alpha}/\sqrt T\to0\), \(N^{3/2-\alpha}/T\to0\)입니다. 패널 전체의 평균제곱오차와 한 계열 또는 한 시점의 정규 극한에는 이렇게 다른 조건이 필요합니다.

### A.4 요인 수를 고르는 벌점의 점근 조건

강한 참요인을 하나 빼면 일정한 크기의 공통분산을 놓칠 수 있습니다. 참 차원을 이미 포함했는데 요인을 하나 더 넣는 경우에는 표본오차에서 우연히 생긴 동행성을 더 설명하게 됩니다. \(k_{\max}\)까지의 후보가 참 차원을 포함할 때 요인당 벌점 계수 \(g\)가 0으로 가고 \(\min(N,T)g\)는 무한히 커지도록 정하면 점근적으로 이 두 경우를 구별할 수 있습니다. 벌점이 너무 크면 참요인을 빠뜨릴 수 있고 너무 작으면 표본 잡음까지 새 요인으로 채택할 수 있습니다. 5.1절의 \(g\)는 이 두 조건을 만족합니다. 약한 요인에서는 그 요인이 더하는 설명력이 벌점에 비해 얼마나 빨리 작아지는지까지 선택에 영향을 줍니다.

### A.5 결측값 대치의 수렴 판정

척도를 고정하고 최대 \(r\)개 요인으로 적합하면, 빈칸을 직전 적합값으로 채운 직후 그 칸의 잔차는 0입니다. 이 완성 행렬을 최소제곱으로 다시 적합하면 전체 잔차제곱합은 커질 수 없습니다. 다시 적합한 뒤 관측칸에 남은 잔차제곱합은 전체 잔차제곱합 이하이므로, 관측칸만 비교해도 직전보다 커지지 않습니다. 이 단조성은 같은 척도에서 요인 수의 상한을 고정한 경우에 성립합니다. 실제 프로그램은 매번 각 열을 다시 표준화하고 명세에 따라 요인 수도 다시 고릅니다. 이 성질만으로 실제 반복이 전역 최적해를 찾는다고 결론지을 수는 없습니다. 실제 계산에서는 연속한 두 공통성분 행렬의 차이를 각 칸에서 제곱해 합한 뒤, 직전 행렬의 각 칸을 제곱해 더한 값으로 나눴습니다. 이 상대 제곱변화가 \(10^{-6}\) 이하이면 수렴으로 판정했습니다. 50회 안에 기준을 충족하지 못한 명세는 미수렴으로 기록했습니다. 이때의 마지막 추정치까지 포함하면 수렴한 명세만으로 구한 결과 범위가 달라질 수 있습니다.

척도와 최대 요인 수를 고정했을 때 관측칸의 잔차제곱합 \(L\)과 직전 적합값으로 빈칸을 채운 표의 잔차제곱합 \(Q\) 사이에는 <a class="display-ref" href="/post/analysis_pca_fredmd/#eq-11">[식 11]</a>의 관계가 성립합니다. \(\theta\)는 요인과 적재량의 후보, 위첨자 \((s)\)는 반복 단계입니다. 첫 번째 부등식은 결측칸의 제곱오차를 빼도 합이 커지지 않기 때문에 성립합니다. 두 번째 부등식은 최대 \(r\)개 요인으로 만들 수 있는 전체 적합값 가운데 제곱오차를 최소화한 결과입니다.

<div class="numbered-equation" id="eq-11">

<div class="equation-body">

$$
L(\theta^{(s+1)})\leq Q(\theta^{(s+1)};\theta^{(s)})\leq Q(\theta^{(s)};\theta^{(s)})=L(\theta^{(s)}).
$$

</div>

<div class="equation-number">[식 11]</div>

</div>

### A.6 한 계열에서 석 달 충격이 더하는 분산

6.2절과 <a class="display-ref" href="/post/analysis_pca_fredmd/#fig04_shock_threshold_sim">[그림6-1]</a>에서 비교한 충격 크기 13.5의 의미는 한 계열의 분산을 예로 들어 설명할 수 있습니다. 충격 전 분산이 1인 한 계열에서 원래 변동과 충격의 교차항 및 짧은 충격의 평균 보정을 무시하면, 추가 분산은 대략 \(\xi=M^2w_i^2(1+0.6^2+0.3^2)/T\)입니다. \(M\)은 전체 충격 배율, \(w_i\)는 해당 계열의 배율, \(T\)는 전체 월수입니다. \(T=799\), \(M=13.5\), \(w_i=1\)일 때 \(\xi\)는 약 0.331이고 이 계열의 총분산 중 충격의 몫 \(\xi/(1+\xi)\)은 약 25%입니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig04_shock_threshold_sim">[그림6-1]</a>의 정준상관은 여러 계열로 추정한 요인 공간과 참 공간의 겹침을 잽니다. 계열 하나에서 계산한 25%와 공간의 정준상관, 제1주성분 점수의 석 달 집중도는 각각 다른 대상을 측정합니다.

</details>

<details class="pca-appendix">
<summary>

## 부록 B. 자료, 모의실험과 독립 검산 {#appendix-b}

</summary>

### B.1 자료 판본과 계열별 변환

2015년 4월 빈티지를 재추정하면서 연은이 배포한 MATLAB 코드의 계산 절차를 Python으로 구현했습니다. 선행연구의 수치는 McCracken과 Ng의 2015년 8월 개정본에 실린 표 1과 3절에서 가져왔습니다 <cite class="article-ref">(<a href="https://doi.org/10.20955/wp.2015.012">McCracken and Ng, 2015</a>)</cite>. 2026년 10월 빈티지에는 1959년 1월~2026년 9월의 813개월이 들어 있습니다 <cite class="article-ref">(<a href="https://www.stlouisfed.org/research/economists/mccracken/fred-databases">세인트루이스 연방준비은행, FRED-MD</a>)</cite>. 계열 대응표와 변경 기록으로 126개 계열의 이름과 변환 코드를 대조한 뒤 1960년 3월부터 799개월을 분석했습니다.

FRED-MD의 변환 코드는 1이 수준, 2가 1차 차분, 3이 2차 차분, 4가 로그 수준, 5가 로그 1차 차분, 6이 로그 2차 차분, 7이 전월 대비 단순 증가율의 1차 차분입니다. 2015년 4월 자료에는 코드 3을 쓰는 계열이 없습니다. 코드 7로 얻은 값은 로그차분을 다시 차분한 값과 가까울 수 있지만 두 연산의 식은 다릅니다. 관측값을 크기순으로 놓았을 때 사분위수가 두 값 사이에 위치하면 보간 규칙에 따라 그 값을 정합니다. 10 IQR 이상치 판정의 사분위수는 Hyndman–Fan 5형 보간법으로 구했습니다. 경계와 같은 값은 남겼습니다. 이 계산에서 사분위수 보간법만 7형으로 바꿔도 이상치를 조정한 명세의 선택 범위는 8–15개였습니다.

원래 결측이 있던 네 계열을 뺐을 때 요인 수와 설명력이 얼마나 달라지는지도 비교했습니다. 관측 시작이 늦거나 중간에 값이 빠진 계열은 소비재 신규주문(ACOGNO), 비국방 자본재 신규주문(ANDENOx), 주요 통화 대비 무역가중 달러지수(TWEXMMTH), 소비자심리지수(UMCSENTx)입니다. 이 네 계열을 빼면 658개월을 모두 관측한 129개 계열이 남습니다. 이 자료에서는 이상치로 비운 칸만 추정했습니다. 조정한 명세 10개가 모두 수렴해 7–15개를 골랐고 앞 여덟 축의 설명력은 0.486–0.487이었습니다. 요인 수를 여덟 개로 고정했을 때 129계열과 133계열에서 각각 구한 제1주성분 월별 점수의 절대상관은 0.99966이었습니다. 원래 빈칸이 있던 네 계열을 빼도 이렇게 추정한 두 경로는 서로 가까웠습니다. 관측할 수 없는 참 경기에 대한 정확도는 이 비교에서 알 수 없습니다.

### B.2 모의실험의 반복 수와 비교 단위

첫 실험에서는 두 참요인의 분산비 일곱 값, 계열 수와 기간의 세 조합, 공통분산 비중 두 값을 교차시켰습니다. 둘째는 국소 요인의 강도, 마지막 전역 요인이 작용하는 계열 수, 관측 기간을 바꾼 실험입니다. 셋째는 둘째 실험에서 보정한 국소 강도를 유지하고 한 차례 하락과 두 달의 반등을 자료에 더한 실험입니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-b-1">[표B-1]</a>에서 반복 횟수의 단위는 새로 생성한 모의자료 한 벌입니다.

<table id="pca-table-b-1"><caption class="display-title">[표B-1] 모의실험별 조건 조합과 반복 횟수</caption><thead><tr><th scope="col">실험</th><th scope="col">조건 조합 수 × 반복 횟수</th><th scope="col">주로 측정한 값</th></tr></thead><tbody><tr><th scope="row">축과 요인 공간</th><td>42개 조합 × 1,000회 = 42,000</td><td>최소 정준상관, 제1주성분 점수의 절대상관, 배리맥스 회전 후 최소 절대상관</td></tr><tr><th scope="row">전역 요인과 국소 요인</th><td>30개 조합 × 1,000회 = 30,000</td><td>선택 기준과 상한별 평균 요인 수, 전역 요인 수와 같은 8개를 고른 비율, 상한 도달률</td></tr><tr><th scope="row">일시적 충격</th><td>27개 조합 × 500회 = 13,500</td><td>각 처리에서 수렴한 반복 횟수, 참 공간과의 최소 정준상관, 제1주성분 점수의 석 달 집중도</td></tr></tbody></table>


<p class="pca-note display-note"><span class="note-label">주:</span> <span class="note-text">조건 조합 수에 반복 횟수를 곱한 값은 예비 실험을 제외하고 새로 생성한 모의자료의 수입니다. 세 실험에서 총 85,500개를 생성했습니다. 같은 모의자료에 여러 기준이나 처리 방법을 적용한 횟수는 중복해 세지 않았습니다.</span></p>
<p class="pca-note display-source">출처: 저자 모의실험 설계 및 계산.</p>

각 실험에서는 조건과 반복마다 난수를 구분했고 예비 실험과 본 실험에는 서로 다른 난수를 썼습니다. 다만 국소 강도를 보정할 때는 가까운 후보 강도들을 같은 100개 난수 묶음으로 비교해 강도 차이와 새 표본의 변동을 구별했습니다. 두 참요인의 분산비가 1인 조건에서는 1,000번의 반복에서 제1주성분 점수와 첫째 참요인의 절대상관을 하나씩 구했습니다. 이 값들을 중복을 허용해 다시 뽑는 부트스트랩(bootstrap)을 2,000회 수행해 매번 중앙값을 구했습니다. 이 중앙값들의 표준편차가 몬테카를로 표준오차입니다. <a class="display-ref" href="/post/analysis_pca_fredmd/#fig01_rotation_gap">[그림4-1]</a>과 <a class="display-ref" href="/post/analysis_pca_fredmd/#fig04_shock_threshold_sim">[그림6-1]</a>의 음영, <a class="display-ref" href="/post/analysis_pca_fredmd/#fig03_count_kmax_sim">[그림5-1]</a>의 세로선은 같은 조건에서 모의자료를 새로 뽑을 때 결과가 얼마나 달라졌는지 보여 줍니다. 반복값의 10백분위수와 90백분위수가 그 범위의 두 끝입니다. 이와 달리 앞에서 구한 부트스트랩 표준오차는 반복값으로 추정한 중앙값 자체의 불확실성을 나타냅니다.

### B.3 잔차의 고윳값과 계산 결과의 독립 검산

아홉째 주성분이 설명한 만큼의 변동이 서로 다른 달의 관측값을 짝지은 자료에서도 흔히 나타나는지 비교했습니다. 우선 각 지표에서 앞 여덟 주성분이 설명한 값을 빼고 잔차를 구했습니다. 잔차 시계열을 몇 달씩 옮길지 계열마다 따로 뽑아 원형 이동했습니다. 각 계열의 월별 순서는 마지막 달에서 첫 달로 넘어가는 지점을 제외하면 그대로지만 계열마다 옮긴 개월 수가 달라 같은 행에 서로 다른 달의 잔차가 들어갈 수 있습니다. 재배열한 표본공분산행렬의 최대 고윳값을 원래 표준화한 133개 계열의 분산 합인 133으로 나눴습니다. 이렇게 구한 200개 값의 95백분위수는 0.01254였습니다. 계열마다 평균 길이 12개월인 블록을 다시 뽑는 정상 부트스트랩(stationary bootstrap)으로 같은 계산을 했을 때 200개 값의 95백분위수는 0.01344였습니다. 실제 자료에서 같은 비율은 0.02112였습니다. 여덟 축을 빼고 가장 크게 남은 변동은 7.3절에서 구한 아홉째 축의 몫이므로, 실제 0.02112를 각 방법으로 200번씩 재배열해 얻은 비율의 95백분위수와 직접 비교할 수 있습니다. 실제 비율은 두 기준을 모두 웃돌았습니다. 이 비교에서 재배열한 표본은 같은 달에 우연히 생긴 동행성의 크기를 가늠하기 위한 것이며 아홉째 요인의 유의수준을 정한 검정은 아닙니다. 이 기준들은 각 재배열 방법에서 잔차의 최대 고윳값이 얼마나 커질 수 있었는지를 나타냅니다. 잔차 사이에 의존이 남고 계열별 분산이 다를 수 있는 거시자료에 백색잡음의 이론적 경계를 적용해 요인 수를 정하지는 않았습니다.

앞선 추정에서는 표준화한 자료 행렬의 교차곱을 고유분해해 주성분을 구했습니다. 이와 별도로 원자료에 같은 계열별 변환을 적용한 뒤 표준화한 행렬을 직접 특잇값 분해해 <a class="display-ref" href="/post/analysis_pca_fredmd/#pca-table-1">[표1-1]</a>의 20개 명세를 다시 추정했습니다. 두 방법은 20개 명세 모두에서 같은 수의 요인을 선택했고 EM 알고리즘이 수렴하기까지 걸린 반복 횟수도 같았습니다. 두 방법으로 구한 처음 여덟 주성분의 누적 설명력 차이도 모든 명세에서 절댓값으로 \(10^{-14}\) 미만이었습니다.

두 빈티지의 공통 계열을 117개, 123개, 125개로 맞춘 비교에서도 같은 직접 분해법으로 총 60개 추정 결과를 확인했습니다. 2026년 10월판에서 표본을 한 달씩 늘린 분석은 40개 명세를 대조했습니다. 이 가운데 16개에서는 이상치를 제외하고 남은 유가 관측값이 일정해 어느 방법으로도 이 계열을 표준화할 수 없었습니다. 유가 계열의 표준화 가능 여부는 전체 681개 표본 종료월에서 일치했습니다. 코로나19 시기의 관측값을 다루는 다섯 방법까지 포함해, 두 계산에서 모두 구할 수 있었던 설명력과 집중도의 차이는 절댓값으로 \(10^{-14}\) 미만, 정준상관 차이는 \(10^{-13}\) 미만이었습니다.

</details>

<details class="pca-appendix">
<summary>

## 부록 C. 참고문헌과 관련 글 {#appendix-c}

</summary>

### C.1 참고문헌과 원문

- McCracken, M. W. & S. Ng (2015). *FRED-MD: A Monthly Database for Macroeconomic Research*. Federal Reserve Bank of St. Louis, 2015년 8월 개정. <cite class="article-ref">(<a href="https://doi.org/10.20955/wp.2015.012">연은 연구논문</a>, <a href="https://doi.org/10.1080/07350015.2015.1086655">2016년 학술지 게재본</a>)</cite>.
- Stock, J. H. & M. W. Watson (2002a). Forecasting Using Principal Components from a Large Number of Predictors. *Journal of the American Statistical Association* 97(460), 1167–1179. <cite class="article-ref">(<a href="https://doi.org/10.1198/016214502388618960">원문</a>)</cite>
- Stock, J. H. & M. W. Watson (2002b). Macroeconomic Forecasting Using Diffusion Indexes. *Journal of Business & Economic Statistics* 20(2), 147–162. <cite class="article-ref">(<a href="https://www.princeton.edu/~mwatson/papers/Stock_Watson_JBES_2002.pdf">저자 제공 게재본</a>)</cite>
- Chamberlain, G. & M. Rothschild (1983). Arbitrage, Factor Structure, and Mean-Variance Analysis on Large Asset Markets. *Econometrica* 51(5). <cite class="article-ref">(<a href="https://doi.org/10.2307/1912275">원문</a>)</cite>
- Bai, J. & S. Ng (2002). Determining the Number of Factors in Approximate Factor Models. *Econometrica* 70(1), 191–221. <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00273">원문</a>)</cite>
- Bai, J. (2003). Inferential Theory for Factor Models of Large Dimensions. *Econometrica* 71(1), 135–171. <cite class="article-ref">(<a href="https://doi.org/10.1111/1468-0262.00392">원문</a>)</cite>
- Bai, J. & S. Ng (2006). Confidence Intervals for Diffusion Index Forecasts and Inference for Factor-Augmented Regressions. *Econometrica* 74(4), 1133–1150. <cite class="article-ref">(<a href="https://doi.org/10.1111/j.1468-0262.2006.00696.x">원문</a>)</cite>
- Bai, J. & S. Ng (2013). Principal Components Estimation and Identification of Static Factors. *Journal of Econometrics* 176(1), 18–29. <cite class="article-ref">(<a href="https://doi.org/10.1016/j.jeconom.2013.03.007">원문</a>)</cite>
- Ahn, S. C. & A. R. Horenstein (2013). Eigenvalue Ratio Test for the Number of Factors. *Econometrica* 81(3), 1203–1227. <cite class="article-ref">(<a href="https://doi.org/10.3982/ECTA8968">원문</a>)</cite>
- Bai, J. & S. Ng (2023). Approximate Factor Models with Weaker Loadings. *Journal of Econometrics* 235(2), 1893–1916. 본문의 명제 표기는 저자 원고 v4를 따릅니다. <cite class="article-ref">(<a href="https://arxiv.org/abs/2109.03773v4">저자 원고 v4</a>)</cite>
- Onatski, A. (2012). Asymptotics of the Principal Components Estimator of Large Factor Models with Weakly Influential Factors. *Journal of Econometrics* 168(2), 244–258. <cite class="article-ref">(<a href="https://doi.org/10.1016/j.jeconom.2012.01.034">원문</a>)</cite>
- Freyaldenhoven, S. (2022). Factor Models with Local Factors — Determining the Number of Relevant Factors. *Journal of Econometrics* 229(1), 80–102. <cite class="article-ref">(<a href="https://simonfreyaldenhoven.github.io/papers/local_factors.pdf">저자 원고</a>)</cite>
- Jin, S., K. Miao & L. Su (2021). On Factor Models with Random Missing: EM Estimation, Inference, and Cross Validation. *Journal of Econometrics* 222(1), 745–777. <cite class="article-ref">(<a href="https://doi.org/10.1016/j.jeconom.2020.08.002">원문</a>)</cite>
- Xiong, R. & M. Pelger (2023). Large Dimensional Latent Factor Modeling with Missing Observations and Applications to Causal Inference. *Journal of Econometrics* 233(1), 271–301. <cite class="article-ref">(<a href="https://arxiv.org/abs/1910.08273v6">저자 원고 v6</a>)</cite>
- Hamilton, J. D., X. Ma & J. Xi (2026). Principal Component Analysis for a Mix of Stationary and Nonstationary Variables. arXiv 2608.23732v1. <cite class="article-ref">(<a href="https://arxiv.org/abs/2608.23732v1">원문</a>)</cite>
- Baek, C., S. Moon & S. Lee (2026). A Korean Macroeconomic Database for Data-Rich Policy Analysis and U.S.–Korea Dependence. arXiv 2509.16115v4, 2026년 10월 4일 개정. <cite class="article-ref">(<a href="https://arxiv.org/abs/2509.16115v4">저자 원고</a>)</cite>
- Kaiser, H. F. (1958). The Varimax Criterion for Analytic Rotation in Factor Analysis. *Psychometrika* 23(3), 187–200. <cite class="article-ref">(<a href="https://doi.org/10.1007/BF02289233">원문</a>)</cite>
- Davis, C. & W. M. Kahan (1970). The Rotation of Eigenvectors by a Perturbation. III. *SIAM Journal on Numerical Analysis* 7(1), 1–46. <cite class="article-ref">(<a href="https://doi.org/10.1137/0707001">원문</a>)</cite>


### C.2 관련 글

- 자산가격 연구에서는 여러 수익률 요인 후보의 통계적 유의성과 재현성을 각각 평가합니다 <cite class="article-ref">(<a href="/post/recent-research-econometrics/#ko-s7-1">주영민, 2026, 7절</a>)</cite>.
- [경제와 머신러닝 기반의 인공지능 (시리즈 1편, 2023.7)](/post/econml_ai/)
- [기계학습의 분류와 경제학적 접근 (시리즈 2편, 2023.8)](/post/ml_category/)
- [지도학습의 경제학: 예측과 인과 사이 (시리즈 3편, 2026.7)](/post/analysis_prediction_vs_causation/)
- [잔차끼리의 회귀: 이중 머신러닝(DML)의 수학과 401(k) 재추정 (시리즈 4편, 2026.8)](/post/analysis_dml_401k/)
- [경제 전망은 왜 빗나가는가: 35년의 데이터, 그리고 하나의 실험 (2026.7)](/post/analysis_forecast_errors/)

</details>

*이 글은 필자의 개인 의견입니다. 소속 기관의 공식 입장과 무관합니다.*

<script>
(() => {
  function revealAppendix(hash) {
    if (!hash) return;
    let id;
    try { id = decodeURIComponent(hash.slice(1)); } catch { return; }
    const target = document.getElementById(id);
    const appendix = target && target.closest('details.pca-appendix');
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
(function () {
  const anchors = document.querySelectorAll('a.pca-zoom');
  if (!anchors.length || typeof HTMLDialogElement === 'undefined') return;
  const dialog = document.createElement('dialog');
  dialog.className = 'pca-dialog';
  dialog.setAttribute('aria-label', '그림 확대 보기');
  const close = document.createElement('button');
  close.type = 'button';
  close.textContent = '닫기';
  const img = document.createElement('img');
  const viewer = document.createElement('div');
  viewer.className = 'pca-viewer';
  viewer.tabIndex = 0;
  viewer.setAttribute('role', 'region');
  viewer.setAttribute('aria-label', '확대한 그림. 작은 화면에서는 좌우로 이동할 수 있습니다.');
  viewer.append(img);
  dialog.append(close, viewer);
  document.body.appendChild(dialog);
  close.addEventListener('click', () => dialog.close());
  dialog.addEventListener('click', event => { if (event.target === dialog) dialog.close(); });
  anchors.forEach(a => a.addEventListener('click', event => {
    if (event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) return;
    event.preventDefault();
    img.src = a.querySelector('img').src;
    img.alt = a.querySelector('img').alt;
    dialog.showModal();
    viewer.scrollTo(0, 0);
    close.focus();
  }));
})();
</script>
