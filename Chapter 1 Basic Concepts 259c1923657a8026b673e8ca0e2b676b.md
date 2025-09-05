# Chapter 1 Basic Concepts

- Jupyter notebook for the chapter:
    
    https://github.com/jaredxfeng/optimization_practices_with_pyomo/blob/main/stochastic-programming-book/chapter1.ipynb
    

# **1.1 Motivation**

Technically, stochastic programs are much more complicated than their deterministic counterparts. Hence from a practical point of view, there must be good reasons to turn to stochastic programs. We start the book by a small example to illustrate this point.

## ***1.1.1 A numerical example***

You own 2 lots of land. Each can be developed at a cost, and then a plant can built on the developed lot at a cost. Each plant will be able to generate revenue of $p$, value unknown now and will be known after you just develop a lot or both lots, delaying plant constructions. The costs to build plants will be increased by 10%, should you delay them. In fact, there are 9 possible decisions including the *options* to delay the building of plants. Here is the cost structure:

|  | developing the land | building the plant | building the plant later |
| --- | --- | --- | --- |
| Lot 1 | 600 | 200 | 220 |
| Lot 2 | 100 | 600 | 660 |
- Exercise: List all 9 possible decisions. They should be mutually exclusive to one another.
    - Solution
        
        Do nothing;
        
        Develop Lot 1 & build a plant now;
        
        Develop Lot 2 & build a plant now;
        
        Develop both lots and build plants now;
        
        Develop Lot 1 & build a plant later;
        
        Develop Lot 2 & build a plant later;
        
        Develop both lots and build plants later;
        
        Develop Lot 1 with plant + Develop Lot 2 with delayed plant;
        
        Develop Lot 2with plant + Develop Lot 1 with delayed plant;
        
        ![image.png](image.png)
        

## ***1.1.2 Scenario analysis***

A common way to solve this kind of problem with uncertainty is scenario analysis (or simulation): construct possible futures and solve the corresponding *deterministic* problem for each future, then we pick the best solution. The key is to *simulate hindsight.*

- Exercise: Given the cost structure in 1.1.1, partition the range of p (assuming nonnegativity) into three intervals, so that each interval corresponds to a unique optimal solution. Since we are simulating hindsight, it is easy to see that delaying the plant constructions is strictly suboptimal. No matter what the value of $p$  is, if you know it, you just optimize which plants to build and build them now, instead of delaying them. Therefore, the 9 possible decisions in 1.1.1 are narrowed down to those without the delay options in this case.
    - Solution
        
        If $p<700$, do nothing; if $700 \le p < 800$, develop Lot 2 and build a plant on it; if $p\ge800$, develop both lots and build a plant on each.
        

We may call the optimal solution given a value $p$ the *scenario solution*.

## *1.1.3 Using the expected value*

Assume for simplicity that $p$ can only take on two possible values, namely 210 and 1250, each with a probability of 0.5. Then, the expected value of $p$ equals 730. Decision 4, then will make an expected profit of 

$$
-700+\frac{1}{2}210+\frac{1}{2}1250=30
$$

This is the optimal *expected value solution*, as we may call it. This is optimal in the sense only within the decisions that do not consider delay options.

## *1.1.4 Maximizing the expected value of the objective*

- Exercise: Evaluate all other decisions using the expected value method. Which one has the best expected performance?
    - Solution
        
        Decision 3 has the best performance: $-100+\frac{1}{2}(-660+1250)=195$. We develop Lot 2 now spending 100, then we wait till we know the revenue $p$, if it is 1250, we then built a plant with an increased cost 660 due to delay, and then we take the 1250 revenue. This future scenario, of course, happens at 50% chance.
        

Out of the 9 possible solutions, we call the one that maximizes the expected value the *stochastic solution.* Upon further investigation, we know that there are 3 solutions with higher expected value than Decision 3 (the expected value solution), and all three have delay options in them. It is important to note that these 3 solutions did not show up as scenario solutions, not because we do not have enough scenarios, but because of the very nature of scenario is deterministic and excludes optionality. 

## *1.1.5 The IQ of hindsight*

In hindsight, that is, after the fact, it will always be such that one of the scenarios happens, and the corresponding scenario solution turns out to be optimal. The problem is, the same scenario solution is not optimal in all scenarios. In fact, most of them are very bad in all but the situation where they are best. The stochastic solution, on the other hand, is normally never optimal after the fact. But at the same time, it is also hardly ever really bad.

In our example, doing nothing and building both plants now can be optimal given the right $p$; the stochastic solution, however, has zero chance of being optimal in hindsight. What is the value of the stochastic solution then?

## *1.1.6 Options*

Flexibility is the value of the stochastic solution. The difference between the expected value of Decision 4 (30) and Decision 3 (195) is the value of an *option*, an option to delay the construction of the plant on Lot 2. If you were asked how much you will be willing to pay to be allowed to delay such construction, the answer is at most $165. 

The option’s value stems from the right to do something more optimal in the future under certain circumstances. So to evaluate an option you need to explicitly model future decisions. This is true in our simple model, but it is equally true in any complex option model.

# 1.2 Preliminaries

- Mathematical programs are *linear,* if the set $X$ (defined by bounds) is convex polyhedral, if the objective and all the constraints are linear;
    - or, *nonlinear,* if at least the objective or one of the constraints is nonlinear, or if $X$ is not a convex polyhedral set. Among nonlinear programs, we have:
        - *convex,* if the feasible set is convex, and the objective is convex
        - *nonconvex,* if either the feasible set is nonconvex, or the objective is nonconvex, or both
- There is an interest in avoiding *nonconvex programs* as much as possible, illustrated by this example below:
    
    $$
    \min_{x\in \mathbb{R}}\varphi(x),\quad \varphi(x):=\frac{1}{4}x^4-5x^3+27x^2-40x
    $$
    
    We know that the global minimum must satisfy two necessary conditions: $\varphi'=0,\ \varphi''>0$. Points satisfying these conditions are the *local optima.* In fact, there are two values of $x$ satisfying these: 27 and 54. Any numerical procedure might end up with just a local minimum, not the global minimum.
    

### Lemma 1.1

*If a problem is a convex program then any local optimum is a global optimum.*

- Proof sketch
    
    Suppose the convex objective function is $g(\cdot)$; 
    Suppose there is a local minimum $\bar{x}$; 
    Furthermore, suppose there is a region in the neighborhood of $\bar{x}$, such that $g(\bar{x})\le g(x)$ is true everywhere in the region (if this is not true, than $\bar{x}$ is by no means a local minimum);
    Choose an arbitrary $y$ in the convex feasible set that is different from $\bar{x}$; to make the proof meaningful, suppose $y$ lives outside of the region.
    Then, the line segment $\overline{\bar{x}y}$ intersects the region in a point $\hat{x}$, such that $\hat{x}$ is coordinately a linear combination of $\bar{x}$ and $y$, and it follows from the convexity of $g(\cdot)$ that $g(\bar{x})\le g(\hat{x}) \le \alpha g(\bar{x})+(1-\alpha) g(y)$, then $g(\bar{x}) \le g(y)$
    

---

- In many situations, it is unreasonable to assume that the parameters, or the objective function, or the constraint functions, (and therefore the feasible set) are deterministic. The uncertainty cannot be wiped out by inserting the mean values during the modeling process (nor ML point predictions). We thus need to broaden the scope, and we will clarify the need to do such a thing.

# 1.3 An Illustrative Example

- Given two raw materials $(x_{raw1},b)$ and their costs, two products and their demands, the production capacity, solve the minimum total costs to match the products demands constraints (≥) and the capacity constraint (≤):

$$
\begin{align*}
\min(2x_{raw1}+3x_{raw2}) \\
\text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\
2x_{raw1}+6x_{raw2} &\ge 180 \\
3x_{raw1}+3x_{raw2} &\ge 162 \\
x_{raw1},x_{raw2} &\ge 0
\end{align*}
$$

- For discussing uncertainties, let us assume that:
    - This model describes the weekly production process of a refinery, from two countries supplying crude oil $(x_{raw1}, b)$, supplying one big company with gasoline (product 1) for its distribution system, and another company with fuel oil (product 2) for heating its power plants;
    - It is known that two of the productivity parameters, i.e. the output of gas from $a$  and the output of fuel from $b$, are random, and only observed during the production process;
    - Also, the demands are random but nonetheless expected by the client companies;
    - The weekly production plan has to be fixed in advance, and cannot change during the week;
- Hence, with further arithmetic and probabilistic assumptions about the uncertain parameters, we update the program into below:
    
    $$
    \begin{align*}
    \min(2x_{raw1}+3x_{raw2}) \\
    \text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\
    (2+\tilde{\eta}_1)x_{raw1}+6x_{raw2} &\ge 180 +\tilde{\zeta}_1 \\
    3x_{raw1}+(3.4-\tilde{\eta}_2)x_{raw2} &\ge 162+\tilde{\zeta}_2 \\
    x_{raw1},x_{raw2} &\ge 0 \\
    \tilde{\zeta}_1 &\sim \mathcal{N}(0, 12) \\
    \tilde{\zeta}_2 &\sim \mathcal{N}(0, 9) \\
    \tilde{\eta}_1 &\sim \mathcal{U}[-0.8,0.8]\\
    \tilde{\eta}_2 &\sim \mathcal{EXP}(\lambda=2.5)\\
    \end{align*}
    $$
    
    For the unbounded random variables, we consider their respective 99% confidence intervals.
    
    Note that this is not a well-defined decision problem, as we have not defined what the “min” means without knowing realized values of the random parameters.
    
    We also can geometrically think of all the randomness: randomness in the right hand side parameters of the constraints correspond to the fact that the facets of the feasible region may have parallel translations. The randomness in the left hand side’s parameters of the constraints result in rotation of the facets. Factoring in both kinds of randomness, it yields a superposition of the two geometrical motions.  
    
- To approach this kind of problem, a first thing to do is to think of a solution that is feasible at all times. A production program like this is called a *fat solution* and reflects total risk aversion of the decision maker… By that, we mean we take the extreme values of the stochastic parameters, so that the corresponding stochastic constraints are the most rigid for the sake of optimizing the objective. In our case, we want to assume that the two demands variables are at their 99.5th percentile, and $\tilde{\eta}_1$ is at its 0.5th percentile, and $\tilde{\eta}_2$ is at its 99.5th percentile. This way, demands are highest as ever, and the productivity (amount of raw gasoline to use to produce a unit of gas and fuel) is lowest as ever, and we would know that we need the most amount of raw gasolines ever (compared to other realizations of the four stochastic parameters) without even solving the program.
    - The solved objective here is 173.34 compared to 126. The added cost represents the *total risk aversion* of the decision maker.
- Another approach is to add penalty costs for the demand constraints that would be violated after the demand parameters’ values are realized. We call them *recourse costs.* It makes sense then to apply the *expected value criterion.* More precisely, we want to find a solution that minimizes the sum of our original production costs (aka. *first-stage costs*) and the expected recourse costs.
    - First, rewrite the four single random variables into a random vector $\tilde{\xi}=(\tilde{\zeta}_1,\tilde{\zeta}_2,\tilde{\eta}_1,\tilde{\eta}_2)^T$
    - We also introduce a *recourse variable* for each of the two stochastic constraints: $y_j(\tilde{\xi}),\ j=1,2$, which measures the corresponding demand shortage. Of course, $y_j(\xi)$ are themselves random.
    - We assume the penalty cost for each shortage (recourse) variable: 7 for product 1, 12 for product 2.
    - We have now, actually, a well-defined *stochastic program* *with recourse*:
    
    $$
    \begin{align*}
    \min\{2x_{raw1}+3x_{raw2}+E_{\tilde{\xi}}[7y_1(\tilde{\xi})+12y_2(\tilde{\xi})]&\} \\
    \text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\
    \alpha(\tilde{\xi})x_{raw1}+6x_{raw2}+y_1(\tilde{\xi}) &\ge h_1(\tilde{\xi}) \\
    3x_{raw1}+\beta(\tilde{\xi})x_{raw2}+y_2(\tilde{\xi}) &\ge h_2(\tilde{\xi})\\
    x_{raw1},x_{raw2},y_1(\tilde{\xi}),y_2(\tilde{\xi}) &\ge 0 \\
    \text{where}\ \alpha(\tilde{\xi})=2+\tilde{\eta_1},\ \beta(\tilde{\xi})=3.4+\tilde{\eta}_2,\ h_1(\tilde{\xi})=180+\tilde{\zeta_1},\ &h_2(\tilde{\xi})=162+\tilde{\zeta_2}
    \end{align*}
    $$
    
    - Generally, it is understood that stochastic constraints have to hold *almost surely* (*a.s.*) (i.e. they are to be satisfied with probability 1).
    - Note that if $\tilde{\xi}$ has a finite discrete distribution $\{(\xi^i,p_i),\ i=1,\cdots,r\}$, then the above program becomes an ordinary linear program with a so-called *dual decomposition structure*:
        
        $$
        \begin{align*}
        \min\gamma(\cdot)=2x_{raw1}+3x_{raw2}+\sum^r_{i=1}p_i[7y_1(\xi^i)+&12y_2(\xi^i)] \\
        \text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\
        \alpha(\xi^i)x_{raw1}+6x_{raw2}+y_1(\xi^i) &\ge h_1(\xi^i)\ \forall i\\
        3x_{raw1}+\beta(\xi^i)x_{raw2}+y_2(\xi^i) &\ge h_2(\xi^i)\ \forall i\\
        x_{raw1},x_{raw2} &\ge0\\y_1(\xi^i),y_2(\xi^i) &\ge 0\ \forall i \\
        \end{align*}
        $$
        
        Depending on the number of realizations of $\tilde{\xi}$, which is $r$, this linear program may become very large, but its particular block structure is amenable to specially designed algorithms. This will be further introduced in Section 1.5 and 1.7.4.
        
    - To further analyze our refinery problem, let us first assume that only the demands, $h_j(\tilde{\xi}),j=1,2$ are random.
        
        Even then, there can be numerical difficulties if solved as a nonlinear program, because of we need to (1) evaluate $E_{\tilde{\xi}}$ with multivariate integration (2) implicitly define $\hat{y_j}(\tilde{\xi})$. These are cumbersome. So instead, we try to approximate the continuous distributions by discrete ones, with these steps:
        
        - Generate large samples $\zeta^\mu_j,\mu=1,2,\cdots,K,\ j=1,2$, restricted to the 99% intervals, sample size $K=10\ 000$;
        - Choose equidistant partitions of the 99% intervals into, say 15 subintervals
        - Calculate for every subinterval the arithmetic mean of sample values fallen into the subinterval, yielding an estimate of the conditional expectation of $\tilde{\zeta_j}$ given the subinterval
        - Calculate for every subinterval the portion (estimated probability $\hat{p}_i$) of samples fallen into the subinterval, compared to the sample size
        - We now have finite discrete distributions approximating the continuous distributions. The stochastic problem is approximated into the dual decomposition structure. Note that we have one discrete distribution for each of $\tilde{\zeta_1},\tilde{\zeta_2}$: $\{(\bar{\zeta}_j^\nu,\hat{p}_{j\nu})\},\ j=1,2,\ \nu=1,\cdots,15$. This gives us 225 subregions in the joint distribution space, and hence 225 blocks in the decomposition problem.
            - However, since $\tilde{\zeta}_1 \perp \tilde{\zeta}_2$, we do not need to enumerate all 225 blocks in the constraints, but 15 blocks for each of the two.
            
            $$
            \begin{align*}
            \min\gamma(\cdot)=2x_{raw1}+3x_{raw2}+E_{\hat{\xi}}(7y_1(\hat{\xi})+12y_2(\hat{\xi})) \\
            \text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\
            2x_{raw1}+6x_{raw2}+y_1(\xi^i) &\ge h_1(\xi^i)\ \forall i\\
            3x_{raw1}+3.4x_{raw2}+y_2(\xi^i) &\ge h_2(\xi^i)\ \forall i\\
            x_{raw1},x_{raw2} &\ge0\\y_1(\xi^i),y_2(\xi^i) &\ge 0\ \forall i \\
            \end{align*}
            $$
            
        - And for now, $\tilde{\xi}=(\tilde{\zeta}_1,\tilde{\zeta}_2)^T$
        . And $\xi^i$ is the sample conditional mean of $(\tilde{\zeta}_1,\tilde{\zeta}_2)^T$ within the $i$th subinterval, which we have calculated after the sampling.
            - For the expected value calculation in the objective, we can utilize the tower rule for calculating the expectation given a joint distribution, and the fact that $\tilde{\zeta_1} \perp \tilde{\zeta_2}$.
            - $h_1(\xi^i), h_2(\xi^i)$ would have realized values given the sample conditional means $\xi^i$, and can be rewritten to $h_1^i,h_2^i$; and $y_1(\xi^i),y_2(\xi^i)$ can be rewritten to $y_1,y_2$.
            - (Incorrect) Now we have a pure linear program with 4 nonnegative real variables and 31 constraints!
                
                $$
                \begin{align*}
                \min\gamma(\cdot)=2x_{raw1}+3x_{raw2}&+\sum^r_{i=1}(7\hat{p}_{1i}y_1+12\hat{p}_{2i}y_2) \\
                \text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\
                2x_{raw1}+6x_{raw2}+y_1 &\ge h_1^i\ \forall i=1,\cdots,15\\
                3x_{raw1}+3.4x_{raw2}+y_2&\ge h_2^i\ \forall i=1,\cdots,15\\
                x_{raw1},x_{raw2} &\ge0\\y_1,y_2 &\ge 0 \\
                \end{align*}
                $$
                
            - Corrected program: 32 variables and 31 constraints. See Jupyter for implementation
                
                $$
                \begin{align*}\min\gamma(\cdot)=2x_{raw1}+3x_{raw2}&+\sum^r_{i=1}(7\hat{p}_{1i}y_{1i}+12\hat{p}_{2i}y_{2i}) \\\text{s.t.}\quad x_{raw1}+x_{raw2} &\le 100 \\2x_{raw1}+6x_{raw2}+y_{1i} &\ge h_{1i}\ \forall i=1,\cdots,15\\3x_{raw1}+3.4x_{raw2}+y_{2i}&\ge h_{2i}\ \forall i=1,\cdots,15\\x_{raw1},x_{raw2} &\ge0\\y_{1i},y_{2i} &\ge 0\ \forall i=1,\cdots,15\\\end{align*}
                $$
                
        - But this discretization approach can cause remarkable errors:
            - Reliability is defined as the probability that all stochastic constraints are satisfied by the original decision variables (excluding the recourse variables).
            - The reliability of the deterministic linear model’s solution with respect to the stochastic demand parameters in the given normal distributions, should be 0.25 (50% chance for gas to have higher demand than produced * 50% chance for fuel…)
            - But the reliability with respect to the discretized joint distribution of the demands is 0.30-0.31 (see Jupyter).
            - We can do better by dividing the 99% intervals in a smarter way
        - There are cases in real life where the recourse penalty could not be quantified, and reliability is more significant. Then we can add that as a constraint, which is a probabilistic constraint. This will be elaborated in a later chapter.
            - Example: $P(2x_{raw1}+6x_{raw2}\ge h_1(\tilde{\xi}),\ 3x_{raw1}+3x_{raw2}\ge h_2(\tilde{\xi}))\ge 0.95$
            - There are appropriate methods to do this without discretizing the normal distributions in $\tilde{\xi}$

# 1.4 Stochastic Programs: General Formulation

To generalize from 1.3, random parameters in a generic program lead to the problem:

$$
\text{"min"}g_0(x,\tilde{\xi}) \\
\text{s.t.}\ g_i(x,\tilde{\xi})\le0,\ i=1,\cdots,m,\\
x\in X\subset \mathbb{R}^n,\\
\tilde{\xi}\in \Xi \subset \mathbb{R}^k
$$

More precisely, there is a family $\mathcal{F}$ (with probability measure $P$) of “events”, i.e. subsets of $\Xi$, such that for any $A\in \mathcal{F}$, $P(A)$ is known and well-defined. Furthermore, we assume $g_i(x,\cdot):\Xi\rightarrow\mathbb{R}\ \forall x,i$ are random variables, and that $P$ is independent of $x$

However, up to now, we have not well-defined $\text{"min"}$, and have not defined what it means by $g_i(x,\tilde{\xi}) \le 0$ without knowing the value of $\tilde{\xi}$. So the stochastic problem is still ill-defined. We can transform the problem into a *deterministic equivalent*, and we have done that in 1.3 in one way, but it can be done by various ways. Before discussing them, let us review some basic concepts in probability theory, and establish our notations and terms from now on.

## *1.4.1 Measures and Integrals*

In $\mathbb{R}^k$ we denote sets of the type

$$
I_{[a,b)}=\{x\in\mathbb{R}^k\ |\ a_i\le x_i < b_i,\ i=1,\cdots,k\}
$$

as (*half-open) intervals.* In geometric terms, $I_{[a,b)}$ can be a proper interval if $k=1$, a rectangle $(k=2)$, or a cube, and so on. To *measure* sets of $\mathbb{R}^k$, we can start by determining the measure of intervals. A “natural” choice of a measure $\mu$ would be the length in $\mathbb{R}^1$, the area in $\mathbb{R}^2$, and the volume in $\mathbb{R}^3$. In general, for $I_{[a,b)}\subset \mathbb{R}^k$, we have

$$
\mu(I_{[a,b)})= \begin{cases}
\prod^k_{i=1}(b_i-a_i)\quad \text{if }a\le b\\
0\quad \text{else}
\end{cases}
$$

For a set $A$ that is the disjoint finite union of intervals, we define its measure $\mu(A)$ as the sum of the measures of those disjoint intervals. 

In order to measure a set $A$  that is not the cases above, we define the following: 

- Any finite collection of pairwise disjoint intervals, **contained in** $A$, forms a *packing $C$ of $A$, $C$*  being the union of those intervals. $\mu(C)$ is well defined.
- Any finite collection of pairwise disjoint intervals, **containing $A$*,*** forms a *covering $D$ of $A$, $D$*  being the union of those intervals. $\mu(D)$ is well defined.
- We start from a naive packing and a naive covering of any **closed bounded** set $A$, and calculate their measures to be the lower and upper bounds of $\mu(A)$
- Then we improve the packing and covering by making them tighter.
- For any closed bounded set $A$, we denote by $\mathcal{C}_A$ the set of all packings of $A$, likewise for $\mathcal{D}_A$. Then we assert that $A$ is *measurable,* if

$$
\sup\{\mu(C)\ |\ C\in\mathcal{C}_A\} = \inf\{\mu()\}
$$

## *1.4.2 Deterministic Equivalents*

# 1.5 Properties of Recourse Problems

# 1.6 Properties of Probabilistic Constraints

# 1.7 Linear Programming

# 1.8 Nonlinear Programming

# 1.9 Bibliographical Notes