---
title: '리뷰 허브: efficiency'
type: topic
topic: efficiency
tags:
- efficiency
added: '2026-09-19'
---
# 리뷰 허브: efficiency

일일 논문 리뷰 중 `efficiency` 태그가 붙은 논문들.
- 2026-09-19 [[2609.19969|토큰당 KV 캐시 890바이트]] — 552B 파라미터 멀티모달 MoE 모델이면서 토큰당 글로벌 KV 캐시를 890바이트(DeepSeek-V4-Flash 대비 1/4)까지 줄인 DeepSeek-V4.1-Flash의 아키텍처와 성능을 읽는다.
- 2026-10-09 [[2609.38169|틀림에도 때와 장소가 있다]] — Linear attention의 recurrent state를 양자화할 때 에러가 '언제'(기억 수명)와 '어디서'(key row·value column) 생기느냐에 따라 영향이 다르다는 것을 분석하고, 이를 반영한 STEPQuant로 6비트에서 FP32급 정확도를 유지하며 서빙 메모리를 최대 68.7% 줄인 논문을 리뷰합니다.
- 2026-10-15 [[2610.18773|결정에도 전용 설계가 필요하다]] — 도구 선택·문서 식별·분류 같은 '한 번에 끝나는 결정'을 LLM이 답 토큰으로 처리하는 관행이 순서에 취약하고 캐싱이 안 되고 null 처리가 어색하다는 문제를 짚고, 요청과 후보를 분리 인코딩한 뒤 가벼운 상태 갱신만 후보 집합에 노출시키는 Jeva 아키텍처를 리뷰합니다.
- 2026-11-20 [[2611.24738|한 번의 forward pass로 그림을 그리다]] — diffusion도 autoregressive도 아닌 제3의 패러다임으로, frozen VLM 한 번의 forward pass만으로 512px 이미지를 78ms에 생성하는 Jeveration 논문을 읽고 정리했습니다.
- 2026-12-05 [[2611.41659|사람보다 빨리, 정확하게 누를 수 있을까]] — GUI 에이전트의 정확도만 보지 않고 사람 전문가와 같은 시간 안에 눌렀는지까지 재는 벤치마크 ScreenSpot-Efficiency와 H-GATE 지표를 읽어봅니다. 화면이 계속 바뀌는 상황에서는 최고 모델도 사람 효율의 절반에 못 미칩니다.
