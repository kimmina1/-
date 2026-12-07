발표 질의응답 
질문: 슬라이드 4쪽 부분에 DAG 다이어그램에서 이상한 부분이 뭐라고 생각하나요?
답변: 발표 슬라이드에서는 청중의 가독성을 고려해, 교란변수·매개변수·노출·결과 변수의 역할과 보정 집합 선정 논리를 한눈에 보여드리고자 변수군을 묶어 개념도 형태로 단순화하여 제시했습니다. 그로 인해 교란변수에서 종속변수로 향하는 직접 화살표가 생략되어 오류가 났습니다. 실제 분석과 보정 변수 선정은 보고서에 수록한 개별 변수 간 인과 경로가 모두 반영된 정식 DAG를 기준으로 수행했습니다.

```mermaid
flowchart LR
  %% 주요 노출 및 결과
  Stress["스트레스 인지 여부 (노출)"]
  Sleep["하루 평균 수면시간 (결과)"]

  %% 인구사회·경제적 요인 (교란변수 후보)
  Age["연령"]
  Sex["성별"]
  Mar["결혼 여부"]
  Inc["소득 4분위수"]
  Edu["교육수준"]
  Econ["경제활동 상태 (EC1_1)"]
  WorkHr["주당 평균 근로시간 (EC_wht_23)"]
  WorkTp["근로형태 (EC_wht_5)"]

  %% 건강행태 및 정신건강 요인
  Htn["고혈압 의사진단 (DI1_dg)"]
  Smoke["현재 흡연 (sm_presnt)"]
  Drink["1년간 음주빈도 (BD1_11)"]
  Pa["유산소 신체활동 (pa_aerobic)"]
  Phq["우울 PHQ-9 점수"]
  Gad["불안 GAD-7 점수"]

  %% 인구사회·경제적 배경 -> 노출/결과/근로·건강행태
  Age --> Stress
  Age --> Sleep
  Age --> Mar
  Age --> Edu
  Age --> Econ
  Age --> Htn
  Age --> Smoke
  Age --> Drink
  Age --> Pa

  Sex --> Stress
  Sex --> Sleep
  Sex --> Econ
  Sex --> WorkTp
  Sex --> Smoke
  Sex --> Drink

  Mar --> Stress
  Mar --> Sleep
  Mar --> Inc

  Edu --> Inc
  Edu --> Econ
  Edu --> WorkTp
  Edu --> Stress
  Edu --> Sleep

  Inc --> Stress
  Inc --> Sleep
  Inc --> Htn
  Inc --> Pa

  Econ --> WorkHr
  Econ --> WorkTp
  Econ --> Stress
  Econ --> Sleep

  WorkHr --> Stress
  WorkHr --> Sleep
  WorkTp --> Stress
  WorkTp --> Sleep

  %% 노출 -> 수면 및 잠재적 매개/정신건강·행태 경로
  Stress --> Sleep
  Stress --> Phq
  Stress --> Gad
  Stress --> Smoke
  Stress --> Drink
  Stress --> Pa

  Phq --> Sleep
  Gad --> Sleep
  Smoke --> Sleep
  Drink --> Sleep
  Pa --> Sleep
  Htn --> Sleep
```

## 동료평가:가장 궁금했던 점
1.하루 평균 수면시간을 주중과 주말의 가중평균으로 산출하였는데 스트레스 인지군을 주중 수면이 부족한 대신 주말 보충수면을 더 많이 취해 주중/주말 수면시간을 분리해서 분석했을 때와 결과 크기에 차이가 있을지 궁금합니다.

:만약 스트레스 인지군에서 주중 수면 부족을 주말에 몰아서 자는 ‘주말 보충수면’ 경향이 더 강하게 나타난다면, 가중평균 지표에서는 주중의 큰 수면 감소 효과가 주말 보충수면에 의해 일부 상쇄되어 실제보다 회귀계수 크기(음의 관련성)가 다소 작게 추정되었을 가능성이 충분합니다. 특히 저희 Table 1을 보면 스트레스 인지군은 비인지군보다 평균 연령이 약 6세 젊고(45.08세 vs. 51.20세), 취업자 비율(67.7% vs. 61.1%)과 주당 근로시간(39.30시간 vs. 35.88시간)이 모두 높았습니다. 이러한 인구·직업적 특성상 평일 업무로 인한 수면 부족을 주말에 보충할 여지가 큰 집단일 가능성이 높습니다. 따라서 주중과 주말 수면시간을 분리하여 분석한다면, 주중 수면시간에서는 현재 주 분석(-0.187시간, 약 11.2분 감소)보다 음의 관련성 크기가 더 크게 나타나고, 반대로 주말 수면시간에서는 차이가 줄어들거나 양의 방향(보충수면 증가)을 보일 가능성이 있습니다.
