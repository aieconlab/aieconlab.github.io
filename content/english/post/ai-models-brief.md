---
title: "AI 모델 9종의 성능과 비용"
date: 2026-12-12T09:05:00+09:00
images:
  - "images/post/ai-models-brief.png"
description: "GPT, Claude, Gemini 아홉 모델의 과제당 평균 비용과 성능을 종합지수와 여섯 가지 평가로 비교했습니다."
summary: "Claude Fable 5.2의 max가 종합지수 64.8점으로 가장 높았습니다. 과제당 평균 비용이 3달러 이내인 설정 중에서는 GPT-6.3 Astra의 xhigh가 62.2점으로 가장 높았습니다."
categories: ["AI_트렌드"]
tags: ["AI", "LLM", "ECONOMICS", "BENCHMARK"]
type: "regular"
balanceCardTitle: true
draft: false
---

<style>
.article-section .article-header h1,#article-content .brief h2{color:#142667;word-break:keep-all;text-wrap:balance}
#article-content .brief{word-break:keep-all;overflow-wrap:anywhere}
#article-content .brief a{color:#243e83;text-underline-offset:.18em}
#article-content .brief a:hover{color:#b01630}
.brief-links{display:flex;flex-wrap:wrap;gap:.55em;margin:0 0 1.35em}
#article-content .brief-links a{display:inline-flex;align-items:baseline;gap:.5em;background:#eff3fa;color:#152e66;border-radius:4px;padding:.58em .88em;text-decoration:none;font-size:.93em;font-weight:600;line-height:1.5}
#article-content .brief-links a:hover{background:#e0e8f7}
#article-content .brief-links a:first-child{color:white;background:#152e66}
#article-content .brief-links a:first-child:hover{background:#253f88}
.brief-links small{font-size:.8em;font-weight:500}
#article-content .brief .brief-note{font-size:.87em;line-height:1.7;color:#425777;margin:.5em 0}
#article-content .brief-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1.4rem 1.8rem;margin:1.4em 0}
#article-content .brief-grid img{display:block;width:100%;height:auto;margin:0;padding:0;border:0;border-radius:0}
#article-content .brief .brief-end{border-left:3px solid #b01630;background:#f4f6fa;padding:1em 1.25em;margin:1.7em 0 0}
@media(max-width:767px){#article-content .brief-grid{grid-template-columns:1fr}#article-content .brief-links a{font-size:.88em}}
@media print{.brief-links{display:none}.brief-grid img{break-inside:avoid}}
</style>

<div class="brief">
<nav class="brief-links" aria-label="요약판과 전체판">
<a href="/documents/ai-models-brief/ai-models-brief-2026-12-12.pdf" download>요약판 PDF 내려받기 <small>2쪽</small></a>
<a href="/post/frontier-llm-cost-performance/">전체판 읽기 <small>36쪽</small></a>
<a href="/documents/ai-models-brief/ai-models-brief-2026-12-12.html" target="_blank" rel="noopener">대화식 그래프 열기</a>
</nav>
<p>GPT, Claude, Gemini 아홉 모델의 추론 설정 40개를 비교했습니다. 종합지수는 아홉 가지 평가 점수의 가중평균입니다. Claude Fable 5.2의 max가 64.8점으로 가장 높았고 과제당 평균 비용은 26.54달러였습니다. 평균 비용이 3달러 이내인 설정 중에서는 GPT-6.3 Astra의 xhigh가 62.2점으로 가장 높았습니다.</p>
<p><strong>종합지수가 62.2점으로 같아도 과제당 평균 비용은 최대 5.4배 차이가 났습니다.</strong> 위 그림에서 GPT-6.3 Astra의 xhigh(A)는 2.74달러, GPT-6.2 Astra의 max(B)는 4달러, Claude Fable 5.2의 xhigh(C)는 14.83달러였습니다.</p>
<p class="brief-note">주: 가로축은 과제당 평균 비용(미국 달러, 로그 눈금), 세로축은 종합지수(점)입니다. 각 모델에서 추론 강도가 한 단계씩 높아지는 설정을 선으로 이었습니다. 시간 한도를 지정하는 GPT-6.3 Astra의 persistent는 별표로 표시했습니다.</p>
<p class="brief-note">자료: <a href="https://artificialanalysis.ai/embed/llm-performance-leaderboard">Artificial Analysis, Intelligence Index v5.0.2</a>.</p>
<h2>평가별로 본 모델의 성능과 비용</h2>
<p>같은 예산에서도 과제에 따라 가장 높은 점수를 받은 모델이 달랐습니다. 과제당 평균 비용이 3달러 이내인 설정 가운데 코드 수정에서는 GPT-6.2 Astra의 medium이 46.56%로, 과학 계산에서는 GPT-6.3 Astra의 medium이 73.33%로 가장 높았습니다.</p>
<p>아래 그림은 각 평가의 채점 기준과 그에 가까운 경제학 연구 사례를 함께 제시합니다. 각 모델에서 평균 3달러 이내로 가장 높은 점수를 낸 설정을 골라 상위 두 모델을 그림 아래에 표시했습니다.</p>
<div class="brief-grid">
<img width="1012" height="676" loading="lazy" src="/images/post/ai-models-brief/arc.png" alt="격자 추론(ARC-AGI-2). 예시에서 규칙을 찾아 모든 칸을 맞힙니다. 업종 코드 변환 규칙을 찾는 일과 비슷합니다. GPT-6.2 Astra xhigh 95.83%, 0.50달러. Claude Fable 5.2 xhigh 93.75%, 0.98달러.">
<img width="1012" height="676" loading="lazy" src="/images/post/ai-models-brief/math.png" alt="수학(ArXivMath 2026.10). 수학 논문에서 출제한 47문항의 최종 답을 채점합니다. 예를 들어 고용 한도 안에서 이윤을 극대화하는 고용량을 구합니다. GPT-6.2 Sol max와 GPT-6.2 Astra max는 모두 95.74%로 비용은 각각 0.60달러와 2.31달러입니다.">
<img width="1012" height="676" loading="lazy" src="/images/post/ai-models-brief/code.png" alt="코드 수정(FrontierCode-AA 2.0). 필수 검사를 통과한 코드에 항목별로 점수를 줍니다. 예를 들어 교역국을 추가한 뒤 국가별 가중치를 검사합니다. GPT-6.2 Astra medium 46.56%, 1.91달러. GPT-6.3 Astra high 44.95%, 2.56달러.">
<img width="1012" height="676" loading="lazy" src="/images/post/ai-models-brief/science.png" alt="과학 계산(Terminal-Bench-Science 0.1). 계산을 실행해 모든 검사를 통과한 비율입니다. 연구 사례로 추정 실패 건수와 신뢰구간 포함률을 함께 보고합니다. GPT-6.3 Astra medium 73.33%, 2.40달러. GPT-6.2 Sol high 67.62%, 1.48달러.">
<img width="1012" height="676" loading="lazy" src="/images/post/ai-models-brief/documents.png" alt="문서 분석(GDP.pdf). 문서를 읽고 모든 항목에 정확히 답한 비율입니다. 예를 들어 같은 기간의 전망치를 대조해 수정 폭을 계산합니다. GPT-6.3 Astra low 33.4%, 1.40달러. Gemini 4 Hydrogen MEDIUM 32.8%, 0.17달러.">
<img width="1012" height="676" loading="lazy" src="/images/post/ai-models-brief/automation.png" alt="업무 자동화(AutomationBench 1.5.3). 같은 업무를 다섯 번 반복해 모두 성공한 업무의 비율입니다. 예를 들어 지난달 자료를 보존하고 새 표에 수정치를 반영합니다. GPT-6.3 Astra xhigh 45%, 0.89달러. Gemini 4 Hydrogen HIGH 44%, 0.64달러.">
</div>
<p class="brief-note">주: 가로축은 과제당 평균 비용(미국 달러, 로그 눈금), 세로축은 점수(%)입니다. 빨간 점선은 3달러, 빈 기호는 한도를 초과한 설정입니다. 동점이면 비용이 낮은 설정을 골랐습니다. 비용 기록이 불완전한 설정은 제외했습니다.</p>
<p class="brief-note">자료: Artificial Analysis, ARC Prize, MathArena, Zapier. <a href="/documents/ai-models-brief/ai-models-brief-2026-12-12.html" target="_blank" rel="noopener">대화식 그래프</a>에서 평가 기준과 비용 한도를 바꿔 비교할 수 있습니다.</p>
<p class="brief-end">논문의 회귀분석 표를 재현할 때는 추정치가 일치해도 표본 구성이 다르면 코드를 다시 확인해야 합니다. <strong><a href="/post/frontier-llm-cost-performance/">전체판 「프론티어 AI 모델의 비용과 성능 비교」</a></strong>에서는 오류를 고치고 결과를 검증하는 시간까지 고려해 연구 비용을 비교합니다.</p>
</div>
