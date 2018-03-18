# stack
`#include <stack>
using namespace std;
...
stack<int> s;

int a, b;
s.push(a);
...
while(!s.empty()) s.pop(); //clear the stack
...
b=s.top(); 
s.pop();
`