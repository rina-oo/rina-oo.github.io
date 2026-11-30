---
title: '리뷰 허브: linear-attention'
type: topic
topic: linear-attention
tags:
- linear-attention
added: '2026-07-29'
---
# 리뷰 허브: linear-attention

일일 논문 리뷰 중 `linear-attention` 태그가 붙은 논문들.
- 2026-07-29 [[2607.24653|2.8조 파라미터 오픈 모델의 등장]] — Moonshot AI가 공개한 2.8T 파라미터 MoE 모델 Kimi K3의 아키텍처(KDA·AttnRes·Stable LatentMoE), 학습 레시피, 평가 결과를 심층 분석한다.
- 2026-10-09 [[2609.38169|틀림에도 때와 장소가 있다]] — Linear attention의 recurrent state를 양자화할 때 에러가 '언제'(기억 수명)와 '어디서'(key row·value column) 생기느냐에 따라 영향이 다르다는 것을 분석하고, 이를 반영한 STEPQuant로 6비트에서 FP32급 정확도를 유지하며 서빙 메모리를 최대 68.7% 줄인 논문을 리뷰합니다.
- 2026-11-30 [[2611.34051|작은 누수가 큰 배를 가라앉힌다]] — 선형 어텐션 계열 모델 GDN-2가 긴 컨텍스트 학습 중 종종 NaN으로 터지는 이유를, 비대칭 erase 연산자가 만드는 shear(전단) 성분으로 설명하고, 대칭 erasure와 decay 기반 residual write로 고친 Stable GDN-2를 읽어봅니다.
