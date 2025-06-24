# AuNP/TiO₂ Modeling Workflow

이 프로젝트는 Au 나노입자(AuNP)가 TiO₂ (101) 면 위에서 어떻게 작용할 수 있는지에 대한 계산화학 기반 모델링 작업 흐름입니다. 각 단계는 Notion 링크와 함께 설명되어 있습니다.

---

## 1. TiO₂ (101) Slab Modeling

- 4층의 TiO₂ (101) slab을 구성하고, 넓은 표면적을 가진 모델을 생성하였습니다.
- 생성된 slab에 대해 VASP를 이용해 에너지를 계산하였습니다.

🔗 [1번 작업: TiO₂ slab modeling](https://www.notion.so/1-TiO2-slab-modeling-1e048b02168d80efb4cace10703a37e9?pvs=21)

---

## 2. Au 나노입자 (13 atoms) 후보 생성

- 13개의 Au 원자로 구성된 나노입자 모델을 여러 개 설계하였습니다 (10개 미만).
- 각 구조는 나중에 TiO₂ 위에 얹기 위한 후보군입니다.

🔗 [2번 작업: Au NP 13atoms candidates](https://www.notion.so/2-Au-NP-13atoms-candidates-less-than-10-candidates-1e748b02168d806f8445d234350b8cc5?pvs=21)

---

## 3. Au NP on TiO₂ Slab

- 위 두 단계의 결과를 바탕으로 적절한 Au NP 구조를 선정하였습니다.
- 선정된 Au NP를 TiO₂ slab 위에 배치하였으며, 배치 위치에 대한 결정 문제가 존재합니다.
- 구조 최적화 및 에너지 계산은 VASP로 수행하였습니다.

🔗 [3번 작업: NP on Slab modeling](https://www.notion.so/3-NP-on-Slab-modeling-1e448b02168d8028aa0cfa8d6a8e94c8?pvs=21)

---

## 4. Oxygen Vacancy Modeling

- 산소 결손(Ov) 구조를 생성하였습니다.
- 결손 위치의 선택이 중요한 결정 요소로 작용합니다.

🔗 [4번 작업: Oxygen Vacancy Modeling](https://www.notion.so/4-Oxygen-Vacancy-Modeling-1f248b02168d8023abaaef953c1216b7?pvs=21)

---

## 5. Bader Charge Analysis

- 가장 안정한 Ov 후보 구조에 대해 Bader 전하 분석을 수행하였습니다.
- 이를 통해 전자 구조 및 국소 전하 이동을 분석하였습니다.

🔗 [Bader Charge Analysis of the stable Ov candidate](https://www.notion.so/Bader-Charge-Analysis-of-the-stable-Ov-candidate-1f548b02168d804f9107fd0086ca801b?pvs=21)

---

## 6. Density of States (DOS) Analysis

- 최종 AuNP/TiO₂ 구조의 전자 밀도 상태(DOS)를 계산하였습니다.
- 결합 상태 및 금속/반도체 성질의 상호작용을 분석하였습니다.

🔗 [Density of States analysis of AuTiO₂](https://www.notion.so/Density-of-States-analysis-of-AuTiO2-1fc48b02168d80709ffcd7ee442301b2?pvs=21)

---

## 7. Glycerol Oxidation Reaction (→ Formate)

- 최종적으로 AuNP/TiO₂ 구조를 활용하여 글리세롤 산화를 통해 포름산(formate)으로 전환하는 반응 경로를 연구할 예정입니다.
- 이 단계는 향후 계산 및 메커니즘 제안을 포함할 수 있습니다.

---

> 각 링크는 Notion 페이지로 연결되어 있으며, 자세한 모델링 조건과 계산 결과는 해당 페이지에서 확인하실 수 있습니다.
