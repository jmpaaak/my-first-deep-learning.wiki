#### 기본적인 ML 용어와 개념
* 지도학습의 종류
	- 시험점수 예측은 범위가 넓기에 regression
	- 합격/불합격을 예측하는 것은 binary classification
	- A,B,C,E,F 학점 예측은 multi-label classification

#### 텐서플로 기본
* 발전 속도가 최근 무엇보다 빠르다.
* Data Flow Graph
	- 텐서들의 플로우
	- 엣지는 다차원 데이터 배열들로 텐서를 의미
	- 노드는 수학적인 연산을 의미 (tf.constant, tf.placeholder 포함)
		* feed_dict 가 placeholder 에 실제값 전달
			> sess.run(op, feed_dic={x: x_data})
* Tensor Ranks
	- scalar 부터 랭크 0.. Vector의 경우 1, Matrix 의 경우 2
* Tensor Shapes
	- 2행 3열 `[[1,1],[1,1].[1,1]]` 의 경우 [3, 2) 쉐잎
* data types
	- DT_FLOAT : 32bits floating point.
#### Linear Regression
* Cost(=Loss) function 값을 통해 최적의 Hypothesis 를 찾는다
* (H(x) - y)^2 를 Cost function 으로 사용해야 부호에 상관없이 평가
* 이 값을 최소로 하는 W(weight), b(bias) 를 구해야함
* tf.Variable : 자체적으로 변경하는 텐서 변수라고 이해하자
	- 반드시 사용전에 세션 인자로하여 tf.global_variables_initializer() 수행 필수
* tf.reduce_mean : 전부 합쳐서 갯수로 나누는 평균 연산
* Gradient descent algo.
	- 최소화 문제를 위해 자주 사용되는 경사 하강 형태
	- 
 
