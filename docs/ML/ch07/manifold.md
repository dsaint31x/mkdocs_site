# Manifold and Manifold Learning

## ML에서 manifold 란,  

* ^^고차원 공간에 내재된 저차원 구조(해당 구조가 선형일 경우 subspace, 비선형일 경우 manifold라 불림)^^ 로 
* 실제 ^^dataset의 data points를 대부분 포함(포함이 아닌 경우라도 해당 subspace근처에 대부분의 data points가 존재)하고 있는 것^^ 을 가리킴.

> manifold는 주로 비선형인 경우를 지칭함: subspace는 linearity를 만족하는 특별한 manifold라고도 볼 수 있음.  
> (위상)수학적으로는 보다 엄격한 정의가 있으나...  
> DL이나 ML을 하는 입장에서는 이 정도면 충분할 듯.

수학적 용어로 정의하면 다음과 같음. 

> A `manifold` is a ***topological space (위상공간)***  
> that ^^locally resembles Euclidean space^^ near each point.
>
> * topological space의 정의는 아래 참고 자료에서 확인할 것.


3D에서의 2D manifold의 예를 그림으로 표현하면 다음과 같음

<figure markdown>
![Manifold](../img/ch07/manifold.png){align=center, width="400"}
<figcaption>3D 공간에 데이터들이 구 표면에 있으나 실제로 `2D에 해당하는 topological space` (=평면)에 속해있는 예로서 이 topology space가 바로 `manifold`임.</figcaption>
</figure>


---

### 참고

**Topology**  
: topology(위상수학)은  
"찢거나(cutting) 붙이지(gluing) 않는  
**연속적 변형(continuous deformation; bending, stretching, shrinking 등)** 을 가해도  
invariant하게 유지(or 보존)되는 공간의 성질(connectedness;연결성, compactness;콤팩트성 등 **topological invariant**;위상적 불변량)과,  
이같은 topological property(위상적 성질) 규정하는 **열린집합 구조(open set structure)** 를 연구하는 분야"다. 

    * 찢거나 붙이는 연산은 제외됨.
    * open set(열린집합) 구조의 가장 대표적인 모델이 open $n$-ball 임.

> 위상수학(topology)은 공간을 찢거나 붙이지 않고 연속적으로 변형해도 유지되는 성질과 그 구조를 다루는 수학 분야.

<figure markdown>
![isotopy의 전형적 예](../img/ch07/Mug_and_Torus_morph.gif){align=center}
<figcaption> `homeomorphic` 이면서 `연속적인 변화` 로 만들어지므로 `isotopic`임</figcaption>  
</figure>

* homeomorphic(위상동형) 이란, 
    * 두 공간의 topology(열린집합 구조) 가 서로 일대일로 대응하여 동일한 형태를 갖는 경우를 말한다.
    * 즉, 토폴로지가 동일한(topologically equivalent) 두 topological space를 가리켜 homeomorphic하다고 한다.
* 보다 구체적으로, topology는 어떤 공간에서 “어떤 집합들을 open set으로 볼지”를 규정하는 규칙이며,
    * 이에 따라 어떤 점을 중심으로 한 neighborhood(이웃)이 어떻게 정의되는지를 결정한다.

> 엄밀하게 애기하면,  
> **`topology`는 어떤 space에서 `open-set이란 어떤 것인지 규정` 하는 방법**   
> **(또는 element로 open set들을 가지고 있는 set을 topology라고 할 수 있음)을 의미** 하며,  
> `topological space`란 **`topology`가 주어져 있는 집합** 을 의미함.  
> 
> * `open-set`은 일반적으로 ^^특정 data point의 neighbors^^ 를 의미 (open-set은 neighbor를 abstraction!)하며  
> * ***neighbor를 정의하는 방법*** 이 topology라고 생각하면 된다.  

**Open set 이란**
: 특정 점의 neighborhood(이웃) 를 추상화한 개념으로 다음을 만족함

    * empty set과 open set의 전체집합도 open set임.  
    * 즉, open set 을 Union시켜도 open set 임.  
    * 유한한 갯수의 open set을 intersection시켜도 open set임.

**N-ball 이란**
: $n$차원의 metric space 또는 Euclidean space에서 N-ball(또는 $n$-ball)은 중심 $x$ 에서 반지름 $r$ 미만(또는 이하)인 점들의 집합을 가리킴.

    * 열린 공(open $n$-ball): $B_r(x) = \{ y \in \mathbb{R}^n : \Vert{}y - x\Vert{} < r \}$
    * 차원별 직관:
        * $n = 1$: 열린 구간 $(x-r, x+r)$
        * $n = 2$: 원판 내부(경계선 제외)$
        * n = 3$: 구 내부(표면 제외)
        * $n \ge 4$: 고차원 초구(hypersphere)의 내부

**Openset 과 N-ball**
: 위상수학에서 점 $x$ 를 중심으로 한 open $n$-ball $B_r(x)$ 가 집합 $U$ 안에 통째로 포함된다면($B_r(x) \subseteq U$), $U$ 를 open set으로 간주함.

보다 자세한 건 다음 ULR을 참고: 
[Topological Space](topological_space.md)

---

**Manifold 의 특징.**

- 일반적으로 **nonlinear structure** 를 가짐.
- **entangled** 로 존재(복잡하게 얽히고 접혀 있는 상태)하므로 이를 **lower dimensionality로 disentangle시켜야 함.**
- 하지만, 특정 data sample 근처의 **좁은 영역 만으로 볼 경우엔 linearity** 를 가짐 (또는 linear하다고 approximation할 수 있음.)


**ML 또는 DL 관점에서의 이해**

- Manifold는 feature extraction의 결과물 (Auto-encoder에서는 encoder의 결과물)이라고 볼 수 있음. 
- Manifold는 일반적으로 raw data space상에서 entangled 상태이므로 이를 disentangled로 바꾸는 transformer를 구하는 것이 바로 classifier 또는 data visualization이 하는 일임.

> A $d$-dimensional manifold is  
> a part of an $n$-dimensional space (where $d \le n$) 
> that ***locally*** resembles a $d$-dimensional hyperplane. 

---

## Manifold Learning

> ***Modeling the `manifold` on which the training instances lie*** ;  
> this is called ***Manifold Learning***.

좀 더 쉽게 말하면,  

* 고차원 데이터가 놓인 저차원 구조를 찾아
* 샘플 간 관계(특히 국소적 이웃 구조)를 최대한 보존하는 저차원 representation을 학습하는 것이
* Manifold Learning이다.
* 단, 기법에 따라 전역 구조 보존 비중은 차이가 남.

Manifold Learning은 **Unsupervised learning에서 매우 큰 부분** 을 차지하며, 

* Dimensional Reduction, 
* Data Visualization, 
* Representative Learning 등에 많이 사용됨.

Manifold Learning은 다음의 두 가설에 의존한다.

1. Manifold Hypothesis
2. Smoothness Hypothesis

* 위의 둘은 엄격하게 말하면 모든 ML의 보편적 prior는 아니나,
* 많은 ML 알고리즘이 의존하는 inductive bias임.
* 특히, 고차원 연속 데이터(이미지·신호 등)의 표현학습·차원축소에서의 기본 가정임
  (정형/이산 데이터나 불연속 경계에서는 성립하지 않을 수 있음).

---

### 1. Manifold Hypothesis

High Dimensional (Raw) Dataset은 하나 이상의 Manifold로 구성되며,  
각 data sample points은 manifold 상에 위치하거나 또는 manifold에 가깝게 위치하고 있다. 
즉, data sample points는 manifold에 집중(concentrate)되어 분포함.

> Real-world data presented in high-dimensional spaces are expected to  
> concentrate in the vicinity of a manifold $M$ of much lower dimensionality $d_M$,  
> embedded in high-dimensional input space $R^d$. 
- Bengio et al. 2013

Data point 대부분이 Manifold 근처에 있다는 애기는 다음을 의미함.

> Probability density of data decreases very rapidly when getting away from the supporting manifold.

Manifold hypothesis 가 성립한다고 가정하면, High dimensional dataset을 compressed (=lower dimensional) meaningful representation (=latent vector, code) 로 바꾸어 표현할 수 있다.

* compressed : lower dimensional
* meaningful : 모든 데이터가 manifold 근처에 존재.
* representation : latent feature vector

---

### 2. Smoothness Hypothesis

Dataset 에서의 data sample은 어떤 요인에 의해서 변화하는데, 해당 sample의 feature를 조금 변화가 이루어질 경우, 데이터의 feature space에서 매끄러운 곡면 (=manifold)상에서 transition이 발생하게 된다. 

> Manifold follows naturally from ***continuous underlying factors*** (~ intrinsic manifold coordinate or features). Such ***continuous factors*** are part of a meaningful representation

![](../img/ch07/manifold_smoothness.png){align=center}

---

## Curse of High Dimensionality를 풀기위한 방법 : Manifold 찾기.

데이터의 space의 dimension 이 증가할 경우, 

* 해당 space의 데이터 밀도를 유지하려면 
* 훨씬 많은 data sample을 요구하는 것을 의미함.

Higher dimensional data 를 그대로 사용하면, 

* 데이터 밀도가 낮아서 
* 실제적인 data의 distribution을 찾는 probability distribution을 찾기 어려우나 
* meaningful manifold를 잘 찾아낸다면, 
* 같은 데이터로도 충분히 probability distribution 을 찾아낼 수 있음.

대부분의 경우, lower dimensional representation이 ML등에서 task를 쉽게 풀 수 있도록 해준다  
(이는 manifold hypothesis에 대한 implicit assumption이라고 불림.).  
***하지만 아닌 경우도 있다.*** 

![](../img/ch07/manifold_learning.png)

* 왼쪽의 swiss roll의 경우, lower dimensional representation이 classification을 보다 쉽게 만든다.
* 하지만 오른쪽의 경우는 오히려 더 어렵게 만들 수도 있음을 보여준다 (이 경우 projection base method가 더 잘 동작). 

> Dimensional Reduction 방법은 크게 projection기반의 algorithm들과 manifold learning기반의 algorithm들로 나뉨.
