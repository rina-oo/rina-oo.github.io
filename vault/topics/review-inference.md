---
title: '리뷰 허브: inference'
type: topic
topic: inference
tags:
- inference
added: '2026-10-09'
---
# 리뷰 허브: inference

일일 논문 리뷰 중 `inference` 태그가 붙은 논문들.
- 2026-10-09 [[2609.38169|틀림에도 때와 장소가 있다]] — Linear attention의 recurrent state를 양자화할 때 에러가 '언제'(기억 수명)와 '어디서'(key row·value column) 생기느냐에 따라 영향이 다르다는 것을 분석하고, 이를 반영한 STEPQuant로 6비트에서 FP32급 정확도를 유지하며 서빙 메모리를 최대 68.7% 줄인 논문을 리뷰합니다.
- 2026-10-12 [[2610.12242|토큰마다 모델을 갈아 끼우는 추론, 기존 서빙 엔진은 왜 못 버텼나]] — 토큰마다 다른 LLM을 호출하는 token-level routing이 효율적이라는 건 이미 알려져 있었지만, 그걸 빠르게 서빙하는 엔진은 없었다는 문제를 request-centric 인터페이스와 delayed-batching 스케줄러로 푼 TokenRouter를 리뷰합니다.
- 2026-12-21 [[2612.29160|24GB 노트북에서 1.6조 파라미터 모델 돌리기]] — 24GB GPU 노트북에서 1.6T 파라미터 DeepSeek-V4-Pro를, 12GB 아이폰에서 748B 모델을 돌리는 온디바이스 개인비서 ESPA가 추론·컨텍스트·툴 호출 세 층의 중복 데이터 이동을 어떻게 지웠는지 살펴봅니다.
- 2026-12-28 [[2612.32186|리커런트 상태를 들고 다니면 Attention Sink가 사라진다]] — 리커런트 상태를 캐시와 함께 들고 다니면 하이브리드 LLM이 무한 반복 루프에 빠지는 이유를 규명하고, 학습 없이 KV 슬롯 추가 없이 이를 고치는 ReSink를 제안한 논문 리뷰
