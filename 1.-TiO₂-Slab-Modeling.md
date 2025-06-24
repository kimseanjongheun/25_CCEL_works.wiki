## 📌 사용한 TiO₂ Polymorph: Rutile

- TiO₂는 총 4가지의 polymorph를 가짐:  
  **Rutile, Anatase, Brookite, TiO₂(B)**
- 이 중 **rutile phase**가 가장 안정함.
- rutile 내에서도 **(101) 면이 가장 stable하고 dominant한 surface**로 알려져 있음.

---

## Slab 모델링 조건

- slab orientation: **(101) plane**
- 층 수: **3 layers**
- 면적: **3 × 3 확장**
- 전체 시스템 원자 수: **162 atoms**

---

## 모델링 이미지

| 구조 이미지 | 설명 |
|-------------|------|
| <img src="https://github.com/user-attachments/assets/0b704292-2680-4b28-8b4f-5712ae05bab8" width="150"/> | TiO₂ 원자 중심 구조 |
| <img src="https://github.com/user-attachments/assets/725b23c6-3181-4649-9b84-58fbcc6d929f" width="150"/> | 3×3 확장, 3 layers slab, atomic info 포함 |
| <img src="https://github.com/user-attachments/assets/84489b62-7959-4bba-ab1c-55fa2140207e" width="150"/> | 최종 slab 구조 |


---

## Slab 방향 정렬

- 초기 구조는 수평 방향으로 생성됨.
- slab 방향을 **수직 방향으로 회전**시키기 위해 `c lattice parameter`를 `-11.xx → 0`으로 조정.
- 해당 조정은 모델링 완료 직후, **최종 작업 단계에서만 수행**해야 함.
  - 이유: edit cell이 비활성화되고 vacuum 설정에 영향을 줄 수 있음.

> 💡 slab 방향을 세우는 방식은 반복적으로 적용될 예정이므로 표준화 필요

---

## VASP 계산 조건

### 1. KPOINTS
- 초기 설정: `3 × 3 × 1`
- 계산이 오래 걸릴 경우: `1 × 1 × 1`로 대체 가능

### 2. INCAR
- (세부 파라미터는 별도 문서 참조)

### 3. 바닥 고정층 (Fixed Layers)
- **하단 2 layers의 Ti 및 해당 O 원자들을 고정(단, fixed atoms should be stoichiometric with the bulk)**
- `ASE` 라이브러리의 `FixAtoms` 함수 사용:
  ```python
  from ase.constraints import FixAtoms
  atoms.set_constraint(FixAtoms(indices=[...]))
