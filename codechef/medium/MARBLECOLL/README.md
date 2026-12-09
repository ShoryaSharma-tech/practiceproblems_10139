# MARBLECOLL

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

### Marble Collection

Chef wants to collect $N$ marbles: one marble of each type $1, 2, \ldots, N$.

A marble of type $i$ costs $A_i$, and Chef can buy as many marbles of each type as he likes.

Chef can also make trades. In one trade, he gives away any $2$ marbles he owns (they may be of the same type or of different types) and receives $1$ marble of any other type. He can make any number of trades.

Find the minimum total amount Chef has to pay to end up with at least one marble of every type.

### Input Format
- The first line of input will contain a single integer $T$, denoting the number of test cases.
- Each test case consists of two lines of input. The first line of each test case contains a single integer $N$ — the number of types of marbles. The second line contains $N$ space-separated integers $A_1, A_2, \ldots, A_N$ — the cost of a marble of each type.
### Output Format

For each test case, output on a new line the minimum total amount Chef has to pay.

### Constraints
- $1 \leq T \leq 100$
- $2 \leq N \leq 100$
- $1 \leq A_i \leq 100$
### Sample 1:
Input
Output

```
3
3
4 1 5
2
3 5
4
2 3 10 5
```

```
5
8
13
```

### Explanation:

 **Test case $1$:**  Chef buys $5$ marbles of type $2$, for a total of $5$. He keeps one of them, trades two of them for a marble of type $1$, and trades the other two for a marble of type $3$.

 **Test case $2$:**  Trading is never useful here, so Chef buys one marble of each type for $3 + 5 = 8$.

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-09T14:51:14.254Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    if (!(cin >> T)) return 0;

    while (T--) {
        int N;
        cin >> N;
        vector<long long> A(N);
        long long min_cost = LLONG_MAX;
        for (int i = 0; i < N; ++i) {
            cin >> A[i];
            min_cost = min(min_cost, A[i]);
        }

        long long ans = LLONG_MAX;

        // Try each marble type i as the anchor we keep at least 1 of
        for (int i = 0; i < N; ++i) {
            // Collect costs of the other N - 1 types
            vector<long long> others;
            others.reserve(N - 1);
            for (int j = 0; j < N; ++j) {
                if (j != i) others.push_back(A[j]);
            }
            sort(others.begin(), others.end());

            // Prefix sums of 'others' so buying the cheapest k of them takes O(1)
            vector<long long> pref(others.size() + 1, 0);
            for (size_t idx = 0; idx < others.size(); ++idx) {
                pref[idx + 1] = pref[idx] + others[idx];
            }

            // Suppose we get 't' of the other types via trades (0 <= t <= N - 1).
            // Each traded marble requires 2 marbles of cost 'min_cost'.
            // The remaining (N - 1 - t) types are bought directly using the cheapest available.
            for (int t = 0; t <= N - 1; ++t) {
                int direct_count = (N - 1) - t;
                long long trade_cost = 2LL * t * min_cost;
                long long direct_cost = pref[direct_count];
                ans = min(ans, A[i] + trade_cost + direct_cost);
            }
        }

        cout << ans << '\n';
    }

    return 0;
}
```

---

[View on CodeChef](https://www.codechef.com/problems/MARBLECOLL)