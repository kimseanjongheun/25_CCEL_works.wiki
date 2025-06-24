# 연구실 과제 (Laboratory Project)

> 25년 4월 17일날 받은 과제들이다

## 완료된 과제

### [Bader Charge Analysis](링크-추가-필요)
- 상태: ✅ 완료

### [Density of State (d-band) analysis](링크-추가-필요)
- 상태: ✅ 완료

## 진행 중인 과제: AuNP/TiO2 modeling

### 1. TiO2 (101) slab modeling
- 4 layers, large area 모델링
- VASP를 이용한 에너지 계산
- [상세 정보](링크-추가-필요)

### 2. Au NP 13atoms candidates
- 10개 미만의 후보군 생성
- [상세 정보](링크-추가-필요)

### 3. 적절한 Au NP 선택 및 TiO2 위치 결정
- 1번과 2번의 결과를 바탕으로 적절한 Au NP 선택
- TiO2 위에 배치 (위치 결정 문제 존재)
- VASP를 이용한 에너지 계산
- [상세 정보](링크-추가-필요)

### 4. Oxygen Vacancy (Ov) modeling
- 위치 결정 문제 존재
- [상세 정보](링크-추가-필요)

### 5. Bader charge analysis
- 가장 안정한 Ov 후보의 전자 구조 분석
- [상세 정보](링크-추가-필요)

### 6. Density of States analysis of AuTiO2
- [상세 정보](링크-추가-필요)

### 7. Glycerol oxidation to formate
- [상세 정보](링크-추가-필요)

## 진행 기록

- 계산해야할 과제가 총 3개이고, 그 중에서 구체적인 계산은 3, (1-1), {(1, 10 - 3)}인듯..
- 우선 Directory Tree 부터 정리한 다음에 순서대로 계산을 돌리자
- 일단 manually building Au NP까지는 얼추 했다. 이제 ase build로 nanoparticle을 만들 수 있는 지 찾아보자.
- Au NP 결과가 나왔다.
  1) ase build는 당연히 high symmetry 결과만 제공한다. 이에 대칭성이 가장 크고 작은 Ih와 D4h 2개를 vasp으로 최적화 한다.
  2) 손으로 만든 건.. ase gui로 하나 만들자. 8개의 바나나 보트에서 tetrahedral에 가깝게 생성해나가면 될듯? 1개 만들자.
  3) randomly gerenate & EMT geometric optimization 중에서 1개를 골라서 돌려보자
- randomly_generated_ver_1 → 현재까지 가장 안정한 Au NP
- week 8 results에 대한 ppt 제작을 시작했다. DOS 그래프와 결과 해석만 넣으면 된다.
- week 8 results ppt 제작이 끝났다. 오늘은 5월 13일이다.

## 프로젝트 일정

- 시작일: 2025년 4월 17일
- 마감일: 진행 중

## 현재 상태

- 진행 상태: 진행 중
- 태그: 수업