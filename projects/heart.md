[← Project LIST](https://github.com/zelda0282-glitch#project-8)

## 08　심장병 예측 · 모델 비교와 SHAP 해석

**머신러닝 심화 8일차　·　개인 실습　·　2026.08.26**  
Python　／　Google Colab　／　scikit-learn　／　Optuna　／　SHAP

**실습 기록**　[실행 결과와 수정 코드 보기](https://github.com/zelda0282-glitch/zelda0282-glitch/blob/main/projects/heart-shap.ipynb)　·　[↓ 실행 결과 포함 IPYNB 다운로드](https://github.com/zelda0282-glitch/zelda0282-glitch/releases/download/portfolio-files-v1/heart-shap.ipynb)

### 한 사람의 예측을 설명하려면 어느 값을 써야 할까?

수업에서 제공한 노트북에서 Colab 파일 업로드를 활성화하고 심장병 예측 실습을 진행했습니다. 1,025건을 학습용 820건과 평가용 205건으로 나누고, 앙상블 모델 5종을 기본 설정과 GridSearch, Optuna로 비교했습니다.

**직접 수정한 부분**　SHAP이 반환한 배열의 크기는 (205, 13, 2)였습니다. 한 사례를 골라도 변수 13개마다 두 클래스의 기여도가 남았습니다. Waterfall과 Force 그래프에서 심장병이 있는 클래스의 기여도와 기준값을 함께 선택하도록 코드를 수정하고, 세 사례에서 두 그래프를 확인했습니다.

### 모델 비교　왼쪽은 정확도, 오른쪽은 ROC-AUC입니다.

파란색은 기본 설정, 주황색은 GridSearch, 초록색은 Optuna입니다.

![앙상블 모델 5종의 기본 설정, GridSearch, Optuna별 정확도와 ROC-AUC](../assets/heart-comparison.png)

**결과와 해석**　Optuna로 조정한 모델 중 Random Forest의 ROC-AUC가 0.9558로 가장 높았습니다. 정확도는 89.27%로 기본 설정의 90.24%보다 낮았습니다. 두 지표가 서로 다른 판단을 줄 수 있어 모델 선택 기준을 구분했습니다. 수치는 수업용 데이터의 한 번의 분할에서 얻은 결과이며 외부 검증은 진행하지 않았습니다.

### 같은 사례를 두 가지 그래프로 읽기

**Waterfall · 변수별 기여도**　두 번째 사례에서 기준값 0.551에 변수 13개의 기여도를 더하면 모델 출력은 0.859가 됩니다. 출력을 가장 크게 높인 변수는 ca(+0.094)와 thal(+0.089)이었습니다.

![사례 2의 양성 클래스 SHAP Waterfall 그래프](../assets/heart-waterfall.png)

**Force · 기여 방향 비교**　분홍색은 출력을 높이고 파란색은 낮춥니다. sex와 cp는 ca와 thal의 효과를 일부 상쇄했습니다. 그래프의 0.86은 위의 0.859를 반올림한 값입니다.

![사례 2의 양성 클래스 SHAP Force 그래프](../assets/heart-force.png)

<sub>개인 실습 당시 저장한 SHAP 값으로 다시 그렸습니다. 개별 입력값은 생략했습니다. 모델 출력을 임상적으로 검증된 발병 확률로 해석할 수는 없습니다.</sub>

---

[← Project LIST](https://github.com/zelda0282-glitch#project-8)
