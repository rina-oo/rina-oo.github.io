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
- 2026-11-29 [[2611.34051|작은 틈이 큰 배를 가라앉힌다]] — 긴 시퀀스를 다루는 선형 어텐션 모델 Gated DeltaNet-2가 왜 64K 학습 도중 갑자기 NaN을 뱉는지를 이론적으로 추적하고, 대칭적인 erasure와 decay로 제어되는 residual write로 이를 고치는 Stable GDN-2를 읽어봅니다.
