# TRAFFICLIGHT

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

### Traffic Light

A traffic light works in a cycle: it is green for $G$ seconds, and then red for $R$ seconds. After that, it turns green again, and the cycle repeats forever.

The light turned green at time $0$ seconds.

You arrive at the traffic light at time $T$ seconds. Find the colour of the light when you arrive.

 **Note:**  At the exact moment the light changes colour, it already shows the new colour.

### Input Format
- The first and only line of input will contain three space-separated integers $G$, $R$, and $T$ — the number of seconds the light stays green, the number of seconds it stays red, and the time at which you arrive.
### Output Format

Output `GREEN` if the light is green when you arrive, and `RED` otherwise.

You may print each character of the string in uppercase or lowercase (for example, the strings `GREEN`, `green`, `Green`, and `gReEn` will all be treated as identical).

### Constraints
- $1 \leq G, R, T \leq 100$
### Sample 1:
Input
Output

```
5 3 5
```

```
RED
```

### Explanation:

The light is green from time $0$ until time $5$, when it turns red. You arrive at exactly time $5$, so the light is red.

### Sample 2:
Input
Output

```
3 4 9
```

```
GREEN
```

### Explanation:

The light is green from time $0$ until time $3$, red from time $3$ until time $7$, and green again from time $7$ until time $10$. You arrive at time $9$, so the light is green.

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-09T14:48:51.615Z  

```c_cpp
#include <iostream>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    long long g, r, t;
    if (cin >> g >> r >> t) {
        long long cycle = g + r;
        long long rem = t % cycle;
        if (rem < g) {
            cout << "GREEN\n";
        } else {
            cout << "RED\n";
        }
    }

    return 0;
}
```

---

[View on CodeChef](https://www.codechef.com/problems/TRAFFICLIGHT)