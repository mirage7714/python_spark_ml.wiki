# 決策樹中使用的名詞
以下是決策樹中會使用到的名詞:
1. Unbiased Splits
2. Split Type: 建立分支的方式，univariate splits是指一次只能針對一個變數去建立分枝，linear splits是利用一個線性方程式，將數值型的變數進行組合
3. Branches/Split: 一次可長出的分支數，使用Entropy的決策樹可以長兩個以上的分支，而Gini Index一次只會長兩個分支
4. Interaction Tests: 檢定變數間的關係，看變數間是否會因為一個變數改變而影響其他變數
5. Pruning: 為了使決策樹不會因為過度生長枝葉而overfitting，適度修剪一些長出來的分支可以減少overfitting發生的機會
6. User-specified Costs: 使用者自訂的成本函數
7. User-specified Priors: 使用者自訂的變數優先度，可以指定那些變數有較高的優先度，模型會優先以這些變數建立分枝
8. Variable Ranking: 變數重要性，針對每個變數對預測能力的影響進行排序
9. Node Models
10. Bagging & Ensembles: Bagging是用多個sub-datasets去建立多個模型，再使用這些模型組合出一個大模型。Ensembles是用多棵決策樹進行共同決策，由於採用多棵決策樹的共同決策，較不容易有overfitting的情況
11. Missing Values: 針對資料中有缺失的數值，各種決策樹演算法有不同的方式可以處理。
## 其他名詞
1. Probability weights
2. Surrogate splits
3. Missing value branch
4. Missing value imputation
5. Missing value category