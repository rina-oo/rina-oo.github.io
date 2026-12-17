---
title: '리뷰 허브: representation-learning'
type: topic
topic: representation-learning
tags:
- representation-learning
added: '2026-10-02'
---
# 리뷰 허브: representation-learning

일일 논문 리뷰 중 `representation-learning` 태그가 붙은 논문들.
- 2026-10-02 [[2609.36484|모델이 아니라 방향을 베낀다]] — RL로 학습된 teacher를 on-policy distillation으로 베낄 때, teacher를 '도착점'이 아니라 '방향'으로 보자는 제안입니다. hidden state 공간에서 base→teacher residual을 teacher보다 더 멀리 extrapolate해서 학생에게 가르치면, 네 가지 base/teacher 조합 모두에서 student가 teacher를 능가합니다.
- 2026-10-26 [[2610.30926|MLLM 잠재표현이 생성 모델에 무시당하는 문제]] — HKUST와 Tencent Video 연구진이 제안한 FAPL은 MLLM이 만든 잠재표현을 비디오 생성 모델이 무시하고 우회하는 문제를 3단계 학습으로 해결해, 제한된 입력으로부터의 시간적 추론과 캐릭터·장면·행동·카메라별 선택적 제어를 모두 개선합니다.
- 2026-11-11 [[2611.12806|센서가 달라도 '만졌다'는 사실은 같다]] — 서로 다른 원리로 동작하는 피에조저항·자기·시각 촉각 센서의 신호를 하나의 인코더로 통합해서, 센서를 바꿔도 다시 학습하지 않고 접촉 물리량을 읽어내고 로봇 정책 성능까지 끌어올리는 LingBot-Touch 논문 리뷰입니다.
- 2026-12-17 [[2612.22573|구 위에서는 가려지는 게 없다]] — 평범한 사전학습 ViT를 85k장의 파노라마에 1.5 GPU-시간만 들여 360도 전용 인코더로 바꾸는 latent prediction 레시피를 다룬 논문입니다.
