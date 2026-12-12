---
title: "프론티어 AI 모델의 비용과 성능 비교"
date: 2026-12-12T09:00:00+09:00
images:
  - "images/post/frontier-llm-cost-performance.png"
description: "GPT, Claude, Gemini 아홉 모델의 41가지 추론 설정을 비교했습니다. 경제학 논문을 재현하는 과정에서 벤치마크의 성공 기준과 연구자의 검토 시간이 비용 비교에 미치는 영향을 살펴봅니다."
summary: "종합지수 62.2점을 기록한 세 설정의 과제당 평균 비용은 2.74달러에서 14.83달러까지 달랐습니다. 연구자가 회귀분석 표 한 장을 재현할 때는 AI 사용료에 더해 오류를 고치고 결과를 검증하는 시간도 비용으로 고려해야 합니다."
categories: ["AI_분석"]
tags: ["AI", "LLM", "ECONOMICS", "BENCHMARK"]
type: "regular"
balanceCardTitle: true
draft: false
---


<style>
.article-section .article-header h1,#article-content :is(h2,h3),.article-toc summary{color:#142667;word-break:keep-all}
#article-content a,.article-toc a{color:#243e83;text-underline-offset:.18em}
#article-content a:hover,.article-toc a:hover{color:#b01630}
.article-section .article-toc{background:#f4f6fa;border-color:#d4dbe6;border-left:3px solid #b01630}
.article-toc__body a{word-break:keep-all;overflow-wrap:anywhere}
#article-content blockquote{border:0;border-left:3px solid #243e83;background:#f4f6fa;padding:1em 1.25em;margin:1.35em 0 1.8em}
#article-content blockquote::before,#article-content blockquote::after{display:none}
#article-content blockquote p{font-size:1em;font-style:normal;color:#263e66;line-height:1.8;margin:0}
.ae-scope{display:flex;align-items:center;gap:1em;justify-content:space-between;color:#40557a;font-size:.95em;line-height:1.55;word-break:keep-all}
#article-content .ae-scope a{display:inline-flex;align-items:baseline;gap:.48em;background:#152e66;color:white;border-radius:4px;padding:.59em .87em;white-space:nowrap;text-decoration:none;font-size:.97em;font-weight:600}
#article-content .ae-scope a:hover{background:#253f88}
.ae-scope small{color:#d9e2f5}
.ae-scope .ae-editions{display:flex;flex-wrap:wrap;gap:.55em;flex-shrink:0;max-width:100%}
#article-content .ae-editions a:last-child{background:#eff3fa;color:#152e66}
#article-content .ae-editions a:last-child small{color:#4b6083}
#article-content .ae-editions a:last-child:hover{background:#e0e8f7}
#article-content :is(.ae-table,.ae-figure,.ae-extra){scroll-margin-top:7rem}
#article-content .display-ref{white-space:nowrap}
#article-content .ae-table,#article-content .ae-figure{margin:1.85em 0 2em;min-width:0;max-width:100%;word-break:keep-all}
.ae-scroll-tip{display:none}
.ae-grid{max-width:100%;overflow-x:auto;overscroll-behavior-inline:contain}
#article-content .ae-grid table{display:table;width:100%;min-width:525px;margin:0;border-collapse:collapse;font-variant-numeric:tabular-nums;font-size:.92em;line-height:1.52;color:#273955}
#article-content .ae-grid caption{display:table-caption;caption-side:top;word-break:keep-all;font-weight:700;color:#142667;text-align:left;font-size:1.05em;padding:.3em 0 .65em}
#article-content .ae-grid :is(th,td){border:1px solid #cbd5e3;padding:.51em .62em;vertical-align:middle;white-space:normal;word-break:keep-all}
#article-content .ae-grid thead th{color:#142667;background:#e8edf6;white-space:nowrap}
#article-content .ae-grid tbody th{background:#f4f6fa;color:#273955;font-weight:600}
#article-content .ae-grid tbody tr:nth-child(2n) td{background:#fbfcfe}
#article-content .ae-grid .ae-r{text-align:right;white-space:nowrap}
#article-content .ae-grid .ae-l{text-align:left}
#article-content .ae-grid .ae-c{text-align:center}
#article-content .ae-table[data-measurement] table{min-width:680px;font-size:.81em}
#article-content .ae-table[data-measurement] table :is(th,td){white-space:nowrap;padding:.45em .5em}
#article-content .ae-table[data-measurement] tbody th{position:sticky;left:0;box-shadow:inset -1px 0 #cbd5e3}
#article-content .ae-figure>a{display:block;cursor:zoom-in}
#article-content .ae-figure img{display:block;width:100%;height:auto;border:1px solid #d4dbe6;border-radius:3px;box-shadow:none;margin:0}
#article-content .ae-figure figcaption{font-size:1em;text-align:left;padding:.72em 0 0;margin:0;line-height:1.55;font-style:normal}
#article-content .ae-figure figcaption strong{font-size:.97em;color:#142667}
#article-content .ae-note,#article-content .ae-source{display:grid;grid-template-columns:max-content minmax(0,1fr);gap:.42em;align-items:baseline;color:#46556b;font-size:.90em;line-height:1.7;overflow-wrap:anywhere}
#article-content :is(.ae-note,.ae-source) span{word-break:keep-all}
.ae-note{margin:.5em 0 .1em}
.ae-note>span:first-child,.ae-source>span:first-child{color:#304369;font-weight:600;white-space:nowrap}
.ae-strip{display:grid;grid-template-columns:45fr 30fr 25fr;gap:2px;margin:1.5em 0}
.ae-strip span{padding:.8em .2em;text-align:center;font-size:.88em;background:#152e66;color:#fff;word-break:keep-all}
.ae-strip span:nth-child(2){background:#365f88}
.ae-strip span:last-child{color:#142667;background:#dee8f2}
.ae-eqs{border-top:1px solid #94a6c1;margin:1.6em 0}
.ae-eqs div{display:grid;grid-template-columns:1fr 1fr auto;gap:.5em;padding:.78em .5em;border-bottom:1px solid #d4dbe6;align-items:center;font-size:.94em;color:#324a70;word-break:keep-all}
.ae-eqs i{color:#12244a;font-family:Georgia,serif;white-space:nowrap;font-size:1.1em}
#article-content .ae-extra{border:1px solid #cbd5e3;border-radius:5px;margin:.72em 0;background:#fff}
#article-content .ae-extra>summary{display:flex;align-items:center;justify-content:space-between;list-style:none;cursor:pointer;gap:1em;padding:1em 1.12em;line-height:1.5;border-radius:4px}
.ae-extra>summary::-webkit-details-marker{display:none}
#article-content .ae-extra>summary h2{margin:0;padding:0;font-size:1em;font-weight:700;border:0;line-height:1.5;word-break:keep-all}
#article-content .ae-extra>summary h2::after,#article-content .ae-extra>summary h2::before{display:none}
#article-content .ae-extra>summary::after{content:"";border-right:2px solid #264880;border-bottom:2px solid #264880;transform:rotate(45deg);width:9px;height:9px;flex-shrink:0;margin-right:.27em;margin-top:-.25em}
#article-content .ae-extra[open]>summary::after{transform:rotate(225deg);margin-top:.23em}
#article-content .ae-extra[open]>summary,.ae-extra>summary:hover{background:#f4f6fa}
#article-content .ae-extra[open]>summary{border-bottom:1px solid #d4dbe6;margin-bottom:1.2em}
#article-content .ae-extra>:not(summary){margin-left:1.05rem;margin-right:1.05rem}
#article-content .ae-extra h3{font-size:1.08em;margin-top:1.7em}
#article-content .ae-context{font-size:.91em;color:#46556b}
#article-content .ae-links{display:grid;grid-template-columns:minmax(7rem,25%) 1fr;line-height:1.65;color:#304369;font-size:.94em;word-break:keep-all}
#article-content .ae-links :is(dd,dt){margin:0;padding:.65em .2em;border-bottom:1px solid #dfe5ee}
.ae-links dd a{display:inline-block;margin-right:1em}
.ae-collection>div{display:grid;grid-template-columns:5em minmax(0,1fr) auto;align-items:baseline;gap:.45em;padding:.78em 0;border-bottom:1px solid #d9e3ef;font-size:.93em}
.ae-collection a{overflow-wrap:anywhere}
.ae-collection>div a:last-child{font-weight:600}
#article-content .ae-extra>:last-child{margin-bottom:1.35em}
#article-content .ae-personal{font-size:.9em;color:#50617b;margin-top:1.55em}
.ae-dialog{box-sizing:border-box;padding:0 .9em 1em;border:0;width:min(1170px,96vw);max-width:96vw;max-height:96vh;margin:auto;border-radius:5px}
.ae-dialog::backdrop{background:#101d36c9}
.ae-dialog button{display:block;position:sticky;top:0;left:100%;margin-left:auto;border:0;background:white;color:#142667;padding:.77em;font-weight:600;cursor:pointer}
.ae-dialog img{display:block;width:100%;max-height:86vh;object-fit:contain}
.ae-extra summary:focus-visible,.ae-grid:focus-visible,.ae-zoom:focus-visible{outline:2px solid #b01630;outline-offset:2px}
@media screen and (max-width:554px){
#article-content .ae-scroll-tip{display:block;margin:0 0 .4em;color:#53688b;font-size:.8em;font-weight:400;line-height:1.6;text-align:right}
#article-content .ae-grid caption{position:sticky;left:0;word-break:keep-all;max-width:calc(100vw - 4rem)}
}
@media(max-width:640px){
.ae-scope{align-items:start;flex-direction:column;gap:.75em}
#article-content .ae-grid caption{max-width:calc(100vw - 4rem)}
#article-content .ae-grid table{font-size:.85em}
#article-content .ae-extra>summary{padding:.88em .8em}
#article-content .ae-extra>:not(summary){margin-left:.73rem;margin-right:.73rem}
#article-content .ae-links{display:block}
#article-content .ae-links dt{border:0;padding-bottom:0}
.ae-strip b{display:block}
.ae-eqs div{font-size:.85em;grid-template-columns:1fr auto auto}
.ae-collection>div{grid-template-columns:1fr auto}
.ae-collection a:nth-child(2){grid-row:2;grid-column:1/-1}
.ae-dialog img{min-width:770px}
}
@media print{.ae-grid{overflow:visible}#article-content .ae-grid table{font-size:8.4pt!important;min-width:0!important}.ae-scope a,.ae-extra>summary::after{display:none!important}.ae-figure,.ae-table:not([data-measurement]){break-inside:avoid}}
.article-section .article-header h1,#article-content h2,#article-content h3,.ae-scope>span{text-wrap:balance}
#article-content .ae-scope>span{word-break:keep-all}
#article-content p .ae-term,#article-content blockquote p .ae-term{display:inline!important;white-space:nowrap;font:inherit!important;color:inherit!important;margin:0!important;padding:0!important;letter-spacing:inherit;text-transform:none}
#article-content blockquote p .ae-term::before,#article-content blockquote p .ae-term::after{content:none}
#article-content p{word-break:keep-all;overflow-wrap:anywhere}

</style>

<div class="ae-scope"><span>GPT, Claude, Gemini의 추론 강도별 벤치마크와 경제학 연구 사례</span><div class="ae-editions"><a href="/documents/frontier-llm-cost-performance/frontier-llm-cost-and-performance-2026-12-12.pdf" download>PDF 내려받기 <small>36쪽</small></a><a href="/post/ai-models-brief/">요약판 보기 <small>2쪽</small></a></div></div>

> 종합지수 62.2점을 기록한 세 설정의 과제당 평균 비용은 2.74달러에서 14.83달러까지 달랐습니다. 연구자가 회귀분석 표 한 장을 재현할 때는 AI 사용료에 더해 오류를 고치고 결과를 검증하는 시간도 비용으로 고려해야 합니다.

<p><a href="https://www.aieconlab.com/post/trend16_intelligence_price/">지난 7월</a>에는 주요 인공지능(AI) 모델의 토큰 단가(token price)와 과제당 비용을 비교했습니다. 토큰은 모델이 글을 읽고 쓸 때 사용하는 단위입니다. 개발사는 보통 입력과 출력 각각 100만 토큰에 적용하는 단가를 공시합니다. 당시 두 모델은 출력 단가가 세 배 차이 났지만 과제당 비용 차이는 1센트에 그쳤습니다. 반대로 단가가 같은 두 모델은 토큰 사용량이 달라 과제당 비용이 13% 차이 났습니다.</p>

<p>이때는 모델이 과제를 한 번 수행하면 한 건으로 셌습니다. 연구자가 원하는 결과를 얻기까지 여러 번 실행해야 한다면 한 건의 기준도 달라집니다. 가령 가구소득과 소비지출의 관계를 추정한 논문에서 회귀분석 표 한 장을 재현한다고 가정합니다.</p>

<p>AI가 작성한 표에서 소득의 회귀계수는 원 논문과 소수점 셋째 자리까지 일치했지만 관측치 수가 더 많았습니다. 두 프로그램을 대조해 보니 원 논문에서는 소득을 밝히지 않은 가구를 제외했습니다. AI가 작성한 코드는 이들 가구의 소득을 0으로 처리했습니다.</p>

<p>계수만 대조하는 검사라면 이 표는 통과합니다. 그러나 원 논문의 분석 표본까지 재현하려면 소득이 0인 가구와 소득을 밝히지 않은 가구를 구분하도록 코드를 고쳐 다시 추정해야 합니다. 이렇게 재현한 표 한 장의 비용에는 두 차례의 실행에 든 사용료와 연구자가 오류를 찾아 바로잡는 데 쓴 시간의 가치가 모두 포함됩니다. 이 글에서는 벤치마크의 과제당 비용에서 출발해 검증을 마친 결과 한 건의 비용을 계산하는 방법을 살펴봅니다.</p>

<p>새 모델이 잇따라 출시되면서 정답률과 사용료를 서로 다른 발표 자료에서 찾아 비교하기가 어려워졌습니다. 같은 모델도 추론 강도(reasoning effort)에 따라 점수와 비용이 달라집니다. 2026년 12월 12일을 기준으로 아홉 모델의 41가지 설정을 조사했습니다. 벤치마크(benchmark)별로 점수와 과제당 평균 비용을 한 그림에 표시했습니다. 이 비용에는 연구자의 검토 시간이 포함돼 있지 않습니다.</p>

<p>벤치마크는 여러 모델에 같은 과제를 주고 정해진 기준으로 결과를 채점합니다. 서두의 회귀표처럼 채점 기준에 따라 같은 답도 합격 여부가 달라집니다. 1절부터 3절까지는 성과가 같을 때 비용이 얼마나 드는지, 예산이 같을 때 어떤 성과를 얻는지 비교합니다. 4절부터 7절까지는 평가에서 확인한 능력이 경제학 연구의 어느 단계에 해당하는지 살펴봅니다. 8절에서는 한 논문을 재현하는 과정을 따라가며 연구자의 검토 시간이 비용 비교에 미치는 영향을 계산합니다.</p>

## 1. 한 번의 성공과 매번 성공한 업무의 구분 {#sec-1}

<p>회귀표의 사례에서는 같은 표본을 사용했는지 확인하는 일이 재현의 기준이었습니다. 매월 고용통계를 갱신하는 업무라면 그 기준에 반복 가능성도 포함됩니다. 프로그램은 이번 달 보고서를 정확히 작성하고 다음 달에도 같은 절차를 정확히 수행해야 합니다.</p>

<p>예를 들어 고용통계의 전월 수치가 수정되면 이번 달 보고서의 전월 대비 증감은 수정치로 계산해야 합니다. 이미 배포한 지난달 보고서는 당시 수치대로 보존해야 합니다. 연구자가 매번 두 파일을 대조해야 한다면 검토 부담을 판단할 때 한 번이라도 성공한 업무의 비율보다 매번 성공한 업무의 비율이 더 유용할 수 있습니다.</p>

<p>업무용 소프트웨어를 평가하는 Zapier의 AutomationBench에서는 이 두 비율을 구분할 수 있습니다. <a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>은 네 가지 설정으로 같은 업무 100개를 각각 다섯 번씩 수행한 결과입니다. 어느 설정에서나 다섯 번 모두 성공한 업무는 45개였습니다.</p>

<div class="ae-table" id="tab-1-1"><div role="region" tabindex="0" aria-label="[표1-1] 다섯 번 모두 성공한 업무 수가 같은 네 설정의 평균 비용과 성공률" class="ae-grid"><table><caption>[표1-1] 다섯 번 모두 성공한 업무 수가 같은 네 설정의 평균 비용과 성공률<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">모델</th><th scope="col" class="ae-l">강도</th><th scope="col" class="ae-r">모두 성공</th><th scope="col" class="ae-r">개별 성공</th><th scope="col" class="ae-r">평균 비용</th></tr></thead><tbody><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">xhigh</td><td class="ae-r">45 / 100</td><td class="ae-r">305 / 500</td><td class="ae-r">$0.89</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">max</td><td class="ae-r">45 / 100</td><td class="ae-r">304 / 500</td><td class="ae-r">$1.18</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">HIGH</td><td class="ae-r">45 / 100</td><td class="ae-r">275 / 500</td><td class="ae-r">$4.52</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">max</td><td class="ae-r">45 / 100</td><td class="ae-r">315 / 500</td><td class="ae-r">$5.27</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>비용은 과제당 평균 금액이며 단위는 미국 달러입니다. Gemini 4 Carbon에는 할인 전 표준 토큰 단가를 적용했습니다. 비교 대상인 아홉 모델 중 45%에 해당하는 네 설정을 제시했습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://zapier.com/benchmarks/gpt6_3-astra-report">Zapier, AutomationBench 1.5.3 순위표와 GPT-6.3 Astra 평가 보고서</a></span></div></div>

<p>나머지 55개 업무에서도 일부 시도는 성공했습니다. 개별 실행을 기준으로 집계하면 500회 중 성공 횟수는 275회에서 315회까지 달랐습니다. 매번 성공한 업무 수는 45개로 같습니다. 다만 매번 성공한 업무가 네 설정에서 모두 같았는지는 공개된 집계표로 확인할 수 없습니다. 매번 성공한 업무의 비율을 45%로 고정해 비교하면 과제당 평균 비용은 최대 약 5.9배 차이가 납니다.</p>

### 1.1 예산을 늘렸을 때의 추가 성과 {#sec-1-1}

<p><a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>의 네 설정만 비교하면 과제당 평균 비용이 가장 낮은 설정은 <span class="ae-term">GPT-6.3 Astra</span>의 xhigh입니다. 이 설정으로 업무 100개를 한 번씩 처리할 때 예상 지출은 89달러입니다. 같은 모델의 max를 사용하면 118달러가 듭니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#tab-1-2" class="display-ref">[표1-2]</a>와 같이 예산이 100달러이면 xhigh만 선택할 수 있고 120달러이면 max도 선택할 수 있습니다. 두 설정에서 다섯 번 모두 성공한 업무 수는 같습니다. 여기서 89달러와 118달러는 각 업무를 한 번씩 실행할 때의 예상액입니다. 다섯 번의 반복 평가에서 얻은 45건을 이 비용으로 완료했다는 의미로 해석할 수는 없습니다.</p>

<div class="ae-table" id="tab-1-2"><div role="region" tabindex="0" aria-label="[표1-2] 예산을 늘릴 때 선택할 수 있는 GPT-6.3 Astra의 두 설정" class="ae-grid"><table><caption>[표1-2] 예산을 늘릴 때 선택할 수 있는 GPT-6.3 Astra의 두 설정<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-r">100건의 예산</th><th scope="col" class="ae-l">한도 안의 설정</th><th scope="col" class="ae-r">예상 지출</th><th scope="col" class="ae-r">매번 성공한 업무</th></tr></thead><tbody><tr><th scope="row" class="ae-r">100달러</th><td class="ae-l">xhigh</td><td class="ae-r">89달러</td><td class="ae-r">45건</td></tr><tr><th scope="row" class="ae-r">120달러</th><td class="ae-l">xhigh</td><td class="ae-r">89달러</td><td class="ae-r">45건</td></tr><tr><th scope="row" class="ae-r">120달러</th><td class="ae-l">max</td><td class="ae-r">118달러</td><td class="ae-r">45건</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>예상 지출은 한 번씩 100건을 수행하는 비용입니다. 마지막 열은 별도로 다섯 번씩 실행한 평가 결과입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>에 실린 네 설정에 한정해 필자 계산</span></div></div>

<p>이 비교에서는 통계표를 안정적으로 갱신하는 능력을 중시했습니다. 그러나 보고서 각주를 읽고 전월 수치가 수정됐다는 사실을 찾아내는 일까지 맡기려면 문서 분석 능력도 평가해야 합니다. 두 작업의 성과를 하나의 점수로 합칠 때는 각각의 배점이 순위에 영향을 미칩니다.</p>

<p>지난 8월에는 <a href="https://www.aieconlab.com/post/trend21_dokpamo_2nd_eval/">독자 AI 파운데이션 모델 2차 평가</a>를 살펴봤습니다. 국제 지수에서 가장 높은 점수를 받은 팀은 이 평가에서 탈락했습니다. 그 지수의 배점은 100점 중 25점이었습니다. 나머지 75점을 다른 항목에 배정했기 때문에 국제 지수만으로는 종합 순위를 알 수 없었습니다.</p>

<p>연구자가 모델을 비교할 때도 개별 과제의 점수와 종합지수의 배점을 함께 확인해야 합니다. 2절에서는 모델과 추론 설정별로 비용이 달라지는 원인을 살펴보고 3절에서는 여러 과제에 가중치를 부여했을 때 비용과 점수가 어떻게 달라지는지 분석합니다.</p>

## 2. 모델과 추론 설정을 구분하는 기준 {#sec-2}

<p>11월 18일에는 OpenAI의 GPT 두 종과 Anthropic의 Claude 세 종, Google의 Gemini 세 종을 비교했습니다. 이번에는 <span class="ae-term">GPT-6.3 Astra</span>를 추가했습니다. 이전 세대인 <span class="ae-term">GPT-6.2 Astra</span>를 포함한 기존 여덟 모델을 유지해 같은 평가에서 세대별 변화도 비교할 수 있도록 했습니다.</p>

<p>앞서 같은 <span class="ae-term">GPT-6.3 Astra</span>에서도 xhigh와 max의 비용이 달랐습니다. 이를 구분하기 위해 <a href="/post/frontier-llm-cost-performance/#tab-2-1" class="display-ref">[표2-1]</a>의 각 모델에서 관측한 추론 설정을 따로 집계했습니다. <span class="ae-term">GPT-6.3 Astra</span>에는 다섯 가지 추론 강도 외에 persistent라는 실행 방식도 있습니다. 이 방식에서는 시간을 지정합니다. 이 여섯 가지를 포함해 아홉 모델에서 관측한 설정은 모두 41가지입니다.</p>

<div class="ae-table" id="tab-2-1"><div role="region" tabindex="0" aria-label="[표2-1] 모델별 추론 설정의 범위와 텍스트 100만 토큰당 표준 API 단가" class="ae-grid"><table><caption>[표2-1] 모델별 추론 설정의 범위와 텍스트 100만 토큰당 표준 API 단가<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">모델</th><th scope="col" class="ae-l">설정 범위</th><th scope="col" class="ae-r">설정 수</th><th scope="col" class="ae-r">입력</th><th scope="col" class="ae-r">출력</th></tr></thead><tbody><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">low부터 max, persistent</td><td class="ae-r">6</td><td class="ae-r">8.00</td><td class="ae-r">40.00</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">low부터 max</td><td class="ae-r">5</td><td class="ae-r">8.00</td><td class="ae-r">40.00</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">low부터 max</td><td class="ae-r">5</td><td class="ae-r">2.00</td><td class="ae-r">10.00</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">low부터 max</td><td class="ae-r">5</td><td class="ae-r">8.00</td><td class="ae-r">40.00</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">low부터 max</td><td class="ae-r">5</td><td class="ae-r">4.00</td><td class="ae-r">20.00</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">low부터 max</td><td class="ae-r">5</td><td class="ae-r">2.00</td><td class="ae-r">10.00</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">LOW부터 HIGH</td><td class="ae-r">3</td><td class="ae-r">4.00</td><td class="ae-r">20.00</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">LOW부터 XHIGH</td><td class="ae-r">4</td><td class="ae-r">1.50</td><td class="ae-r">7.50</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">LOW부터 HIGH</td><td class="ae-r">3</td><td class="ae-r">4.00</td><td class="ae-r">20.00</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>미국 달러 기준입니다. 짧은 일반 텍스트 요청을 가정해 캐시 할인, 일괄 처리 할인과 장문 할증을 제외했습니다. 설정 수는 이 글에 실은 조합을 셌습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#references">OpenAI, Anthropic, Google의 요금표와 설정 문서. 2026년 12월 12일 기준</a></span></div></div>

<p>모든 평가기관이 41가지 설정을 전부 시험한 것은 아닙니다. 이하 각 그림의 최고점은 해당 평가에서 점수와 비용을 함께 확인한 설정 가운데 가장 높은 값입니다. 개발사별 세 모델 역시 해당 회사의 전체 제품을 대표하지는 않습니다.</p>

### 2.1 개발사별 추론 강도의 명칭과 계산량 {#sec-2-1}

<p>서두의 회귀표에서 소득 계수만 대조하는 작업은 두 표의 숫자를 비교하면 끝납니다. 관측치 수가 달라진 원인까지 밝히려면 원 논문의 각주와 자료 설명서, 결측치를 처리하는 코드를 함께 검토해야 합니다. 같은 표를 비교하는 과제라도 필요한 추론의 범위가 달라집니다.</p>

<p>추론 강도는 모델이 답을 생성할 때 추론에 얼마나 많은 자원을 쓸지 조절하는 설정입니다. 개발사에 따라 설정의 명칭과 단계가 다릅니다. Google은 추론 수준(thinking level)이라는 용어를 사용합니다. <a href="/post/frontier-llm-cost-performance/#tab-2-2" class="display-ref">[표2-2]</a>에는 각 모델에서 선택할 수 있는 상대적인 강도에 따라 개발사별 명칭을 배열했습니다.</p>

<div class="ae-table" id="tab-2-2"><div role="region" tabindex="0" aria-label="[표2-2] 개발사별 추론 설정과 각 단계의 의미" class="ae-grid"><table><caption>[표2-2] 개발사별 추론 설정과 각 단계의 의미<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">OpenAI</th><th scope="col" class="ae-l">Anthropic</th><th scope="col" class="ae-l">Google</th><th scope="col" class="ae-l">모델별 설정의 의미</th></tr></thead><tbody><tr><th scope="row" class="ae-l">low</th><td class="ae-l">low</td><td class="ae-l">LOW</td><td class="ae-l">짧은 검토로 답을 내는 낮은 강도</td></tr><tr><th scope="row" class="ae-l">medium</th><td class="ae-l">medium</td><td class="ae-l">MEDIUM</td><td class="ae-l">낮은 강도보다 검토에 여유를 둔 중간 단계</td></tr><tr><th scope="row" class="ae-l">high</th><td class="ae-l">high</td><td class="ae-l">HIGH</td><td class="ae-l">여러 단계의 풀이를 허용하는 높은 강도</td></tr><tr><th scope="row" class="ae-l">xhigh</th><td class="ae-l">xhigh</td><td class="ae-l">XHIGH</td><td class="ae-l">high보다 더 많은 추론을 허용하는 단계</td></tr><tr><th scope="row" class="ae-l">max</th><td class="ae-l">max</td><td class="ae-l">없음</td><td class="ae-l">이 표의 GPT와 Claude가 지원하는 최고 강도</td></tr><tr><th scope="row" class="ae-l">persistent</th><td class="ae-l">없음</td><td class="ae-l">없음</td><td class="ae-l">시간 한도 안에서 다른 접근을 시도하는 모드</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>XHIGH는 이 표본에서 Gemini 4 Hydrogen에만 있습니다. 추론 강도에 따라 도구 호출과 답변 분량도 달라질 수 있습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#references">OpenAI Reasoning, Anthropic Effort, Google Thinking 문서</a></span></div></div>

<p>같은 행에 있는 high라도 개발사마다 배정한 계산량이 다를 수 있습니다. 한 모델에서 high를 max로 바꾸었을 때 추가로 사용할 토큰 수도 일정하지 않습니다. 따라서 각 그림에서는 같은 모델의 인접한 추론 강도만 선으로 연결했습니다.</p>

<p>강도를 높여도 실제로 사용한 토큰 수가 줄면 비용은 낮아질 수 있습니다. 그림에서 두 점을 잇는 선이 왼쪽으로 향하는 경우입니다. <span class="ae-term">GPT-6.3 Astra</span>의 persistent는 강도 대신 시간 한도를 지정하므로 다른 점과 연결하지 않았습니다. 이 차이는 7절에서 다시 다룹니다.</p>

### 2.2 토큰 단가와 과제당 비용의 관계 {#sec-2-2}

<p><a href="/post/frontier-llm-cost-performance/#tab-2-1" class="display-ref">[표2-1]</a>에서 <span class="ae-term">GPT-6.3 Astra</span>와 <span class="ae-term">Claude Fable 5.2</span>의 단가는 입력 100만 토큰당 8달러, 출력 100만 토큰당 40달러로 같습니다. 그런데 두 모델을 모두 max로 설정했을 때 <a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>의 자동화 과제 한 건에 든 평균 비용은 각각 1.18달러와 5.27달러였습니다.</p>

<p>단가가 같아도 한 번의 요청에 드는 금액은 사용량에 따라 달라집니다. 입력 토큰(input tokens) 수와 과금 대상 출력 토큰(output tokens) 수에 각각의 단가를 곱해 두 금액을 합산합니다. 모델이 도구로 조회한 자료를 다시 읽으면 입력이 늘고 최종 답변이 짧더라도 추론 토큰(reasoning tokens)에 요금이 부과될 수 있습니다.</p>

<div class="ae-table" id="tab-2-3"><div role="region" tabindex="0" aria-label="[표2-3] 입력 10만 토큰을 고정했을 때 출력에 따른 요금 변화" class="ae-grid"><table><caption>[표2-3] 입력 10만 토큰을 고정했을 때 출력에 따른 요금 변화<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">과금 대상 출력</th><th scope="col" class="ae-r">입력 비용</th><th scope="col" class="ae-r">출력 비용</th><th scope="col" class="ae-r">합계</th></tr></thead><tbody><tr><th scope="row" class="ae-l">1만 토큰</th><td class="ae-r">0.10 × 8 = 0.80</td><td class="ae-r">0.01 × 40 = 0.40</td><td class="ae-r">1.20</td></tr><tr><th scope="row" class="ae-l">3만 토큰</th><td class="ae-r">0.10 × 8 = 0.80</td><td class="ae-r">0.03 × 40 = 1.20</td><td class="ae-r">2.00</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>토큰 수를 100만 단위로 환산한 뒤 단가를 곱했습니다. 금액은 미국 달러입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#tab-2-1" class="display-ref">[표2-1]</a>의 단가를 적용한 필자의 계산 예시</span></div></div>

<p><a href="/post/frontier-llm-cost-performance/#tab-2-3" class="display-ref">[표2-3]</a>에서 입력 10만 토큰에 드는 비용은 0.80달러입니다. 출력이 1만 토큰에서 3만 토큰으로 늘면 출력 비용은 0.40달러에서 1.20달러로 늘고 총액은 1.20달러에서 2달러로 증가합니다. 이 계산은 같은 단가에서 비용이 달라지는 원리를 설명한 예입니다. 실제 평가에서는 캐시 할인과 장문 할증 등도 영향을 줄 수 있어 평가기관이 공개한 비용을 사용했습니다.</p>

<p>평가에 실패한 요청에도 비용이 듭니다. 가령 100건을 처리하는 데 100달러를 지출했고 그중 80건이 기준을 통과했다고 가정합니다. 아래 두 값은 같은 지출을 서로 다른 기준으로 나눈 결과입니다. 이 예를 그림으로 옮기면 가로축에 표시할 값은 전체 실행을 기준으로 한 1달러입니다. 통과한 한 건당 지출은 1.25달러이고 여기에도 연구자의 검토 시간은 포함되지 않습니다.</p>

<div class="ae-eqs"><div><span>한 번 실행하는 데 든 평균 비용</span><span>100달러 ÷ 100건 = 1.00달러</span></div><div><span>기준을 통과한 한 건당 지출</span><span>100달러 ÷ 80건 = 1.25달러</span></div></div>

## 3. 종합지수에 반영된 아홉 가지 평가 {#sec-3}

<p>지금까지는 한 종류의 과제를 놓고 평균 비용을 계산했습니다. 여러 종류의 과제를 묶으면 각 과제에 부여하는 가중치가 평균 비용과 종합점수에 모두 영향을 줍니다. 아티피셜 애널리시스(Artificial Analysis, 이하 AA)는 종합지수(Intelligence Index)를 구성하는 아홉 평가를 네 분야로 나누고 분야별로 25%씩 배정했습니다.</p>

<div class="ae-table" id="tab-3-1"><div role="region" tabindex="0" aria-label="[표3-1] AA Intelligence Index v5.0.2의 분야별 가중치와 세부 평가" class="ae-grid"><table><caption>[표3-1] AA Intelligence Index v5.0.2의 분야별 가중치와 세부 평가<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">영역</th><th scope="col" class="ae-l">평가별 가중치 합계 100%</th></tr></thead><tbody><tr><th scope="row" class="ae-l">지식노동  25%</th><td class="ae-l">AA-Briefcase v1.1  15%,  AutomationBench-AA  5%,  GDP.pdf  5%</td></tr><tr><th scope="row" class="ae-l">코딩  25%</th><td class="ae-l">FrontierCode-AA 2.0  15%,  Terminal-Bench 4.1  10%</td></tr><tr><th scope="row" class="ae-l">과학  25%</th><td class="ae-l">Terminal-Bench-Science 0.1  15%,  CritPt v2 (Hard Subset)  10%</td></tr><tr><th scope="row" class="ae-l">일반 능력  25%</th><td class="ae-l">AA-Omniscience v1.1  15%,  HLE-Diamond  10%</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>AutomationBench-AA는 657개 과제를 한 번씩 수행합니다. Zapier가 100개 업무를 반복해 채점한 <a href="/post/frontier-llm-cost-performance/#fig-6-2" class="display-ref">[그림6-2]</a>와는 평가 조건이 다릅니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://artificialanalysis.ai/methodology/intelligence-benchmarking">Artificial Analysis, Intelligence Benchmarking</a></span></div></div>

<p><a href="/post/frontier-llm-cost-performance/#tab-3-1" class="display-ref">[표3-1]</a>에서 문서 분석 과제인 GDP.pdf의 가중치는 5%입니다. 공개 소프트웨어의 코드를 수정하는 FrontierCode-AA의 가중치는 그 세 배인 15%입니다. 연구자가 보고서 각주에서 표본의 정의를 찾는 데 시간을 많이 쓴다면 이 배점은 실제 업무 구성과 다를 수 있습니다.</p>

<p>코드 수정, 과학 계산, 문서 분석의 가중치를 합하면 35%입니다. 이 글에서는 세 평가의 점수도 따로 비교합니다. 세 점수는 이미 종합지수에 들어 있습니다. 종합지수까지 네 개의 독립된 시험으로 간주하면 같은 성과를 중복해서 집계하게 됩니다.</p>

<p>AA는 과제당 비용을 합산할 때도 같은 가중치를 적용합니다. 종합지수와 그 비용을 짝지으면 AA가 정한 업무 구성에서 같은 점수를 얻는 데 얼마가 드는지 비교할 수 있습니다. 문서 분석만 맡기는 경우에는 <a href="/post/frontier-llm-cost-performance/#fig-6-1" class="display-ref">[그림6-1]</a>의 점수와 비용이 더 직접적인 비교 자료입니다.</p>

### 3.1 종합지수 62.2점을 기록한 세 설정의 비용 {#sec-3-1}

<p><a href="/post/frontier-llm-cost-performance/#fig-3-1" class="display-ref">[그림3-1]</a>의 세로축은 종합지수, 가로축은 과제당 평균 비용입니다. 두 값을 계산할 때 모두 <a href="/post/frontier-llm-cost-performance/#tab-3-1" class="display-ref">[표3-1]</a>의 가중치를 적용했습니다. 한 점은 모델과 추론 설정의 한 조합입니다. 가로축은 로그 눈금(logarithmic scale)이므로 0.5달러에서 1달러까지와 5달러에서 10달러까지의 거리가 같습니다. 두 구간에서 비용은 모두 두 배로 늘어납니다.</p>

<figure class="ae-figure" id="fig-3-1"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/index.svg" aria-label="[그림3-1] 추론 설정별 과제당 평균 비용과 AA 종합지수 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/index.svg" alt="추론 설정별 과제당 평균 비용과 AA 종합지수. 62.2점에 해당하는 비용은 2.74달러, 4달러, 14.83달러입니다."></a><figcaption><strong>[그림3-1] 추론 설정별 과제당 평균 비용과 AA 종합지수</strong><div class="ae-note"><span>주:</span> <span>가로축은 로그 눈금입니다. 테두리가 있는 점은 효율적 경계에 속합니다. A, B, C는 표시한 지수 값이 62.2점으로 같습니다. 평가 환경은 부록 A에 정리했습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://artificialanalysis.ai/embed/llm-performance-leaderboard">Artificial Analysis, Intelligence Index v5.0.2</a></span></div></figcaption></figure>

<p>소수 첫째 자리까지 표시한 종합지수가 62.2점인 설정은 세 개입니다. <span class="ae-term">GPT-6.3 Astra</span>의 xhigh는 과제당 2.74달러, <span class="ae-term">GPT-6.2 Astra</span>의 max는 4달러, <span class="ae-term">Claude Fable 5.2</span>의 xhigh는 14.83달러입니다. 같은 점수를 얻는 데 든 비용이 최대 약 5.4배 차이 났습니다.</p>

<p>두 세대의 Astra를 모두 max로 설정하면 비용은 4달러에서 6.13달러로 늘고 점수는 1.8점 상승했습니다. 반면 62.2점에 도달하는 비용은 새 모델의 xhigh에서 31.5% 감소했습니다. 세대 교체에 따른 비용 변화의 방향도 추론 강도와 점수 가운데 어느 조건을 고정하는지에 따라 달라집니다.</p>

### 3.2 주어진 예산에서 얻을 수 있는 최고점 {#sec-3-2}

<p>앞에서는 점수를 고정하고 비용을 비교했습니다. 이번에는 과제당 평균 비용의 한도를 3달러로 정하고 그 범위에서 가장 높은 점수를 찾았습니다. <a href="/post/frontier-llm-cost-performance/#fig-3-1" class="display-ref">[그림3-1]</a>의 세로 점선 왼쪽에서 가장 높은 점은 <span class="ae-term">GPT-6.3 Astra</span>의 xhigh입니다. 한도를 4달러로 늘려도 최고점은 62.2점으로 같습니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#fig-3-1" class="display-ref">[그림3-1]</a>의 40개 설정 중 11개에 원을 표시했습니다. 각 점을 기준으로 비용이 같거나 낮으면서 점수가 더 높은 설정은 없습니다. 점수가 같으면서 비용이 더 낮은 설정도 없습니다. 이 점들이 비용과 성능의 효율적 경계(Pareto frontier)를 이룹니다. <a href="/post/frontier-llm-cost-performance/#tab-3-2" class="display-ref">[표3-2]</a>에는 다섯 가지 예산 한도에서 선택한 설정을 제시했습니다.</p>

<div class="ae-table" id="tab-3-2"><div role="region" tabindex="0" aria-label="[표3-2] 과제당 평균 비용의 한도에 따른 종합지수 최고점" class="ae-grid"><table><caption>[표3-2] 과제당 평균 비용의 한도에 따른 종합지수 최고점<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-r">한도</th><th scope="col" class="ae-l">모델</th><th scope="col" class="ae-l">강도</th><th scope="col" class="ae-r">평균 비용</th><th scope="col" class="ae-r">종합지수</th></tr></thead><tbody><tr><th scope="row" class="ae-r">$1</th><td class="ae-l">GPT-6.2 Sol</td><td class="ae-l">xhigh</td><td class="ae-r">$0.65</td><td class="ae-r">55.6점</td></tr><tr><th scope="row" class="ae-r">$3</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">xhigh</td><td class="ae-r">$2.74</td><td class="ae-r">62.2점</td></tr><tr><th scope="row" class="ae-r">$4</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">xhigh</td><td class="ae-r">$2.74</td><td class="ae-r">62.2점</td></tr><tr><th scope="row" class="ae-r">$10</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">max</td><td class="ae-r">$6.13</td><td class="ae-r">64.0점</td></tr><tr><th scope="row" class="ae-r">$30</th><td class="ae-l">Claude Fable 5.2</td><td class="ae-l">max</td><td class="ae-r">$26.54</td><td class="ae-r">64.8점</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>관측한 평균 비용이 한도 이하인 설정에서 최고점을 찾았습니다. 동점이면 평균 비용이 낮은 설정을 표시했습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#fig-3-1" class="display-ref">[그림3-1]</a>의 40개 관측값으로 필자 계산</span></div></div>

<p>4달러 한도에서 <span class="ae-term">GPT-6.2 Astra</span>의 max도 62.2점을 얻습니다. 그러나 같은 점수를 2.74달러로 얻을 수 있으므로 이 설정은 경계에서 제외됩니다. 4달러의 예산에서 1.26달러를 남기고도 같은 성과를 얻는 경우입니다.</p>

<p>반대로 한도를 10달러에서 30달러로 늘리면 최고점은 64.0점에서 64.8점으로 상승합니다. 실제 선택된 두 설정의 평균 비용 차이는 20.41달러입니다. 이처럼 점수를 높이는 데 드는 추가 비용은 예산 구간에 따라 달라집니다. 같은 예산이라도 평가 과제를 바꾸면 선택할 설정 역시 달라질 수 있습니다.</p>

### 3.3 과제당 3달러로 비교한 일곱 지표 {#sec-3-3}

<p><a href="/post/frontier-llm-cost-performance/#tab-3-3" class="display-ref">[표3-3]</a>은 과제당 평균 비용의 한도를 3달러로 고정하고 일곱 지표에서 각각 최고점을 찾은 결과입니다. 여기서 한 과제는 수학에서는 한 문항, 코드 수정에서는 한 건의 수정 요청에 해당합니다. 개별 요청의 비용이 매번 3달러 이하라는 뜻은 아닙니다.</p>

<div class="ae-table" id="tab-3-3"><div role="region" tabindex="0" aria-label="[표3-3] 평가별 과제당 평균 비용이 3달러 이내일 때의 최고점" class="ae-grid"><table><caption>[표3-3] 평가별 과제당 평균 비용이 3달러 이내일 때의 최고점<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">평가</th><th scope="col" class="ae-l">모델</th><th scope="col" class="ae-l">강도</th><th scope="col" class="ae-r">평균 비용</th><th scope="col" class="ae-r">점수</th></tr></thead><tbody><tr><th scope="row" class="ae-l">종합지수</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">xhigh</td><td class="ae-r">$2.74</td><td class="ae-r">62.2점</td></tr><tr><th scope="row" class="ae-l">격자 추론</th><td class="ae-l">GPT-6.2 Astra</td><td class="ae-l">xhigh</td><td class="ae-r">$0.4996</td><td class="ae-r">95.83%</td></tr><tr><th scope="row" class="ae-l">수학</th><td class="ae-l">GPT-6.2 Sol</td><td class="ae-l">max</td><td class="ae-r">$0.60</td><td class="ae-r">95.74%</td></tr><tr><th scope="row" class="ae-l">코드 수정</th><td class="ae-l">GPT-6.2 Astra</td><td class="ae-l">medium</td><td class="ae-r">$1.91</td><td class="ae-r">46.56%</td></tr><tr><th scope="row" class="ae-l">과학 계산</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">medium</td><td class="ae-r">$2.40</td><td class="ae-r">73.33%</td></tr><tr><th scope="row" class="ae-l">문서 분석</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">low</td><td class="ae-r">$1.40</td><td class="ae-r">33.40%</td></tr><tr><th scope="row" class="ae-l">업무 자동화</th><td class="ae-l">GPT-6.3 Astra</td><td class="ae-l">xhigh</td><td class="ae-r">$0.89</td><td class="ae-r">45.00%</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>7개 행은 서로 다른 평가 지표입니다. 수학 평가는 2026년 10월, 자동화 평가는 1.5.3 기준입니다. 불완전한 비용 기록을 제외하고 동점이면 비용이 낮은 설정을 선택했습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#tab-b-1" class="display-ref">[표B-1]</a>과 <a href="/post/frontier-llm-cost-performance/#tab-b-2" class="display-ref">[표B-2]</a>의 자료로 필자 계산</span></div></div>

<p>AA의 종합지수, 코드 수정, 과학 계산, 문서 분석에서는 동일한 40가지 설정을 비교했습니다. <span class="ae-term">GPT-6.3 Astra</span>는 종합지수에서 xhigh, 과학 계산에서 medium, 문서 분석에서 low로 설정했을 때 각각 최고점을 기록했습니다. 코드 수정에서는 <span class="ae-term">GPT-6.2 Astra</span>의 medium이 가장 높았습니다.</p>

<p>나머지 세 평가는 비교한 설정 자체가 다릅니다. 수학에서는 비용과 점수를 함께 확인한 설정이 여섯 개입니다. <span class="ae-term">GPT-6.3 Astra</span>는 격자 추론과 수학에서 두 수치를 함께 확보하지 못해 제외했습니다. 이 두 평가에서 순위를 확인할 수 없다는 사실을 낮은 점수로 해석해서는 안 됩니다.</p>

<p>최고점이 어느 연구에 유용한지는 채점 기준에 달려 있습니다. 예를 들어 회귀표를 재현할 때는 자료의 분류 규칙을 찾아 적용하는 일과 주어진 식에서 값을 구하는 일이 모두 필요합니다. 격자 추론은 전자에, 수학 문제 풀이는 후자에 가깝습니다.</p>

## 4. 예시에서 규칙을 찾는 과제와 수학 문제의 채점 {#sec-4}

<p>ARC-AGI-2는 색을 칠한 격자가 어떤 모양으로 바뀌었는지 몇 쌍의 예를 제시합니다. 모델은 예시 모두에 들어맞는 변환 규칙을 찾아 새 격자에 적용합니다. 정답 격자와 한 칸이라도 다르면 해당 출력은 오답입니다. <a href="/post/frontier-llm-cost-performance/#fig-4-1" class="display-ref">[그림4-1]</a>은 ARC Prize가 제한적으로 공개한 120개 과제의 평가 결과입니다.</p>

<figure class="ae-figure" id="fig-4-1"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/arc.svg" aria-label="[그림4-1] ARC-AGI-2의 과제당 비용과 격자 추론 점수 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/arc.svg" alt="ARC-AGI-2의 과제당 비용과 격자 추론 점수. GPT-6.2 Astra의 xhigh와 max에서 95.83%로 같았습니다."></a><figcaption><strong>[그림4-1] ARC-AGI-2의 과제당 비용과 격자 추론 점수</strong><div class="ae-note"><span>주:</span> <span>빈 기호 10개는 사용량 기록이 불완전해 경계 계산에서 제외했습니다. 이 가운데 비용의 하한만 확인한 경우에는 ≥를 붙였습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://arcprize.org/leaderboard">ARC Prize, ARC-AGI-2 제한 공개 평가</a></span></div></figcaption></figure>

<p><span class="ae-term">GPT-6.2 Astra</span>의 추론 강도를 high에서 xhigh로 높이자 점수가 94.58%에서 95.83%로 상승했습니다. max에서는 과제당 비용이 0.4996달러에서 0.9695달러로 늘었지만 점수는 같았습니다. 비용 기록이 불완전한 열 개의 설정은 효율적 경계를 구할 때 제외했습니다.</p>

<p><span class="ae-term">GPT-6.2 Sol</span>도 high와 xhigh에서 85.83%로 같았습니다. 점수가 같아도 오류의 원인에 따라 수정에 드는 시간은 다를 수 있습니다. 변환 규칙을 잘못 추론해도 오답이고 규칙을 정확히 파악한 뒤 마지막 한 칸의 색을 잘못 지정해도 오답입니다. 규칙 하나를 수많은 관측치에 적용하는 연구에서는 전자의 오류가 자료 전체에 영향을 미칠 수 있습니다.</p>

### 4.1 산업분류 개정 전후의 코드로 과거 업종을 추론하는 사례 {#sec-4-1}

<p>산업분류를 개정한 해에는 같은 사업체에 옛 코드와 새 코드를 함께 부여하기도 합니다. 이때 사업체의 특성과 옛 코드는 ARC-AGI-2의 입력 격자에, 새 코드는 정답 격자에 해당합니다. 개정 전 자료에 새 코드를 부여하려면 두 코드가 함께 있는 해의 자료에서 분류 규칙을 찾아야 합니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#tab-4-1" class="display-ref">[표4-1]</a>은 업종 A가 코드 1과 2로 나뉜 가상 사례입니다. 사업체 ‘가’와 ‘나’만 보면 종업원 10명인 곳에 1, 50명인 곳에 2를 부여해도 두 사례가 모두 맞습니다. 의자를 생산하면 1, 책상을 생산하면 2를 부여해도 결과는 같습니다.</p>

<div class="ae-table" id="tab-4-1"><div role="region" tabindex="0" aria-label="[표4-1] 산업분류 개정 전후에 사업체 세 곳에 부여한 코드" class="ae-grid"><table><caption>[표4-1] 산업분류 개정 전후에 사업체 세 곳에 부여한 코드<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-c">사업체</th><th scope="col" class="ae-r">종업원 수</th><th scope="col" class="ae-c">주된 품목</th><th scope="col" class="ae-c">개정 전</th><th scope="col" class="ae-c">개정 후</th></tr></thead><tbody><tr><th scope="row" class="ae-c">가</th><td class="ae-r">10명</td><td class="ae-c">의자</td><td class="ae-c">A</td><td class="ae-c">1</td></tr><tr><th scope="row" class="ae-c">나</th><td class="ae-r">50명</td><td class="ae-c">책상</td><td class="ae-c">A</td><td class="ae-c">2</td></tr><tr><th scope="row" class="ae-c">다</th><td class="ae-r">50명</td><td class="ae-c">의자</td><td class="ae-c">A</td><td class="ae-c">1</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>사업체 ‘다’는 ‘나’와 종업원 수가 같고 ‘가’와 주된 품목이 같습니다. 업종 코드는 설명을 위해 임의로 정했습니다.</span></div><div class="ae-source"><span>자료:</span> <span>필자가 구성한 가상 사례</span></div></div>

<p>두 규칙 가운데 어느 쪽이 맞는지는 사업체 ‘다’의 코드로 구분할 수 있습니다. ‘다’는 종업원이 50명이고 의자를 생산합니다. 규모를 기준으로 하면 코드 2, 품목을 기준으로 하면 코드 1입니다. 실제 코드는 1이므로 종업원 수만으로는 세 사례를 설명할 수 없습니다. 세 사례에 모두 들어맞는 품목 기준을 개정 전 자료에 적용하면 종업원 10명이 책상을 생산하던 사업체의 새 코드는 2입니다.</p>

<p>여기까지가 ARC-AGI-2에서 예시를 보고 새 격자를 완성하는 과정에 해당합니다. 다만 어떤 규칙이 관찰한 세 사례를 모두 설명하더라도 공식 분류 기준과 일치한다는 보장은 없습니다. 통계 작성기관이 매출액이 가장 큰 품목으로 업종을 정했다면 여러 제품을 생산하는 사업체의 품목별 매출 기록도 필요합니다.</p>

<p>과거 매출 기록이 없으면 연구자는 어느 코드가 맞는지 끝내 확인하지 못할 수 있습니다. 분류가 불확실한 사업체를 제외하거나 두 업종에 나누어 배정한 뒤 업종별 고용 증가율이 얼마나 달라지는지 비교해 볼 수 있습니다. 격자 추론 점수만으로는 이 검토에 걸리는 시간을 알 수 없습니다.</p>

### 4.2 수학 논문에서 선정한 47문항의 정답률 {#sec-4-2}

<p>격자 문제에서는 모델이 예시에서 규칙을 찾아야 했습니다. 수학 문제에서는 주어진 조건으로부터 답을 도출해야 합니다. MathArena의 ArXivMath는 수학 논문에서 출제한 문제의 최종 답을 채점합니다. <a href="/post/frontier-llm-cost-performance/#fig-4-2" class="display-ref">[그림4-2]</a>에서는 11월과 마찬가지로 2026년 10월의 47문항을 기준으로 삼았습니다. 비교 대상은 점수와 비용을 모두 확인한 여섯 설정입니다.</p>

<figure class="ae-figure" id="fig-4-2"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/math.svg" aria-label="[그림4-2] ArXivMath 10월 문제의 풀이 비용과 정답률 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/math.svg" alt="ArXivMath 10월 문제의 풀이 비용과 정답률. GPT-6.2 Sol과 Astra의 max가 95.74%로 같은 정답률을 기록했습니다."></a><figcaption><strong>[그림4-2] ArXivMath 10월 문제의 풀이 비용과 정답률</strong><div class="ae-note"><span>주:</span> <span>세로선은 MathArena가 제시한 95% 신뢰구간입니다. 100%를 넘는 구간은 잘랐습니다. 수치와 문제 공개 이후 출시 여부는 <a href="/post/frontier-llm-cost-performance/#tab-b-2" class="display-ref">[표B-2]</a>에 실었습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://matharena.ai/?comp=arxiv--october&amp;view=problem">MathArena, ArXivMath 2026년 10월 47문항</a></span></div></figcaption></figure>

<p><span class="ae-term">GPT-6.2 Sol</span>과 <span class="ae-term">GPT-6.2 Astra</span>의 max는 정답률이 95.74%로 같았습니다. 한 문제에 든 비용은 각각 0.60달러와 2.31달러였습니다. <span class="ae-term">Gemini 4 Carbon</span>의 HIGH와 <span class="ae-term">Claude Fable 5.2</span>의 max는 93.62%를 기록했습니다.</p>

<p>표시된 두 정답률의 차이는 2.12%포인트로 47문항 중 약 한 문항에 해당하는 점수 차이입니다. 그림의 신뢰구간(confidence interval)은 각 설정의 정답률에 관한 정보입니다. 개별 문항에서 어떤 조건을 빠뜨려 오답을 냈는지까지는 알려 주지 않습니다.</p>

### 4.3 이윤극대화 문제에서 고용 제약이 답을 바꾸는 경우 {#sec-4-3}

<p>ArXivMath처럼 최종 답을 채점하는 경제학 문제를 가정합니다. 이 문제에서 요구하는 최종 답은 기업의 최적 노동 투입량입니다. 풀이 과정에서 일계조건(first-order condition)을 정확히 구했더라도 고용 제약을 빠뜨리면 오답이 될 수 있습니다.</p>

<p>노동 투입량 L의 제곱근만큼 생산하는 기업이 생산물 가격 p와 임금 w를 주어진 값으로 받아들인다고 가정합니다. 가격과 임금은 모두 양수입니다. 고용량에 상한이 없을 때 이윤을 극대화하려면 노동의 한계수입생산물이 임금과 같아야 합니다.</p>

<div class="ae-eqs"><div><span>이윤</span><i>π(L) = p√L − wL</i><span>(1)</span></div><div><span>노동 투입의 일계조건</span><i>p / (2√L) = w</i><span>(2)</span></div><div><span>조건을 만족하는 노동량</span><i>L = (p / (2w))²</i><span>(3)</span></div></div>

<p>가격이 4이고 임금이 1이면 일계조건의 해는 L이 4인 지점입니다. 노동의 한계생산물이 점차 감소하므로 이윤은 L이 4가 될 때까지 증가하고 그 이후에는 감소합니다. 고용에 상한이 없는 문제의 정답은 4입니다.</p>

<p>같은 기업의 설비가 허용하는 최대 노동 투입량이 3이면 가능한 범위에서 이윤은 계속 증가합니다. 이번 문제의 정답은 3입니다. 두 문제에서 가격과 임금도, 이윤을 미분한 식도 같지만 최종 답은 다릅니다.</p>

<p>주어진 제약을 반영해 3을 구하는 과정은 수학 평가와 비교할 수 있습니다. 실제 기업에 그런 제약이 있었는지는 연구자가 설비 자료를 확인해 판단해야 합니다. 논문의 모형을 프로그램으로 옮길 때는 이 제약이 계산 과정에도 반영됐는지 검사하는 단계가 추가됩니다.</p>

## 5. 코드 수정 결과를 판정하는 검사 {#sec-5}

<p>고용 상한을 반영하도록 프로그램을 수정해도 검사에 사용한 사례에서 상한이 한 번도 작동하지 않으면 수정 전후의 결과가 같습니다. 이때는 앞 절에서 답이 4에서 3으로 바뀐 사례까지 검사해야 수정 여부를 판별할 수 있습니다. <a href="/post/frontier-llm-cost-performance/#fig-5-1" class="display-ref">[그림5-1]</a>의 FrontierCode-AA 2.0도 기존 소프트웨어를 수정한 뒤 정해진 검사를 거칩니다.</p>

<figure class="ae-figure" id="fig-5-1"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/code.svg" aria-label="[그림5-1] 공개 소프트웨어 수정 과제의 평균 비용과 채점 결과 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/code.svg" alt="공개 소프트웨어 수정 과제의 평균 비용과 채점 결과. 코드 수정 점수는 Claude Fable 5.2의 high가 49.13%, GPT-6.2 Astra의 xhigh가 48.95%입니다."></a><figcaption><strong>[그림5-1] 공개 소프트웨어 수정 과제의 평균 비용과 채점 결과</strong><div class="ae-note"><span>주:</span> <span>132개 과제를 세 번씩 실행했습니다. Stirrup에서 얻은 점수입니다. 한 과제에서 필수 검사를 통과하면 부분 점수를 받을 수 있습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://artificialanalysis.ai/evaluations/frontiercode-2-0">Artificial Analysis, FrontierCode-AA 2.0</a></span></div></figcaption></figure>

<p>공개 소프트웨어 수정 과제 132개를 각각 세 번씩 실행합니다. 필수 검사 중 하나라도 통과하지 못한 시도에는 0점을 부여합니다. 모두 통과한 수정안은 세부 항목별로 채점합니다. 과제별 점수는 같은 비중으로 평균합니다.</p>

<p><span class="ae-term">Claude Fable 5.2</span>의 high는 49.13%, <span class="ae-term">GPT-6.2 Astra</span>의 xhigh는 48.95%로 약 0.18%포인트 차이가 났습니다. 과제당 평균 비용은 각각 9.64달러와 3.75달러로 약 2.6배 차이가 났습니다. 부분 점수가 있으므로 49.13%를 수정안의 채택률로 해석할 수 없습니다. 수정안에 어떤 오류가 남을지는 검사가 다룬 범위에도 달려 있습니다.</p>

### 5.1 교역 상대국을 추가한 프로그램의 두 가지 검사 {#sec-5-1}

<p>FrontierCode-AA의 코드 수정 과제를 무역 자료에 적용한 가상 사례입니다. 연구자는 두 교역 상대국을 대상으로 작성한 프로그램에 세 번째 국가를 추가하려 합니다. 이 프로그램은 교역 상대국의 경제성장률을 각국의 교역액 비중으로 가중평균해 해외 경기 변수를 계산합니다. 수정 뒤에도 국가별 성장률과 가중치가 정확히 대응해야 합니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#tab-5-1" class="display-ref">[표5-1]</a>에서 A국과 B국의 교역액은 60과 40이므로 가중치는 0.6과 0.4입니다. 교역액이 25인 C국을 추가하면 총교역액이 125로 늘어납니다. 세 가중치를 0.48, 0.32, 0.20으로 다시 계산해야 합니다.</p>

<div class="ae-table" id="tab-5-1"><div role="region" tabindex="0" aria-label="[표5-1] 교역 상대국을 추가했을 때 기존 두 나라의 가중치 변화" class="ae-grid"><table><caption>[표5-1] 교역 상대국을 추가했을 때 기존 두 나라의 가중치 변화<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">상대국</th><th scope="col" class="ae-r">교역액</th><th scope="col" class="ae-r">추가 전 가중치</th><th scope="col" class="ae-r">추가 후 가중치</th></tr></thead><tbody><tr><th scope="row" class="ae-l">A국</th><td class="ae-r">60</td><td class="ae-r">0.60</td><td class="ae-r">0.48</td></tr><tr><th scope="row" class="ae-l">B국</th><td class="ae-r">40</td><td class="ae-r">0.40</td><td class="ae-r">0.32</td></tr><tr><th scope="row" class="ae-l">C국</th><td class="ae-r">25</td><td class="ae-r">해당 없음</td><td class="ae-r">0.20</td></tr><tr><th scope="row" class="ae-l">계</th><td class="ae-r">125</td><td class="ae-r">1.00</td><td class="ae-r">1.00</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>분모인 교역액 합계가 100에서 125로 늘었습니다. 교역액 단위는 임의로 정했습니다.</span></div><div class="ae-source"><span>자료:</span> <span>필자가 구성한 가상 사례</span></div></div>

<p>첫 번째 검사는 가중치의 합이 1인지 확인합니다. 기존 값에 C국의 가중치 0.2만 추가한 프로그램은 합이 1.2가 되므로 탈락합니다. 그러나 A국과 B국의 가중치를 서로 바꾸어 적용한 프로그램은 합이 여전히 1이어서 이 검사를 통과합니다.</p>

<p>두 번째 검사에서는 A국과 B국의 성장률이 서로 다른 자료를 사용합니다. 국가명을 기준으로 교역액을 연결했다면 성장률 파일에서 두 나라의 행 순서만 바꿔도 가중평균은 같아야 합니다. 파일의 행 순서대로 두 변수를 곱한 프로그램은 첫 검사를 통과하더라도 두 번째 검사에서 오류가 드러납니다.</p>

<p>행 순서에 의존하는 수정안은 첫 검사만으로 채점하면 통과합니다. 두 검사를 모두 요구하면 탈락합니다. 따라서 코드 수정 점수를 해석하려면 각 검사가 어떤 오류를 가려내는지 알아야 합니다. 실제 수치 계산까지 과제에 포함되면 수정한 프로그램을 실행하다가 계산이 중단된 경우도 평가해야 합니다.</p>

### 5.2 과학 계산을 한 번 실행했을 때의 통과율 {#sec-5-2}

<p>Terminal-Bench-Science에서는 모델이 터미널에서 과학 계산 과제를 수행합니다. 다섯 과학 분야의 70개 과제를 각각 세 번씩 실행합니다. FrontierCode-AA에서는 부분 점수를 부여했지만 여기서는 한 번의 실행에서 모든 검사를 통과했을 때만 1점이고 나머지는 0점입니다. <a href="/post/frontier-llm-cost-performance/#fig-5-2" class="display-ref">[그림5-2]</a>의 세로축은 전체 실행에서 1점을 받은 비율(pass@1)입니다.</p>

<figure class="ae-figure" id="fig-5-2"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/science.svg" aria-label="[그림5-2] 과학 계산을 한 번 실행하는 데 든 비용과 검사 통과율 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/science.svg" alt="과학 계산을 한 번 실행하는 데 든 비용과 검사 통과율. GPT-6.3 Astra의 xhigh는 79.05%, max는 82.86%입니다."></a><figcaption><strong>[그림5-2] 과학 계산을 한 번 실행하는 데 든 비용과 검사 통과율</strong><div class="ae-note"><span>주:</span> <span>70개 과제를 세 번씩 실행했습니다. 해당 실행의 검사를 모두 통과해야 성공으로 셉니다. 실행 프로그램은 mini-swe-agent입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://artificialanalysis.ai/evaluations/terminal-bench-science">Artificial Analysis, Terminal-Bench-Science 0.1</a></span></div></figcaption></figure>

<p><span class="ae-term">GPT-6.3 Astra</span>의 xhigh는 210회 중 166회, max는 174회 통과했습니다. 같은 과제를 세 번 시도해 한 번만 성공했다면 세 번 중 한 번의 성공으로 집계됩니다. 한 번이라도 성공한 과제 수를 셀 때는 분모가 달라집니다.</p>

<p>persistent는 xhigh와 통과 횟수가 같았고 비용은 xhigh의 13배를 넘었습니다. 이 집계에서는 계산을 끝내지 못한 실행과 계산은 끝났지만 결과가 틀린 실행이 모두 0점입니다. 경제학의 모의실험에서는 이 두 경우를 구분해야 결과를 해석할 수 있습니다.</p>

### 5.3 모의실험 한 번의 완수와 표본별 추정 성공의 구분 {#sec-5-3}

<p>개별 표본에서 추정에 실패해도 모의실험 전체는 끝까지 수행할 수 있습니다. 계량경제학의 모의실험(Monte Carlo simulation)으로 신뢰구간의 포함률(coverage probability)을 추정하는 과제를 예로 들 수 있습니다. 모수의 참값을 정해 표본을 반복 생성하고 각 표본에서 구한 신뢰구간이 참값을 포함하는지 확인합니다. 이 사례에서 Terminal-Bench-Science의 실행 한 건에 해당하는 작업은 실험 전체를 수행하고 결과를 보고하는 일입니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#tab-5-2" class="display-ref">[표5-2]</a>는 한 번의 실행에서 1,000개 표본을 생성한 가상 사례입니다. 수치 최적화에 실패한 50개에서는 추정치를 얻지 못했습니다. 나머지 950개 중 903개에서 신뢰구간이 참값을 포함했습니다.</p>

<div class="ae-table" id="tab-5-2"><div role="region" tabindex="0" aria-label="[표5-2] 수치 최적화의 성공 여부와 신뢰구간의 포함률" class="ae-grid"><table><caption>[표5-2] 수치 최적화의 성공 여부와 신뢰구간의 포함률<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">측정한 비율</th><th scope="col" class="ae-r">분자</th><th scope="col" class="ae-r">분모</th><th scope="col" class="ae-r">결과</th></tr></thead><tbody><tr><th scope="row" class="ae-l">추정 성공</th><td class="ae-r">950</td><td class="ae-r">1,000</td><td class="ae-r">95.0%</td></tr><tr><th scope="row" class="ae-l">추정 성공을 조건으로 한 포함률</th><td class="ae-r">903</td><td class="ae-r">950</td><td class="ae-r">95.1%</td></tr><tr><th scope="row" class="ae-l">추정 성공과 참값 포함을 동시에 충족</th><td class="ae-r">903</td><td class="ae-r">1,000</td><td class="ae-r">90.3%</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>모든 표본에서 같은 참값을 사용합니다. 수치 최적화에 실패한 50개에는 신뢰구간이 없습니다.</span></div><div class="ae-source"><span>자료:</span> <span>필자가 구성한 모의실험 예시</span></div></div>

<p>구간을 얻은 표본만 대상으로 하면 포함률은 903을 950으로 나눈 약 95.1%입니다. 새 표본에서 구간을 얻고 그 구간이 참값까지 포함할 확률을 추정하려면 903을 1,000으로 나눕니다. 이 비율은 90.3%입니다. 설명변수의 변동이 작은 표본에서 추정이 자주 실패한다면 두 비율의 차이를 해석할 때 실패한 표본의 특성도 살펴야 합니다.</p>

<p>연구자가 프로그램에 실패한 표본 수와 두 비율을 모두 보고하도록 요구했다고 가정합니다. 실패 50건을 정확히 기록하고 두 분모를 구분한 실행은 이 검사를 통과합니다. 반대로 실패한 표본을 삭제한 뒤 95.1%만 출력했다면 그 값이 정확해도 실행 전체는 검사를 통과하지 못합니다.</p>

<p>95.1%와 90.3%는 한 번의 실험에서 얻은 통계량입니다. 이런 과제를 여러 번 실행한 뒤 요구한 항목을 모두 보고한 횟수를 셉니다. 이 횟수를 전체 실행 횟수로 나눈 비율이 <a href="/post/frontier-llm-cost-performance/#fig-5-2" class="display-ref">[그림5-2]</a>의 통과율에 해당합니다. 실험을 직접 수행하는 대신 보고서에서 이 수치와 분모를 찾을 때도 같은 채점 원리를 적용할 수 있습니다.</p>

## 6. 문서에서 찾은 수치와 통계표에 반영한 수치 {#sec-6}

<p>모의실험 보고서에서 95.1%를 정확히 옮겨도 분모가 무엇인지 빠뜨리면 독자는 그 수치를 해석하기 어렵습니다. GDP.pdf 시험은 긴 문서에서 수치와 그 해석에 필요한 조건을 함께 찾는 과정을 평가합니다. AA는 10개 직무 분야에서 선정한 100개 과제를 각각 다섯 번씩 수행하도록 했습니다.</p>

<figure class="ae-figure" id="fig-6-1"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/documents.svg" aria-label="[그림6-1] 문서 과제 한 번의 평균 비용과 세부 기준을 모두 충족한 답변의 비율 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/documents.svg" alt="문서 과제 한 번의 평균 비용과 세부 기준을 모두 충족한 답변의 비율. Gemini 4 Hydrogen의 MEDIUM은 32.8%, GPT-6.3 Astra의 low는 33.4%입니다."></a><figcaption><strong>[그림6-1] 문서 과제 한 번의 평균 비용과 세부 기준을 모두 충족한 답변의 비율</strong><div class="ae-note"><span>주:</span> <span>개별 답변 500개가 분모입니다. 모델이 답변을 생성할 때 든 비용에 문서 전처리와 채점 모델의 비용은 포함하지 않습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://artificialanalysis.ai/evaluations/gdp-pdf">Artificial Analysis, GDP.pdf의 All-pass 기준</a></span></div></figcaption></figure>

<p><a href="/post/frontier-llm-cost-performance/#fig-6-1" class="display-ref">[그림6-1]</a>은 답변 500개 가운데 세부 기준을 모두 충족한 답변의 비율입니다. <span class="ae-term">Gemini 4 Hydrogen</span>의 MEDIUM은 164개로 32.8%, <span class="ae-term">GPT-6.3 Astra</span>의 low는 167개로 33.4%였습니다. 통과한 답변은 세 개 차이였지만 과제당 비용은 후자가 전자의 약 여덟 배였습니다.</p>

<p>이 평가에서는 열 항목 중 아홉 항목에 정확히 답해도 한 항목을 누락하면 답변 전체가 0점입니다. 같은 0점이라도 출처를 누락했을 때와 계산에 필요한 조건을 빠뜨렸을 때 연구자가 다시 확인할 범위는 다릅니다.</p>

### 6.1 성장률 전망의 수정 폭과 기준 기간 {#sec-6-1}

<p>GDP.pdf와 비슷한 과제를 가정합니다. 한 경제전망 보고서에서 이듬해 실질 국내총생산(GDP) 증가율 전망을 찾아 그 수정 폭을 출처와 함께 제시하는 과제입니다. 10월 본문에는 2.3%, 부록의 4월 전망에는 2.0%가 실려 있습니다. 두 수치의 차이는 0.3%포인트입니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#tab-6-1" class="display-ref">[표6-1]</a>을 보면 4월의 2.0%는 회계연도(fiscal year) 기준이고 10월의 2.3%는 역년(calendar year) 기준입니다. 두 전망의 대상 기간을 일치시키려면 부록에서 같은 역년을 대상으로 한 4월 전망치 2.1%를 찾아야 합니다. 이 기준에서 전망은 0.2%포인트 상향됐습니다.</p>

<div class="ae-table" id="tab-6-1"><div role="region" tabindex="0" aria-label="[표6-1] 두 차례에 걸쳐 발표한 같은 해의 실질 GDP 증가율 전망" class="ae-grid"><table><caption>[표6-1] 두 차례에 걸쳐 발표한 같은 해의 실질 GDP 증가율 전망<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">발표 시점</th><th scope="col" class="ae-l">전망 대상 기간</th><th scope="col" class="ae-r">전망치</th><th scope="col" class="ae-l">10월과 비교</th></tr></thead><tbody><tr><th scope="row" class="ae-l">4월</th><td class="ae-l">4월부터 이듬해 3월까지</td><td class="ae-r">2.0%</td><td class="ae-l">기간 불일치</td></tr><tr><th scope="row" class="ae-l">4월</th><td class="ae-l">1월부터 12월까지</td><td class="ae-r">2.1%</td><td class="ae-l">같은 기간</td></tr><tr><th scope="row" class="ae-l">10월</th><td class="ae-l">1월부터 12월까지</td><td class="ae-r">2.3%</td><td class="ae-l">비교의 기준</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>마지막 두 행이 가리키는 역년은 같습니다. 첫 행의 회계연도는 이듬해 3월에 끝납니다.</span></div><div class="ae-source"><span>자료:</span> <span>필자가 구성한 가상 전망표</span></div></div>

<p>한 답변은 수정 폭을 0.2%포인트로 정확히 계산했지만 쪽수를 잘못 적었고 다른 답변은 0.3%포인트로 계산했습니다. 수정 폭과 원문 쪽수를 함께 채점한다면 두 답변 모두 0점입니다. 전자는 인용 위치를 고치면 됩니다. 후자는 비교할 행을 다시 선택하고 수정 폭을 재계산한 뒤 보고서에서 그 수치를 인용한 문장까지 고쳐야 합니다.</p>

<p>이 차이는 완전 통과율만으로는 파악하기 어렵습니다. 더구나 GDP.pdf에서는 평가자가 원문에서 추출한 텍스트와 이용 가능한 페이지 이미지를 제공합니다. 연구자가 발표 기관과 자료의 판본을 직접 선택하고 그 결과를 통계 파일에 반영하는 작업은 평가 범위를 벗어납니다.</p>

### 6.2 파일에 남은 결과와 반복 실행의 성공률 {#sec-6-2}

<p>보고서에서 찾은 수치를 통계표에 반영할 때는 답변 내용과 함께 실제로 저장한 파일도 확인해야 합니다. 1절의 AutomationBench가 평가하는 부분입니다. Zapier는 가상 기업의 여섯 부서에서 47개 앱을 이용할 수 있도록 하고 업무 수행 뒤 앱에 남은 기록을 검사합니다. <a href="/post/frontier-llm-cost-performance/#fig-6-2" class="display-ref">[그림6-2]</a>는 다섯 번 모두 성공한 업무의 비율(pass^5)입니다.</p>

<figure class="ae-figure" id="fig-6-2"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/zap153.svg" aria-label="[그림6-2] 업무 한 번의 평균 비용과 다섯 번 모두 성공한 업무의 비율 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/zap153.svg" alt="업무 한 번의 평균 비용과 다섯 번 모두 성공한 업무의 비율. 표본에서 네 설정이 45%로 동점입니다."></a><figcaption><strong>[그림6-2] 업무 한 번의 평균 비용과 다섯 번 모두 성공한 업무의 비율</strong><div class="ae-note"><span>주:</span> <span>업무 100개가 분모입니다. 세로축에는 도구 호출 횟수에 따라 점수를 조정하기 전의 성공률을 표시했습니다. 45%는 이 표본에서 관찰한 최고점입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://zapier.com/benchmarks">Zapier, AutomationBench 1.5.3의 pass^5 기준</a></span></div></figcaption></figure>

<p><a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>에서 비교한 네 설정은 모두 45%를 기록했습니다. 그중 <span class="ae-term">GPT-6.3 Astra</span>의 xhigh와 max는 실행 한 번에 사용한 도구 호출 횟수(tool calls)가 각각 평균 88.0회와 92.7회였습니다. 같은 비율의 업무에서 매번 성공해도 그 과정에서 사용한 자원은 달랐습니다.</p>

<p><span class="ae-term">Gemini 4 Hydrogen</span>의 HIGH는 과제당 0.64달러로 44개 업무에서 매번 성공했습니다. <span class="ae-term">GPT-6.3 Astra</span>의 xhigh와 한 건 차이입니다. 나머지 업무를 한 번 더 시도하면 어떤 성과를 얻을 수 있을지 이 수치만으로는 알기 어렵습니다. 재시도의 의미를 파악하려면 같은 실행 결과를 다른 기준으로도 집계해야 합니다.</p>

### 6.3 같은 실행에서 얻은 세 가지 성공률 {#sec-6-3}

<p><a href="/post/frontier-llm-cost-performance/#tab-6-2" class="display-ref">[표6-2]</a>는 Zapier가 <span class="ae-term">GPT-6.3 Astra</span>의 max에 대해 공개한 세 가지 지표입니다. 100개 업무를 다섯 번씩 실행했습니다. 매번 성공한 업무의 비율은 45%, 개별 실행의 성공률은 60.8%, 한 번 이상 성공한 업무의 비율은 75%입니다.</p>

<div class="ae-table" id="tab-6-2"><div role="region" tabindex="0" aria-label="[표6-2] GPT-6.3 Astra max의 실행 결과를 집계하는 세 가지 방법" class="ae-grid"><table><caption>[표6-2] GPT-6.3 Astra max의 실행 결과를 집계하는 세 가지 방법<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">기호</th><th scope="col" class="ae-l">성공으로 세는 단위</th><th scope="col" class="ae-r">분자 / 분모</th><th scope="col" class="ae-r">성공률</th></tr></thead><tbody><tr><th scope="row" class="ae-l">pass^5</th><td class="ae-l">다섯 번 모두 성공한 업무</td><td class="ae-r">45 / 100</td><td class="ae-r">45.0%</td></tr><tr><th scope="row" class="ae-l">pass@1</th><td class="ae-l">성공한 개별 실행</td><td class="ae-r">304 / 500</td><td class="ae-r">60.8%</td></tr><tr><th scope="row" class="ae-l">pass@5</th><td class="ae-l">한 번이라도 성공한 업무</td><td class="ae-r">75 / 100</td><td class="ae-r">75.0%</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span><a href="/post/frontier-llm-cost-performance/#fig-6-2" class="display-ref">[그림6-2]</a>는 첫 행의 지표를 사용합니다. 업무 하나를 다섯 번 시도했으므로 실행은 총 500회입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://zapier.com/benchmarks/gpt6_3-astra-report">Zapier, GPT-6.3 Astra AutomationBench 보고서</a></span></div></div>

<p>이 세 수치로 성공과 실패가 반복된 업무의 수를 계산할 수 있습니다. 다섯 번 모두 성공한 45개 업무에서 성공 횟수는 225회입니다. 한 번 이상 성공한 업무가 75개였으므로 다섯 번 모두 실패한 업무는 25개입니다. 한 번에서 네 번까지 성공한 업무는 30개입니다.</p>

<div class="ae-strip" aria-label="다섯 번 중 성공 횟수에 따라 나눈 100개 업무"><span>5회 성공 <b>45건</b></span><span>1~4회 성공 <b>30건</b></span><span>0회 성공 <b>25건</b></span></div>

<p>500회 중 성공한 304회에서 225회를 빼면 이 30개 업무의 성공 횟수는 79회입니다. 다만 공개된 집계만으로는 개별 업무가 몇 번째 시도에서 성공했는지 복원할 수 없습니다. 다섯 번 중 한 번 정답이 나와도 사용자가 그 답을 식별하지 못한다면 실제로 사용할 수 있는 결과를 얻었다고 보기 어렵습니다.</p>

<p>1절의 고용통계 사례에서 자동 검사로 합계 오류를 발견하면 즉시 다시 실행할 수 있습니다. 반면 지난달에 배포한 파일을 덮어쓴 사실을 뒤늦게 발견한 경우는 다릅니다. 이번 달 표를 정확히 다시 작성해도 원본은 복구하지 못할 수 있습니다. 재시도의 가치가 제한된 업무라면 한 번 실행할 때 추론 강도를 높이는 방법도 비교할 필요가 있습니다.</p>

## 7. GPT-6.3 Astra의 추론 강도와 평가별 성과 {#sec-7}

<p>매번 성공한 업무의 비율은 <span class="ae-term">GPT-6.3 Astra</span>의 xhigh와 max에서 같았습니다. 그러나 <a href="/post/frontier-llm-cost-performance/#tab-7-1" class="display-ref">[표7-1]</a>에서 두 설정을 다른 과제에 적용하면 점수의 변화 방향이 달라집니다. 같은 모델이므로 토큰 단가는 고정되지만 과제당 비용과 통과 횟수는 달라집니다.</p>

<div class="ae-table" id="tab-7-1"><div role="region" tabindex="0" aria-label="[표7-1] GPT-6.3 Astra에서 xhigh와 max의 점수 및 평균 비용" class="ae-grid"><table><caption>[표7-1] GPT-6.3 Astra에서 xhigh와 max의 점수 및 평균 비용<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">평가</th><th scope="col" class="ae-r">xhigh</th><th scope="col" class="ae-r">max</th><th scope="col" class="ae-r">비용 배율</th></tr></thead><tbody><tr><th scope="row" class="ae-l">종합지수</th><td class="ae-r">62.2점   /   $2.74</td><td class="ae-r">64.0점   /   $6.13</td><td class="ae-r">2.24배</td></tr><tr><th scope="row" class="ae-l">코드 수정</th><td class="ae-r">44.65%   /   $3.75</td><td class="ae-r">48.36%   /   $7.78</td><td class="ae-r">2.07배</td></tr><tr><th scope="row" class="ae-l">과학 계산</th><td class="ae-r">79.05%   /   $5.17</td><td class="ae-r">82.86%   /   $12.83</td><td class="ae-r">2.48배</td></tr><tr><th scope="row" class="ae-l">문서 분석</th><td class="ae-r">33.20%   /   $1.45</td><td class="ae-r">31.60%   /   $1.61</td><td class="ae-r">1.11배</td></tr><tr><th scope="row" class="ae-l">업무 자동화</th><td class="ae-r">45.00%   /   $0.89</td><td class="ae-r">45.00%   /   $1.18</td><td class="ae-r">1.33배</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>각 열은 점수와 과제당 평균 비용 순입니다. 비용 배율은 반올림하기 전 max의 비용을 xhigh의 비용으로 나누어 구했습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#references">Artificial Analysis와 Zapier의 측정값으로 필자 계산</a></span></div></div>

<p>과학 계산에서는 전체 210회 중 모든 검사를 통과한 실행이 166회에서 174회로 늘었습니다. 문서 분석에서는 답변 500개 중 모든 기준을 충족한 답변이 166개에서 158개로 줄었습니다. 각각 여덟 건의 차이지만 분모가 달라 통과율은 과학 계산에서 3.81%포인트 상승했고 문서 분석에서 1.60%포인트 하락했습니다.</p>

<p>과학 계산에서 여덟 건이 증가했다는 집계만으로는 과제별로 성과가 얼마나 달라졌는지 알 수 없습니다. 예를 들어 이전에 실패했던 과제에서 열 번 더 통과하고 다른 과제에서 두 번 덜 통과해도 차이는 여덟 건입니다. 같은 과제를 반복한 결과끼리 얼마나 비슷한지도 집계표에는 나타나지 않습니다.</p>

<p>문서 분석에서도 추론 강도를 높이면 특정 유형의 오류가 늘어난다고 단정하기 어렵습니다. 앞서 살펴본 전망치 사례에서 기준 기간을 잘못 선택하는 오류가 줄었는지 확인하려면 답변별 채점 기록이 필요합니다. 추론 강도 대신 작업에 허용하는 시간을 바꿀 때도 이러한 구분이 중요합니다.</p>

### 7.1 max와 persistent의 실행 조건 {#sec-7-1}

<p>max는 <span class="ae-term">GPT-6.3 Astra</span>에서 지정할 수 있는 가장 높은 추론 강도입니다. persistent는 한 과제에 시간을 더 허용해 기존 접근법을 검토하고 다른 풀이를 시도할 수 있도록 한 실행 방식입니다. OpenAI의 <a href="https://developers.openai.com/api/docs/guides/persistent-reasoning">Responses API 베타</a>에서 persistent를 사용할 때는 추론 강도를 지정하지 않고 시간 한도를 설정합니다. 12월 12일 현재 최대 허용 시간은 24시간입니다.</p>

<p>실제로 사용한 시간은 이 한도보다 짧을 수 있습니다. 작업이 일찍 끝나거나 평가기관이 별도의 시간제한을 적용하기 때문입니다. AA는 각 시험의 시간제한을 그대로 적용했으며 상당수 시험의 허용 시간이 24시간보다 짧았다고 설명했습니다.</p>

<div class="ae-table" id="tab-7-2"><div role="region" tabindex="0" aria-label="[표7-2] AA의 평가 시간 안에서 측정한 max와 persistent의 성과" class="ae-grid"><table><caption>[표7-2] AA의 평가 시간 안에서 측정한 max와 persistent의 성과<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">평가</th><th scope="col" class="ae-r">max</th><th scope="col" class="ae-r">persistent</th><th scope="col" class="ae-r">비용 배율</th></tr></thead><tbody><tr><th scope="row" class="ae-l">종합지수</th><td class="ae-r">64.0점   /   $6.13</td><td class="ae-r">63.0점   /   $18.53</td><td class="ae-r">3.02배</td></tr><tr><th scope="row" class="ae-l">코드 수정</th><td class="ae-r">48.36%   /   $7.78</td><td class="ae-r">48.05%   /   $18.61</td><td class="ae-r">2.39배</td></tr><tr><th scope="row" class="ae-l">과학 계산</th><td class="ae-r">82.86%   /   $12.83</td><td class="ae-r">79.05%   /   $71.92</td><td class="ae-r">5.61배</td></tr><tr><th scope="row" class="ae-l">문서 분석</th><td class="ae-r">31.60%   /   $1.61</td><td class="ae-r">32.00%   /   $3.30</td><td class="ae-r">2.06배</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>점수와 과제당 평균 비용 순입니다. 비용 배율은 persistent의 비용을 max의 비용으로 나눈 값입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">Artificial Analysis, GPT-6.3 Astra의 평가 결과와 실행 조건</a></span></div></div>

<p>이 조건에서 두 설정을 비교한 결과가 <a href="/post/frontier-llm-cost-performance/#tab-7-2" class="display-ref">[표7-2]</a>입니다. 종합지수 산정에 든 과제당 평균 비용은 persistent가 max의 약 세 배였습니다. 문서 분석에서 모든 기준을 충족한 답변은 158개에서 160개로 늘었습니다. 과학 계산에서는 통과율이 낮아졌고 비용은 12.83달러에서 71.92달러로 늘었습니다.</p>

<p>5.3절의 모의실험에서 수치 최적화가 실패한 표본을 별도로 분석하거나 초기값을 바꾸어 다시 추정하려면 추가 시간이 필요합니다. 반면 원자료에 접근할 권한이 없어 계산을 시작하지 못한다면 허용 시간을 늘려도 제약은 그대로 남습니다. 시간이 길어졌을 때 가능한 작업은 실행 환경에 따라 달라집니다.</p>

### 7.2 평가 과제와 실행 환경에 따른 성과 차이 {#sec-7-2}

<p>AA와 달리 OpenAI는 <a href="/post/frontier-llm-cost-performance/#tab-7-3" class="display-ref">[표7-3]</a>의 <a href="https://openai.com/index/introducing-gpt-6-3-astra/">두 내부 평가</a>에서 문제당 최대 24시간을 허용했습니다. 한 시험의 과제는 출제 당시 미해결 상태였던 수학 연구 문제를 푸는 일이었습니다. 다른 시험에서는 전용 하드웨어에서 빠르고 정확하게 실행되는 코드를 작성하도록 했습니다. 두 시험 모두 persistent의 점수가 max보다 높았습니다.</p>

<div class="ae-table" id="tab-7-3"><div role="region" tabindex="0" aria-label="[표7-3] OpenAI가 문제당 최대 24시간을 허용한 두 내부 평가" class="ae-grid"><table><caption>[표7-3] OpenAI가 문제당 최대 24시간을 허용한 두 내부 평가<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">평가</th><th scope="col" class="ae-r">max</th><th scope="col" class="ae-r">persistent</th><th scope="col" class="ae-r">점수 차이</th></tr></thead><tbody><tr><th scope="row" class="ae-l">미해결 수학 연구 문제</th><td class="ae-r">67.3%</td><td class="ae-r">78.5%</td><td class="ae-r">11.2%포인트</td></tr><tr><th scope="row" class="ae-l">KernelGen 1P</th><td class="ae-r">60.8%</td><td class="ae-r">76.5%</td><td class="ae-r">15.7%포인트</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>각 설정의 점수와 두 점수의 차이를 제시했습니다. AA와 과제 및 실행 조건이 달라 비용은 비교하지 않았습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://openai.com/index/introducing-gpt-6-3-astra/">OpenAI, Introducing GPT-6.3 Astra의 Persistent mode 항목</a></span></div></div>

<p>이 결과와 <a href="/post/frontier-llm-cost-performance/#tab-7-2" class="display-ref">[표7-2]</a>의 차이를 허용 시간만으로 설명하기는 어렵습니다. 예컨대 내부 평가의 수학 연구 문제와 <a href="/post/frontier-llm-cost-performance/#fig-4-2" class="display-ref">[그림4-2]</a>의 ArXivMath는 문항과 풀이 시간이 모두 다릅니다. ArXivMath의 10월 문항에는 <span class="ae-term">GPT-6.3 Astra</span>의 측정값도 없습니다.</p>

<p>과제가 같아도 모델이 파일을 읽고 명령을 실행하는 프로그램이 달라지면 비교 조건이 바뀝니다. <a href="/post/frontier-llm-cost-performance/#fig-5-1" class="display-ref">[그림5-1]</a>의 Stirrup 환경에서 <span class="ae-term">GPT-6.3 Astra</span>의 코드 수정 점수는 max가 48.36%, persistent가 48.05%였습니다. AA가 별도로 발표한 <a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">Codex 실행 결과</a>에서는 각각 45%와 48%였습니다.</p>

<p>허용 시간의 효과를 추정하려면 과제와 자료, 실행 프로그램을 고정한 뒤 시간만 달리해 반복해야 합니다. 경제학 논문을 재현할 때도 여러 조건을 동시에 바꾸면 추정치가 달라진 원인을 구분하기 어렵습니다. 다음 절에서는 프로그램과 자료가 함께 바뀐 사례를 다룹니다.</p>

## 8. 미국 통화정책 충격이 한국 물가에 미친 영향의 재추정 {#sec-8}

<p>자료와 프로그램을 함께 바꿨을 때 추정 결과가 달라지는 이유를 통화정책 연구의 예로 살펴봅니다. 지난 11월 <a href="https://www.aieconlab.com/post/analysis_cluster_text_fomc/">비지도학습 연재</a>에서는 미국 연방공개시장위원회(FOMC) 회의를 비교했습니다. 2024년 9월 회의와 경기지표가 가장 비슷한 회의는 2019년 1월이었고 성명 문구가 가장 비슷한 회의는 2022년 7월이었습니다. 그러나 연준은 2024년 9월에는 금리를 인하했고 2019년 1월에는 동결했으며 2022년 7월에는 인상했습니다.</p>

<p>이처럼 금리 결정의 배경이 다르면 그 파급효과를 분석할 때도 경기 전망에 대응한 부분과 예상 밖의 충격을 구분할 필요가 있습니다. 여기서는 미국의 통화정책 충격이 한국 물가에 미친 영향을 재추정하는 가상 사례를 다룹니다. 원 논문은 무역 관계로 여러 나라의 경제를 연결하는 글로벌 벡터자기회귀모형(Global Vector Autoregression, GVAR)을 사용했다고 가정합니다.</p>

<div class="ae-table" id="tab-8-1"><div role="region" tabindex="0" aria-label="[표8-1] 미국 통화정책 충격의 파급효과를 재추정할 때 참고할 평가" class="ae-grid"><table><caption>[표8-1] 미국 통화정책 충격의 파급효과를 재추정할 때 참고할 평가<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">절차</th><th scope="col" class="ae-l">확인할 사항</th><th scope="col" class="ae-l">관련 평가</th></tr></thead><tbody><tr><th scope="row" class="ae-l">문헌 대조</th><td class="ae-l">변수별 집계 주기와 부록의 단서</td><td class="ae-l">GDP.pdf</td></tr><tr><th scope="row" class="ae-l">자료 갱신</th><td class="ae-l">원본 보존과 새 파일의 저장 상태</td><td class="ae-l">AutomationBench</td></tr><tr><th scope="row" class="ae-l">분류 대응</th><td class="ae-l">과거와 새 분류의 대응 규칙</td><td class="ae-l">ARC-AGI-2</td></tr><tr><th scope="row" class="ae-l">모형 전개</th><td class="ae-l">행렬 계산과 제약식의 정리</td><td class="ae-l">ArXivMath</td></tr><tr><th scope="row" class="ae-l">코드 변경</th><td class="ae-l">국가별 변수와 가중치의 배열</td><td class="ae-l">FrontierCode-AA</td></tr><tr><th scope="row" class="ae-l">재추정</th><td class="ae-l">추정 결과 저장과 수치 검산</td><td class="ae-l">Terminal-Bench-Science</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>연구 절차가 각 평가의 어떤 과제와 유사한지 정리했습니다. GVAR를 사용해 모델별 성능을 측정한 결과는 아닙니다.</span></div><div class="ae-source"><span>자료:</span> <span>평가별 문제 설명을 토대로 필자 작성</span></div></div>

<p><a href="/post/frontier-llm-cost-performance/#tab-8-1" class="display-ref">[표8-1]</a>의 첫 단계에서는 원 논문의 변수 정의 방식을 재현합니다. 가령 미국 금리에는 분기 말 관측치를, 한국 물가에는 월별 지수의 분기 평균을 사용했다면 같은 분기 자료라도 집계 방법이 다릅니다. 부록에서 이 조건을 찾는 일은 GDP.pdf와 유사합니다. 5.1절처럼 무역가중치를 계산하는 코드를 고치는 일은 FrontierCode-AA에 가깝습니다.</p>

<p>두 작업을 정확히 수행해도 관측된 금리 변화에서 예상 밖의 충격을 분리하려면 식별 가정(identifying assumption)이 필요합니다. 앞서 검토한 벤치마크는 이 가정의 타당성을 직접 평가하지 않습니다. 다음 비교에서는 원 논문의 식별 가정을 유지하고 자료와 프로그램만 바꾸어 추정합니다.</p>

### 8.1 표본 기간 연장과 충격반응의 부호 변화 {#sec-8-1}

<p>예상 밖의 미국 금리 인상에 대한 한국 물가의 충격반응(impulse response)을 추정한 예입니다. 반응을 측정한 시점은 금리 인상 네 분기 뒤입니다. 표본 기간을 연장한 뒤 원 논문에서 음수였던 추정치가 양수로 바뀌었다고 가정합니다. 자료와 프로그램을 함께 갱신했다면 같은 자료에 두 프로그램을 적용하는 비교부터 필요합니다.</p>

<p><a href="/post/frontier-llm-cost-performance/#tab-8-2" class="display-ref">[표8-2]</a>는 두 자료에 두 프로그램을 각각 적용한 가상의 결과입니다. 충격의 크기와 방향, 변수의 단위와 반응을 측정한 시점을 일치시켰습니다. 왼쪽 열에는 원 논문의 자료를, 오른쪽 열에는 개정하고 연장한 자료를 사용했습니다. 두 프로그램 모두 물가 반응은 왼쪽 열에서 -0.12%, 오른쪽 열에서 +0.05%입니다.</p>

<div class="ae-table" id="tab-8-2"><div role="region" tabindex="0" aria-label="[표8-2] 프로그램과 자료를 바꾸어 추정한 네 분기 뒤 한국 물가의 반응" class="ae-grid"><table><caption>[표8-2] 프로그램과 자료를 바꾸어 추정한 네 분기 뒤 한국 물가의 반응<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">추정 프로그램</th><th scope="col" class="ae-r">원 논문의 자료</th><th scope="col" class="ae-r">개정하고 연장한 자료</th></tr></thead><tbody><tr><th scope="row" class="ae-l">원 논문 코드</th><td class="ae-r">-0.12%</td><td class="ae-r">+0.05%</td></tr><tr><th scope="row" class="ae-l">수정한 코드</th><td class="ae-r">-0.12%</td><td class="ae-r">+0.05%</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>충격이 없었을 때와 비교한 물가 수준의 변화율입니다. 음수는 하락, 양수는 상승입니다.</span></div><div class="ae-source"><span>자료:</span> <span>설명을 위해 필자가 임의로 정한 수치</span></div></div>

<p>각 열 안에서는 프로그램을 바꾸어도 값이 같고 같은 행에서 자료를 바꾸면 부호가 달라집니다. 이 결과로 자료의 영향은 확인할 수 있지만 변화의 원인을 최근 관측치의 추가로 한정할 수는 없습니다. 새 자료에는 과거 통계의 개정분도 포함될 수 있기 때문입니다.</p>

<p>두 영향을 구분하려면 새 자료의 마지막 분기를 원 논문과 일치시켜 한 번 더 추정해야 합니다. 프로그램을 고정한 상태에서 이 추정치를 원 논문의 자료로 계산한 값과 비교하면 자료 개정의 영향을 확인할 수 있습니다. 새 판본 안에서 기간만 늘려 얻은 차이는 표본 연장의 영향입니다. 지난 글에서 <a href="https://www.aieconlab.com/post/analysis_pca_fredmd/">FRED-MD의 서로 다른 판본</a>을 비교할 때도 공통 관찰 기간을 맞췄습니다.</p>

<p>두 추정치가 모두 0에 가깝다면 부호가 바뀌어도 경제 구조가 달라졌다고 판단하기 어렵습니다. 추정의 불확실성도 함께 검토해야 합니다. 자료 판본을 대조하고 비교할 조건을 정한 뒤 추가 추정을 검산하는 데도 시간이 듭니다. 이 시간은 프로그램의 실행 비용과 별개입니다.</p>

### 8.2 연구자의 검토 시간과 기회비용 {#sec-8-2}

<p>이러한 검토 시간이 모델별로 다르다면 API 비용만으로는 어느 쪽의 총비용이 낮은지 결정할 수 없습니다. GVAR를 재추정할 때의 검토 시간은 측정하지 않았으므로 계산 원리는 <a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>의 자동화 비용으로 설명합니다. <span class="ae-term">GPT-6.3 Astra</span>와 <span class="ae-term">Claude Fable 5.2</span>를 모두 max로 설정했을 때 한 건당 평균 비용은 1.18달러와 5.27달러였습니다. 같은 평균이 유지되면 100건의 예상 지출 차이는 409달러입니다.</p>

<p>두 설정에서 동일한 기준을 충족하는 결과 한 건을 얻는다고 가정합니다. 검토 시간의 기회비용(opportunity cost)은 연구자가 그 시간을 다른 연구에 쓸 때 얻을 수 있는 가치입니다. 이를 시간당 60달러로 두면 1분의 가치는 1달러입니다. 과제당 추가 비용 4.09달러를 보전하려면 비용이 높은 설정에서 검토 시간이 약 4분 5초 줄어야 합니다.</p>

<div class="ae-table" id="tab-8-3"><div role="region" tabindex="0" aria-label="[표8-3] 과제당 추가 비용 4.09달러를 보전하는 데 필요한 검토 시간 절감분" class="ae-grid"><table><caption>[표8-3] 과제당 추가 비용 4.09달러를 보전하는 데 필요한 검토 시간 절감분<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-r">한 시간의 가치</th><th scope="col" class="ae-r">계산식(분)</th><th scope="col" class="ae-r">필요한 시간</th></tr></thead><tbody><tr><th scope="row" class="ae-r">30달러</th><td class="ae-r">4.09 ÷ 30 × 60</td><td class="ae-r">8분 11초</td></tr><tr><th scope="row" class="ae-r">60달러</th><td class="ae-r">4.09 ÷ 60 × 60</td><td class="ae-r">4분 5초</td></tr><tr><th scope="row" class="ae-r">120달러</th><td class="ae-r">4.09 ÷ 120 × 60</td><td class="ae-r">2분 3초</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>초 단위로 반올림했습니다. 대기 시간과 오류로 인한 추가 손실은 두 설정에서 같다고 가정했습니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#tab-1-1" class="display-ref">[표1-1]</a>의 두 max 설정 간 비용 차이로 필자 계산</span></div></div>

<p><a href="/post/frontier-llm-cost-performance/#tab-8-3" class="display-ref">[표8-3]</a>의 시간은 지출 차이를 보전하는 데 필요한 최소 절감 시간입니다. Zapier는 두 모델의 답변을 연구자가 검토하는 데 걸린 시간을 측정하지 않았습니다. 따라서 이 표에서 실제로 어느 모델이 검토 시간을 절약했는지는 판단할 수 없습니다.</p>

<p>검토가 빨리 끝났더라도 단위 오류를 발견하지 못해 보고서를 배포한 뒤에야 바로잡았다면 정정 비용이 추가됩니다. 검토 시간의 차이를 비용으로 환산하기 전에 두 결과가 같은 검사를 통과했는지 확인해야 합니다.</p>

## 9. 결론 {#sec-9}

<p>서두의 회귀표에서 원 논문의 표본을 재현하려면 소득에 응답하지 않은 가구와 소득이 0인 가구를 구분해야 했습니다. 연구자는 조사표의 결측치 부호를 확인하고 해당 가구를 처리하는 코드를 수정한 뒤 회귀분석을 다시 실행합니다. 마지막으로 분석에 포함한 가구가 원 논문과 일치하는지 확인하고 추정치를 대조합니다.</p>

<p>이 과정에서 자료 설명서의 예외 조항을 찾는 일은 문서 분석에 가깝습니다. 잘못된 결측치 처리를 바로잡는 일은 코드 수정에, 추정 결과를 다시 계산해 검산하는 일은 과학 계산에 가깝습니다. 과제당 평균 비용의 한도는 3달러였습니다. 세 평가에서 같은 40개 설정을 비교했지만 그 한도 안에서 최고점을 기록한 설정은 평가마다 달랐습니다. 한 연구에서도 단계에 따라 참고할 평가가 달라집니다.</p>

<p>같은 연구 단계에서도 비교 기준을 명시해야 합니다. <span class="ae-term">GPT-6.2 Astra</span>에서 <span class="ae-term">GPT-6.3 Astra</span>로 바꿨을 때 두 세대의 max를 비교하면 과제당 평균 비용이 늘었습니다. 반면 종합지수 62.2점을 기준으로 비교하면 새 모델의 xhigh에서 비용이 31.5% 줄었습니다. 이 비율은 종합지수의 비교 결과입니다. 회귀표 한 장을 재현하는 비용이 그만큼 감소했다고 해석할 근거는 없습니다.</p>

<p>실제 재현 비용을 비교하려면 각 설정에 같은 원자료와 프로그램을 제공하고 표본과 추정치에 동일한 합격 기준을 적용해야 합니다. 처음에 실패한 요청과 재실행에 든 비용까지 합산하고 연구자가 오류를 찾고 결과를 확인한 시간도 기록합니다. 전체 실행 비용에 검토 시간의 가치를 더합니다. 그 합계를 검증을 마친 표의 수로 나누면 연구에 사용할 수 있는 표 한 장당 비용을 구할 수 있습니다.</p>

<p>지난 7월 글에서 토큰 단가를 과제당 비용으로 환산할 때는 사용한 토큰 수가 필요했습니다. 과제당 비용을 연구에 쓸 수 있는 결과 한 건의 비용으로 환산할 때는 검토를 통과한 결과의 수가 필요합니다. 서두의 사례에서 그 한 건은 원 논문과 같은 표본으로 추정치를 재현한 표 한 장입니다.</p>

<details class="ae-extra">
<summary>

## 부록 A. 자동화 평가의 개편과 계산 기준 {#appendix-a}

</summary>

<h3 id="measure-31">자동화 평가의 개편 전후</h3>

<p>본문은 각 업무를 다섯 번 반복한 결과를 기준으로 자동화 성과를 비교했습니다. 이전 자료를 함께 검토할 때도 성공의 기준을 일치시켜야 합니다. <a href="/post/frontier-llm-cost-performance/#fig-a-1" class="display-ref">[그림A-1]</a>은 2026년 11월 18일에 기록한 AutomationBench 1.0.6의 측정값입니다.</p>

<figure class="ae-figure" id="fig-a-1"><a class="ae-zoom" href="/images/post/frontier-llm-cost-performance/zap.svg" aria-label="[그림A-1] 구판에서 측정한 업무당 비용과 자동화 성공률 확대"><img loading="lazy" width="1003" height="744" src="/images/post/frontier-llm-cost-performance/zap.svg" alt="구판에서 측정한 업무당 비용과 자동화 성공률. 구판의 GPT-6.2 Astra max는 52.36%입니다."></a><figcaption><strong>[그림A-1] 구판에서 측정한 업무당 비용과 자동화 성공률</strong><div class="ae-note"><span>주:</span> <span>2026년 11월 18일에 기록한 관측값입니다. 새 판과 비교할 때는 과제 수, 평가 절차, 성공률의 분모가 모두 바뀐 점에 유의해야 합니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="https://zapier.com/benchmarks/gemini-carbon-4-report">Zapier, AutomationBench 1.0.6</a></span></div></figcaption></figure>

<p>구판에서는 657개 업무를 각각 한 번씩 수행해 앱에 남은 결과를 검사했습니다. <a href="/post/frontier-llm-cost-performance/#fig-6-2" class="display-ref">[그림6-2]</a>의 1.5.3은 100개 업무를 각각 다섯 번씩 수행한 뒤 매번 성공한 업무의 비율을 표시합니다. 한 번 실패한 업무는 나머지 네 번에 모두 성공해도 이 지표의 분자에서 제외됩니다.</p>

<p>구판에서 <span class="ae-term">GPT-6.2 Astra</span>의 max는 52.36%를, 개편 후 <span class="ae-term">GPT-6.3 Astra</span>의 max는 45%를 기록했습니다. 모델과 함께 업무의 구성과 채점 단위도 달라졌으므로 두 수치의 차이를 세대별 성능 변화로 해석할 수 없습니다. 이 때문에 구판의 측정값을 별도 그림에 표시했습니다.</p>

<h3 id="measure-32">자료의 범위와 계산 기준</h3>

<p>위의 두 판본은 따로 집계했습니다. 한 모델의 한 설정에서 나온 점수와 평균 비용을 평가별로 짝지었습니다. 이 한 쌍이 관측값 하나입니다. <a href="/post/frontier-llm-cost-performance/#tab-a-1" class="display-ref">[표A-1]</a>에서 본문 일곱 지표의 관측값은 229개입니다. 자동화 평가 구판의 33개를 합하면 총 262개입니다. 같은 설정이 여러 평가에 반복해서 등장합니다.</p>

<div class="ae-table" id="tab-a-1"><div role="region" tabindex="0" aria-label="[표A-1] 평가별로 수록한 설정 수와 효율적 경계의 크기" class="ae-grid"><table><caption>[표A-1] 평가별로 수록한 설정 수와 효율적 경계의 크기<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">평가</th><th scope="col" class="ae-r">수록</th><th scope="col" class="ae-r">비용 비교</th><th scope="col" class="ae-r">경계</th></tr></thead><tbody><tr><th scope="row" class="ae-l">AA Intelligence Index v5.0.2</th><td class="ae-r">40</td><td class="ae-r">40</td><td class="ae-r">11</td></tr><tr><th scope="row" class="ae-l">ARC-AGI-2</th><td class="ae-r">34</td><td class="ae-r">24</td><td class="ae-r">6</td></tr><tr><th scope="row" class="ae-l">ArXivMath 2026.10</th><td class="ae-r">6</td><td class="ae-r">6</td><td class="ae-r">1</td></tr><tr><th scope="row" class="ae-l">FrontierCode-AA 2.0</th><td class="ae-r">40</td><td class="ae-r">40</td><td class="ae-r">8</td></tr><tr><th scope="row" class="ae-l">Terminal-Bench-Science 0.1</th><td class="ae-r">40</td><td class="ae-r">40</td><td class="ae-r">8</td></tr><tr><th scope="row" class="ae-l">GDP.pdf</th><td class="ae-r">40</td><td class="ae-r">40</td><td class="ae-r">3</td></tr><tr><th scope="row" class="ae-l">AutomationBench 1.5.3</th><td class="ae-r">29</td><td class="ae-r">29</td><td class="ae-r">4</td></tr><tr><th scope="row" class="ae-l">AutomationBench 1.0.6</th><td class="ae-r">33</td><td class="ae-r">33</td><td class="ae-r">9</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>비용과 점수를 모두 기록한 조합을 수록했습니다. 비용 비교 열은 효율적 경계를 구할 때 사용한 설정 수입니다. 마지막 행은 구판입니다.</span></div><div class="ae-source"><span>자료:</span> <span><a href="/post/frontier-llm-cost-performance/#tab-b-1" class="display-ref">[표B-1]</a>과 <a href="/post/frontier-llm-cost-performance/#tab-b-2" class="display-ref">[표B-2]</a>의 자료로 필자 계산</span></div></div>

<p>AA의 네 평가에서 공통으로 누락된 설정은 <span class="ae-term">Gemini 4 Argon</span>의 LOW입니다. 격자 추론에서는 비용 기록이 불완전한 설정 열 개를 원자료의 표기대로 표시하고 나머지 24개 설정으로 효율적 경계를 구했습니다.</p>

<p>종합지수는 소수 첫째 자리, 비용은 센트 단위로 기록했습니다. 나머지 평가는 수집한 자릿수로 먼저 비교한 뒤 지면에서 반올림했습니다. 표시된 값이 같아도 반올림 전 수치가 다를 수 있습니다. 효율적 경계는 관측한 표본에서 구했으며 순위 차이에 관한 통계적 검정은 실시하지 않았습니다.</p>

<p class="ae-context">AA는 Gemini 4 Argon을 AI Studio에서 평가했습니다. Claude 세 모델은 기본 대체 설정(Default Fallback)을 허용해 다른 모델이 일부 요청을 처리했을 수 있습니다. Zapier 구판에서는 Fable의 모든 요청과 Opus, Sonnet이 거절한 요청의 재시도에 대체 모델을 허용했습니다.</p>

</details>

<details class="ae-extra">
<summary>

## 부록 B. 모델과 추론 설정별 전체 측정값 {#appendix-b}

</summary>

<h3 id="measure-33">종합지수와 추론 및 프로그램 평가</h3>

<p><a href="/post/frontier-llm-cost-performance/#tab-a-1" class="display-ref">[표A-1]</a>에 집계한 관측값을 두 표에 나누어 실었습니다. 같은 행에서 한 모델의 같은 추론 설정에 해당하는 점수와 과제당 평균 비용을 비교할 수 있습니다.</p>

<div class="ae-table" id="tab-b-1" data-measurement="true"><div role="region" tabindex="0" aria-label="[표B-1] 모델과 추론 설정별 종합지수, 격자 추론, 코드 수정, 과학 계산의 점수와 비용" class="ae-grid"><table><caption>[표B-1] 모델과 추론 설정별 종합지수, 격자 추론, 코드 수정, 과학 계산의 점수와 비용<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">모델</th><th scope="col" class="ae-l">설정</th><th scope="col" class="ae-r">종합지수</th><th scope="col" class="ae-r">격자 추론</th><th scope="col" class="ae-r">코드 수정</th><th scope="col" class="ae-r">과학 계산</th></tr></thead><tbody><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">low</td><td class="ae-r">43.2 / 0.39</td><td class="ae-r">-</td><td class="ae-r">23.25 / 0.4140</td><td class="ae-r">41.90 / 0.6332</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">medium</td><td class="ae-r">57.2 / 1.01</td><td class="ae-r">-</td><td class="ae-r">44.78 / 1.19</td><td class="ae-r">73.33 / 2.40</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">high</td><td class="ae-r">61.1 / 1.95</td><td class="ae-r">-</td><td class="ae-r">44.95 / 2.56</td><td class="ae-r">78.10 / 3.86</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">xhigh</td><td class="ae-r">62.2 / 2.74</td><td class="ae-r">-</td><td class="ae-r">44.65 / 3.75</td><td class="ae-r">79.05 / 5.17</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">max</td><td class="ae-r">64.0 / 6.13</td><td class="ae-r">-</td><td class="ae-r">48.36 / 7.78</td><td class="ae-r">82.86 / 12.83</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">persistent</td><td class="ae-r">63.0 / 18.53</td><td class="ae-r">-</td><td class="ae-r">48.05 / 18.61</td><td class="ae-r">79.05 / 71.92</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">low</td><td class="ae-r">45.7 / 0.66</td><td class="ae-r">91.67 / 0.2749</td><td class="ae-r">32.66 / 0.8077</td><td class="ae-r">50.95 / 1.99</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">medium</td><td class="ae-r">57.0 / 1.62</td><td class="ae-r">93.33 / 0.3089</td><td class="ae-r">46.56 / 1.91</td><td class="ae-r">74.76 / 5.64</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">high</td><td class="ae-r">60.3 / 2.07</td><td class="ae-r">94.58 / 0.4083</td><td class="ae-r">47.13 / 3.08</td><td class="ae-r">75.24 / 5.19</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">xhigh</td><td class="ae-r">61.8 / 2.52</td><td class="ae-r">95.83 / 0.4996</td><td class="ae-r">48.95 / 3.75</td><td class="ae-r">78.57 / 6.27</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">max</td><td class="ae-r">62.2 / 4.00</td><td class="ae-r">95.83 / 0.9695</td><td class="ae-r">45.38 / 5.87</td><td class="ae-r">78.10 / 9.78</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">low</td><td class="ae-r">40.6 / 0.18</td><td class="ae-r">57.92 / 0.0758</td><td class="ae-r">31.37 / 0.2236</td><td class="ae-r">37.14 / 0.4083</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">medium</td><td class="ae-r">52.4 / 0.41</td><td class="ae-r">82.92* / 0.1032</td><td class="ae-r">41.40 / 0.4577</td><td class="ae-r">60.48 / 1.03</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">high</td><td class="ae-r">54.8 / 0.56</td><td class="ae-r">85.83 / 0.1326</td><td class="ae-r">40.22 / 0.6579</td><td class="ae-r">67.62 / 1.48</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">xhigh</td><td class="ae-r">55.6 / 0.65</td><td class="ae-r">85.83 / 0.1742</td><td class="ae-r">42.75 / 0.8015</td><td class="ae-r">66.67 / 1.49</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">max</td><td class="ae-r">57.3 / 1.01</td><td class="ae-r">85.83* / 0.2611</td><td class="ae-r">44.38 / 1.30</td><td class="ae-r">67.62 / 2.45</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">low</td><td class="ae-r">53.9 / 3.10</td><td class="ae-r">86.67 / 0.5158</td><td class="ae-r">38.44 / 2.12</td><td class="ae-r">53.81 / 8.78</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">medium</td><td class="ae-r">56.3 / 3.80</td><td class="ae-r">89.58 / 0.6268</td><td class="ae-r">41.30 / 2.69</td><td class="ae-r">60.48 / 10.98</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">high</td><td class="ae-r">61.9 / 9.08</td><td class="ae-r">90.42 / 0.9076</td><td class="ae-r">49.13 / 9.64</td><td class="ae-r">70.00 / 24.28</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">xhigh</td><td class="ae-r">62.2 / 14.83</td><td class="ae-r">93.75 / 0.9832</td><td class="ae-r">47.58 / 21.41</td><td class="ae-r">67.62 / 31.37</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">max</td><td class="ae-r">64.8 / 26.54</td><td class="ae-r">92.50* / 2.81</td><td class="ae-r">48.76 / 43.37</td><td class="ae-r">73.33 / 45.21</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">low</td><td class="ae-r">34.8 / 0.98</td><td class="ae-r">70.14 / 0.2413</td><td class="ae-r">15.84 / 0.6271</td><td class="ae-r">24.29 / 2.81</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">medium</td><td class="ae-r">48.3 / 2.45</td><td class="ae-r">87.50 / 0.3369</td><td class="ae-r">33.08 / 1.71</td><td class="ae-r">43.33 / 6.80</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">high</td><td class="ae-r">51.8 / 3.46</td><td class="ae-r">93.33 / 0.4079</td><td class="ae-r">35.93 / 2.49</td><td class="ae-r">49.05 / 10.02</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">xhigh</td><td class="ae-r">57.5 / 6.05</td><td class="ae-r">92.50 / 0.6709</td><td class="ae-r">44.23 / 6.49</td><td class="ae-r">61.90 / 14.12</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">max</td><td class="ae-r">59.1 / 10.04</td><td class="ae-r">91.67* / 1.85</td><td class="ae-r">46.90 / 13.46</td><td class="ae-r">59.05 / 19.97</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">low</td><td class="ae-r">25.6 / 0.51</td><td class="ae-r">24.03* / ≥0.1092</td><td class="ae-r">7.13 / 0.2495</td><td class="ae-r">10.48 / 1.23</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">medium</td><td class="ae-r">30.9 / 0.78</td><td class="ae-r">32.78 / 0.1554</td><td class="ae-r">10.97 / 0.3235</td><td class="ae-r">16.19 / 2.14</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">high</td><td class="ae-r">41.5 / 1.64</td><td class="ae-r">67.36 / 0.2768</td><td class="ae-r">25.53 / 0.7604</td><td class="ae-r">34.29 / 4.98</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">xhigh</td><td class="ae-r">49.9 / 4.09</td><td class="ae-r">83.89 / 0.5462</td><td class="ae-r">35.65 / 2.71</td><td class="ae-r">52.38 / 12.77</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">max</td><td class="ae-r">54.7 / 10.02</td><td class="ae-r">-</td><td class="ae-r">41.94 / 11.56</td><td class="ae-r">53.33 / 23.76</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">LOW</td><td class="ae-r">54.2 / 7.19</td><td class="ae-r">49.58 / 0.0985</td><td class="ae-r">29.62 / 13.19</td><td class="ae-r">61.90 / 18.89</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">MEDIUM</td><td class="ae-r">58.4 / 6.59</td><td class="ae-r">94.17* / 0.3752</td><td class="ae-r">39.45 / 10.07</td><td class="ae-r">62.38 / 17.57</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">HIGH</td><td class="ae-r">60.1 / 7.76</td><td class="ae-r">92.08* / 0.6839</td><td class="ae-r">40.56 / 12.02</td><td class="ae-r">64.76 / 19.97</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">LOW</td><td class="ae-r">26.9 / 0.37</td><td class="ae-r">65.83 / 0.1418</td><td class="ae-r">9.29 / 0.6075</td><td class="ae-r">2.38 / 0.9446</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">MEDIUM</td><td class="ae-r">41.1 / 0.80</td><td class="ae-r">89.17 / 0.2839</td><td class="ae-r">31.52 / 0.9618</td><td class="ae-r">15.24 / 2.16</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">HIGH</td><td class="ae-r">51.0 / 1.87</td><td class="ae-r">90.00 / 0.4590</td><td class="ae-r">36.33 / 2.58</td><td class="ae-r">41.43 / 5.27</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">XHIGH</td><td class="ae-r">54.1 / 3.16</td><td class="ae-r">92.50 / 1.26</td><td class="ae-r">38.96 / 4.47</td><td class="ae-r">49.52 / 8.30</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">LOW</td><td class="ae-r">-</td><td class="ae-r">42.08* / 0.0738</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">MEDIUM</td><td class="ae-r">47.7 / 8.63</td><td class="ae-r">87.08* / 0.1373</td><td class="ae-r">25.02 / 15.39</td><td class="ae-r">48.57 / 22.49</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">HIGH</td><td class="ae-r">50.5 / 7.06</td><td class="ae-r">91.25* / 0.3249</td><td class="ae-r">25.71 / 12.76</td><td class="ae-r">52.86 / 17.14</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>1)  각 칸은 점수 / 과제당 평균 비용(미국 달러) 순입니다. 종합지수는 점, 나머지는 %로 표시했습니다.<br>2)  ‘-’는 점수나 비용을 확인하지 못했다는 뜻입니다. 개별 평가에서 1달러 미만인 비용은 소수 넷째 자리까지 표시했습니다.<br>3)  ARC의 사용량 기록이 불완전한 10개 설정(*)은 효율적 경계와 예산 비교에서 제외했습니다. ‘≥’는 비용의 하한을 뜻합니다.</span></div><div class="ae-source"><span>자료:</span> <span>Artificial Analysis, ARC Prize. 공개 측정값을 필자가 정리했습니다.</span></div></div>

<h3 id="measure-34">문서, 자동화, 수학 평가</h3>

<p>앞 표와 같은 순서로 모델과 설정을 배열했습니다. 자동화 평가는 부록 A에서 설명한 판본별 차이를 반영해 열을 구분했습니다. 수학은 2026년 10월 문항의 결과입니다.</p>

<div class="ae-table" id="tab-b-2" data-measurement="true"><div role="region" tabindex="0" aria-label="[표B-2] 모델과 추론 설정별 문서 분석, 업무 자동화, 수학 문제의 점수와 비용" class="ae-grid"><table><caption>[표B-2] 모델과 추론 설정별 문서 분석, 업무 자동화, 수학 문제의 점수와 비용<span class="ae-scroll-tip">좌우로 이동 가능한 표</span></caption><thead><tr><th scope="col" class="ae-l">모델</th><th scope="col" class="ae-l">설정</th><th scope="col" class="ae-r">문서 분석</th><th scope="col" class="ae-r">자동화 1.5.3</th><th scope="col" class="ae-r">수학 10월</th><th scope="col" class="ae-r">자동화 1.0.6</th></tr></thead><tbody><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">low</td><td class="ae-r">33.40 / 1.40</td><td class="ae-r">12.00 / 0.46</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">medium</td><td class="ae-r">32.40 / 1.40</td><td class="ae-r">31.00 / 0.56</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">high</td><td class="ae-r">32.00 / 1.41</td><td class="ae-r">40.00 / 0.73</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">xhigh</td><td class="ae-r">33.20 / 1.45</td><td class="ae-r">45.00 / 0.89</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">max</td><td class="ae-r">31.60 / 1.61</td><td class="ae-r">45.00 / 1.18</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">GPT-6.3 Astra</th><td class="ae-l">persistent</td><td class="ae-r">32.00 / 3.30</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">low</td><td class="ae-r">28.00 / 1.32</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">37.14 / 0.44</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">medium</td><td class="ae-r">28.40 / 1.33</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">43.84 / 0.55</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">high</td><td class="ae-r">28.60 / 1.36</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">47.95 / 0.67</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">xhigh</td><td class="ae-r">28.00 / 1.40</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">47.18 / 0.70</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Astra</th><td class="ae-l">max</td><td class="ae-r">29.80 / 1.67</td><td class="ae-r">-</td><td class="ae-r">95.74+ / 2.31</td><td class="ae-r">52.36 / 0.83</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">low</td><td class="ae-r">28.60 / 0.3312</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">31.20 / 0.13</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">medium</td><td class="ae-r">29.20 / 0.3344</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">40.18 / 0.18</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">high</td><td class="ae-r">28.80 / 0.3411</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">41.25 / 0.21</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">xhigh</td><td class="ae-r">28.40 / 0.3588</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">40.64 / 0.23</td></tr><tr><th scope="row" class="ae-l">GPT-6.2 Sol</th><td class="ae-l">max</td><td class="ae-r">30.00 / 0.3964</td><td class="ae-r">-</td><td class="ae-r">95.74+ / 0.60</td><td class="ae-r">41.10 / 0.27</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">low</td><td class="ae-r">26.80 / 1.53</td><td class="ae-r">23.00 / 1.76</td><td class="ae-r">-</td><td class="ae-r">39.73 / 1.30</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">medium</td><td class="ae-r">23.80 / 1.56</td><td class="ae-r">28.00 / 1.83</td><td class="ae-r">-</td><td class="ae-r">40.18 / 1.35</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">high</td><td class="ae-r">21.80 / 1.64</td><td class="ae-r">32.00 / 2.24</td><td class="ae-r">-</td><td class="ae-r">44.29 / 1.69</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">xhigh</td><td class="ae-r">21.40 / 1.85</td><td class="ae-r">38.00 / 2.88</td><td class="ae-r">-</td><td class="ae-r">47.95 / 2.29</td></tr><tr><th scope="row" class="ae-l">Claude Fable 5.2</th><td class="ae-l">max</td><td class="ae-r">24.20 / 2.52</td><td class="ae-r">45.00 / 5.27</td><td class="ae-r">93.62+ / 22.28</td><td class="ae-r">51.45 / 4.64</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">low</td><td class="ae-r">25.60 / 0.7641</td><td class="ae-r">11.00 / 0.66</td><td class="ae-r">-</td><td class="ae-r">24.20 / 0.51</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">medium</td><td class="ae-r">25.60 / 0.7953</td><td class="ae-r">15.00 / 0.84</td><td class="ae-r">-</td><td class="ae-r">29.53 / 0.65</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">high</td><td class="ae-r">28.80 / 0.8254</td><td class="ae-r">14.00 / 0.91</td><td class="ae-r">79.79 / 2.19</td><td class="ae-r">33.03 / 0.71</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">xhigh</td><td class="ae-r">26.60 / 0.9643</td><td class="ae-r">23.00 / 1.07</td><td class="ae-r">-</td><td class="ae-r">35.77 / 0.89</td></tr><tr><th scope="row" class="ae-l">Claude Opus 5.5</th><td class="ae-l">max</td><td class="ae-r">26.20 / 1.55</td><td class="ae-r">27.00 / 1.58</td><td class="ae-r">-</td><td class="ae-r">42.47 / 1.44</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">low</td><td class="ae-r">16.00 / 0.3723</td><td class="ae-r">3.00 / 0.32</td><td class="ae-r">-</td><td class="ae-r">18.26 / 0.28</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">medium</td><td class="ae-r">20.20 / 0.3814</td><td class="ae-r">3.00 / 0.33</td><td class="ae-r">-</td><td class="ae-r">23.29 / 0.31</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">high</td><td class="ae-r">25.20 / 0.4086</td><td class="ae-r">8.00 / 0.42</td><td class="ae-r">-</td><td class="ae-r">29.38 / 0.36</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">xhigh</td><td class="ae-r">24.60 / 0.4601</td><td class="ae-r">17.00 / 0.53</td><td class="ae-r">-</td><td class="ae-r">36.83 / 0.48</td></tr><tr><th scope="row" class="ae-l">Claude Sonnet 5.5</th><td class="ae-l">max</td><td class="ae-r">25.80 / 0.7943</td><td class="ae-r">35.00 / 1.11</td><td class="ae-r">-</td><td class="ae-r">44.75 / 1.14</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">LOW</td><td class="ae-r">28.60 / 0.3812</td><td class="ae-r">35.00 / 1.40</td><td class="ae-r">-</td><td class="ae-r">31.51 / 1.02</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">MEDIUM</td><td class="ae-r">29.60 / 0.4797</td><td class="ae-r">37.00 / 2.90</td><td class="ae-r">-</td><td class="ae-r">52.97 / 1.65</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Carbon</th><td class="ae-l">HIGH</td><td class="ae-r">28.40 / 0.8470</td><td class="ae-r">45.00 / 4.52</td><td class="ae-r">93.62+ / 5.29</td><td class="ae-r">53.88 / 2.12</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">LOW</td><td class="ae-r">28.20 / 0.1528</td><td class="ae-r">19.00 / 0.19</td><td class="ae-r">-</td><td class="ae-r">30.59 / 0.18</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">MEDIUM</td><td class="ae-r">32.80 / 0.1736</td><td class="ae-r">36.00 / 0.35</td><td class="ae-r">-</td><td class="ae-r">46.73 / 0.41</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">HIGH</td><td class="ae-r">30.00 / 0.2015</td><td class="ae-r">44.00 / 0.64</td><td class="ae-r">-</td><td class="ae-r">51.14 / 0.82</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Hydrogen</th><td class="ae-l">XHIGH</td><td class="ae-r">27.60 / 0.4368</td><td class="ae-r">-</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">LOW</td><td class="ae-r">-</td><td class="ae-r">17.00 / 0.88</td><td class="ae-r">-</td><td class="ae-r">-</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">MEDIUM</td><td class="ae-r">25.60 / 0.3795</td><td class="ae-r">22.00 / 1.47</td><td class="ae-r">-</td><td class="ae-r">50.08 / 1.54</td></tr><tr><th scope="row" class="ae-l">Gemini 4 Argon</th><td class="ae-l">HIGH</td><td class="ae-r">21.80 / 0.5187</td><td class="ae-r">28.00 / 2.47</td><td class="ae-r">82.98+ / 3.26</td><td class="ae-r">51.29 / 1.70</td></tr></tbody></table></div><div class="ae-note"><span>주:</span> <span>1)  각 칸은 점수(%) / 과제당 평균 비용(미국 달러) 순입니다. 점수나 비용을 확인하지 못한 칸에는 ‘-’를 표시했습니다.<br>2)  MathArena가 문제 공개 후에 출시됐다고 표시한 모델에는 +를 붙였습니다. 95% 신뢰구간은 <a href="/post/frontier-llm-cost-performance/#fig-4-2" class="display-ref">[그림4-2]</a>에 표시했습니다.<br>3)  <a href="/post/frontier-llm-cost-performance/#fig-6-2" class="display-ref">[그림6-2]</a>의 자동화 평가와 2026년 11월 18일에 기록한 구판(1.0.6)은 과제와 채점 방식이 달라 직접 비교하기 어렵습니다.</span></div><div class="ae-source"><span>자료:</span> <span>Artificial Analysis, Zapier, MathArena. 공개 측정값을 필자가 정리했습니다.</span></div></div>

<p class="ae-context">수학 정답률의 95% 신뢰구간 반폭은 GPT-6.2 Sol과 Astra가 5.77%포인트, Gemini 4 Carbon과 Claude Fable 5.2가 6.99%포인트, Gemini 4 Argon이 7.60%포인트, Claude Opus 5.5가 8.12%포인트입니다.</p>

</details>

<details class="ae-extra">
<summary>

## 참고문헌과 자료 출처 {#references}

</summary>

<p>단가와 추론 설정은 개발사 문서에서, 문항 구성과 채점 기준은 평가기관의 설명에서 확인했습니다. 각 자료명은 해당 원문으로 연결됩니다.</p>

<h3>함께 읽을 글</h3><dl class="ae-links"><dt>2026. 07. 28.</dt><dd><a href="https://www.aieconlab.com/post/trend16_intelligence_price/">토큰 단가와 과제 비용은 다르다</a></dd><dt>2026. 08. 05.</dt><dd><a href="https://www.aieconlab.com/post/analysis_dml_401k/">잔차끼리의 회귀와 401(k) 재추정</a></dd><dt>2026. 08. 20.</dt><dd><a href="https://www.aieconlab.com/post/trend21_dokpamo_2nd_eval/">국가대표 AI 2차 평가의 25점과 75점</a></dd><dt>2026. 11. 29.</dt><dd><a href="https://www.aieconlab.com/post/analysis_pca_fredmd/">비지도학습의 경제학 (상)   FRED-MD의 공통요인</a></dd><dt>2026. 11. 29.</dt><dd><a href="https://www.aieconlab.com/post/analysis_cluster_text_fomc/">비지도학습의 경제학 (하)   경기지표와 FOMC 성명</a></dd></dl>

<h3>모델별 단가와 추론 설정</h3><dl class="ae-links"><dt>OpenAI</dt><dd><a href="https://developers.openai.com/api/docs/models/gpt-6.3-astra">GPT-6.3 Astra</a><a href="https://developers.openai.com/api/docs/models/gpt-6.2-astra">GPT-6.2 Astra</a><a href="https://developers.openai.com/api/docs/models/gpt-6.2-sol">GPT-6.2 Sol</a></dd><dt>OpenAI</dt><dd><a href="https://developers.openai.com/api/docs/guides/reasoning">추론 강도</a><a href="https://developers.openai.com/api/docs/guides/persistent-reasoning">Persistent reasoning</a><a href="https://openai.com/index/introducing-gpt-6-3-astra/">모델 발표 자료</a></dd><dt>Anthropic</dt><dd><a href="https://platform.claude.com/docs/en/about-claude/pricing">Claude API 요금표</a><a href="https://platform.claude.com/docs/en/build-with-claude/effort">Effort 설정과 적용 범위</a></dd><dt>Google</dt><dd><a href="https://ai.google.dev/gemini-api/docs/pricing">Gemini API 요금표</a><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/thinking">Thinking level</a></dd></dl>

<h3>종합지수와 평가 방법</h3><dl class="ae-links"><dt>Artificial Analysis</dt><dd><a href="https://artificialanalysis.ai/methodology/intelligence-benchmarking">Intelligence Index v5.0.2의 구성과 가중치</a></dd><dt>Artificial Analysis</dt><dd><a href="https://artificialanalysis.ai/methodology">토큰 사용량과 과제당 평균 비용 계산</a></dd><dt>Artificial Analysis</dt><dd><a href="https://artificialanalysis.ai/models/gpt-6-2-astra">GPT-6.2 Astra</a><a href="https://artificialanalysis.ai/models/gpt-6-3-astra">GPT-6.3 Astra</a><a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">두 실행 방식의 비교</a></dd><dt>ARC Prize</dt><dd><a href="https://arcprize.org/arc-agi/2">ARC-AGI-2의 문제와 채점 방법</a></dd><dt>MathArena</dt><dd><a href="https://matharena.ai/competitions">수학 평가의 구성과 집계 방법</a></dd></dl>

</details>

<details class="ae-extra">
<summary>

## 평가별 원자료와 그림 찾아보기 {#materials}

</summary>

<p>평가명은 원자료로, 그림 번호는 해당 그림으로 연결됩니다. 공개 순위표가 바뀌어도 이 글에서 비교한 값은 <a href="/post/frontier-llm-cost-performance/#tab-b-1" class="display-ref">[표B-1]</a>과 <a href="/post/frontier-llm-cost-performance/#tab-b-2" class="display-ref">[표B-2]</a>에서 확인할 수 있습니다.</p>

<div class="ae-collection"><div><a href="/post/frontier-llm-cost-performance/#fig-3-1">[그림3-1]</a><a href="https://artificialanalysis.ai/embed/llm-performance-leaderboard">AA Intelligence Index v5.0.2</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#index" target="_blank" rel="noopener" aria-label="AA Intelligence Index v5.0.2 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-4-1">[그림4-1]</a><a href="https://arcprize.org/leaderboard">ARC-AGI-2</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#arc" target="_blank" rel="noopener" aria-label="ARC-AGI-2 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-4-2">[그림4-2]</a><a href="https://matharena.ai/?comp=arxiv--october&amp;view=problem">ArXivMath 2026.10</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#math" target="_blank" rel="noopener" aria-label="ArXivMath 2026.10 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-5-1">[그림5-1]</a><a href="https://artificialanalysis.ai/evaluations/frontiercode-2-0">FrontierCode-AA 2.0</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#code" target="_blank" rel="noopener" aria-label="FrontierCode-AA 2.0 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-5-2">[그림5-2]</a><a href="https://artificialanalysis.ai/evaluations/terminal-bench-science">Terminal-Bench-Science 0.1</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#science" target="_blank" rel="noopener" aria-label="Terminal-Bench-Science 0.1 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-6-1">[그림6-1]</a><a href="https://artificialanalysis.ai/evaluations/gdp-pdf">GDP.pdf</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#documents" target="_blank" rel="noopener" aria-label="GDP.pdf 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-6-2">[그림6-2]</a><a href="https://zapier.com/benchmarks">AutomationBench 1.5.3</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#zap153" target="_blank" rel="noopener" aria-label="AutomationBench 1.5.3 대화형 그래프 열기">그래프 열기</a></div><div><a href="/post/frontier-llm-cost-performance/#fig-a-1">[그림A-1]</a><a href="https://zapier.com/benchmarks/gemini-carbon-4-report">AutomationBench 1.0.6</a><a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html#zap" target="_blank" rel="noopener" aria-label="AutomationBench 1.0.6 대화형 그래프 열기">그래프 열기</a></div></div>

<p><a href="https://zapier.com/benchmarks/gpt6_3-astra-report">Zapier의 GPT-6.3 Astra 평가 보고서</a>에서 반복 실행 결과를 확인할 수 있습니다.</p>

<p>‘그래프 열기’에서 모델과 추론 강도를 선택해 평가 결과를 비교할 수 있습니다. <a href="/documents/frontier-llm-cost-performance/frontier-llm-figures-2026-12-12.html" download>그래프 HTML 내려받기</a></p>

</details>

<p class="ae-personal"><em>본 글은 필자 개인의 의견으로, 소속 기관의 공식 입장과 무관합니다.</em></p>

<script>
(() => {
  const article = document.querySelector('#article-content');
  const groups = Array.from(article.querySelectorAll('details.ae-extra'));
  function reveal(hash) {
    if (!hash) return;
    let target;
    try {target = document.getElementById(decodeURIComponent(hash.slice(1)));} catch {return;}
    if (!target || !article.contains(target)) return;
    const parent = target.closest('details.ae-extra');
    if (parent) {
      parent.open = true;
      if (target.closest('summary')) target=parent;
    }
    return target;
  }
  function move(hash) {
    const node = reveal(hash);
    if (node) requestAnimationFrame(()=>node.scrollIntoView({block:'start',behavior:'instant'}));
  }
  document.addEventListener('click',e=>{
    if(e.defaultPrevented || e.button!==0 || e.ctrlKey || e.shiftKey || e.altKey || e.metaKey) return;
    const a = e.target.closest('a[href]');
    if (!a || a.pathname!==location.pathname || a.origin!==location.origin || a.search!==location.search || !a.hash) return;
    const t = reveal(a.hash);
    if (!t) return;
    const mobile=a.closest('.article-toc--mobile');
    if(mobile) mobile.open=false;
    if(a.hash===location.hash) move(a.hash);
  });
  window.addEventListener('hashchange',()=>move(location.hash));
  window.addEventListener('pageshow',()=>move(location.hash));
  let remember=[];
  window.addEventListener('beforeprint',()=>{remember=groups.map(d=>d.open);groups.forEach(d=>d.open=true);});
  window.addEventListener('afterprint',()=>groups.forEach((d,j)=>d.open=remember[j]));
  if(typeof HTMLDialogElement==='undefined')return;
  const dlg=document.createElement('dialog');dlg.className='ae-dialog';dlg.setAttribute('aria-label','그림 확대 보기');
  const btn=document.createElement('button');btn.type='button';btn.textContent='닫기';
  const img=document.createElement('img');dlg.append(btn,img);document.body.append(dlg);
  btn.addEventListener('click',()=>dlg.close());
  dlg.addEventListener('click',e=>{if(e.target===dlg)dlg.close();});
  article.querySelectorAll('.ae-zoom').forEach(a=>a.addEventListener('click',e=>{
    if(e.ctrlKey||e.shiftKey||e.altKey||e.metaKey)return;
    e.preventDefault();
    const original=a.querySelector('img');img.src=original.src;img.alt=original.alt;
    dlg.showModal();dlg.scrollLeft=0;dlg.scrollTop=0;
  }));
})();

</script>
