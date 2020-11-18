# Clustering Algorithm

1. **K-Means Clustering (성민)(승언) 중심 기반**
    - 중심 기반 클러스터링
    - 가장 대중화 되어있는 알고리즘
    - 위의 이유로 자료를 찾기 쉽다
    - 중심값을 어떻게 정할지 고려
    - k를 몇개로 설정해야하는지가 중요
    - O(k*N)

2. **Mean-Shift Clustering (성주) (동건) 밀도기반** 
    - 밀도 기반의 Clustering
    - 주변 밀도가 가장 높은 곳으로 이동
    - 밀도의 꼭대기에 다다르면 끝
    - h (bandwidth - 대역폭)를 어떻게 설정해야 하는지 중요
    - k-means랑 섞어서 쓰면 괜찮을 것 같다는 생각
    - O(N<sup>2</sup>) -> K-means와 혼합 시 O(k*N) 으로 최적화 가능

3. **Density-Based Spatial Clustering of 1Applications with Noise (DBSCAN) (성민) (승언) 밀도 기반**
    - 각 포인트를 중심으로 최소
    - minPts와 반지름 값을 몇으로 정하는지가 중요
    - 입실론 값의 설정이 필요
    - O(N<sup>2</sup>)
    - 예외 상황에서의 문제가 있다
    - 별로 잘 작동하지 않음 ! 

4. **Expectation–Maximization (EM) Clustering using Gaussian Mixture Models (GMM) (동건) (은정)**
    - 분포? 확률?을 통해서 구한다???
    - 너무 어렵다... ㅁ_ㅁ +_+ ㅇㅅㅇ -__-
    - [링크](https://www.mathworks.com/help/stats/clustering-using-gaussian-mixture-models.html)

5. **Agglomerative Hierarchical Clustering (승언) (성주) 밀도 기반** 
    - O(n<sup>3</sup>)

6. **구글 / 애플 클러스터링 (성민) (은정) (성주)**
    - [quadTree](https://agostini.tech/2017/03/13/map-clustering-with-quadtrees-using-googlemaps/)
7. **공간 분할 알고리즘 (QuadTree 사용) (은정) (동건)**
    - K가 4인 그런 느낌이랄까..?
    - K가 4인 K-means?
    - 끝이 1일 때 까지 tree로 계속 저장
    - O(N<sup>2</sup>)

중심 기반 / 밀도 기반 

고 - quadTree - 중심 ( 완전 확대 ) 은정, 성민  
중 - mean-shift + k-means (중+밀) 승언, 동건, 성주  
저 - k-means ( 거의 한반도 ) - 중심  

