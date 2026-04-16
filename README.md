# pz-11<img width="980" height="338" alt="image" src="https://github.com/user-attachments/assets/fcedfa34-839b-42b7-b9ec-87e6c12fb610" />
# КОД 1
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int i = 1;
    while (i <= n) {
        cout << i << ' ';
        i++;
    }

    return 0;
}
# КОД 2
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int sum = 0;
    int i = 1;
    while (i <= n)
    {
        sum = sum + i;
        i++;
    }
    cout << sum;

    return 0;
}
# КОД 3
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    // Ваш код:
int num, sum = 0;
cin >> num;
while (num != 0) {
    sum += num;
    cin >> num;
}
    cout << sum;
    return 0;
}
# КОД 4
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");
    int n;
    cin >> n;

    // Ваш код:
    int i = 2;
    while (i <= n) 
    {
        cout << i << " ";
        i += 2;
    }

    return 0;
}
# КОД 5
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int i = 1;
    int F = 1;
    while (i <= n) 
    {
        F = F * i;
        i++;
    }
    cout << F;
    return 0;
}
# КОД 6
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int c = 0;
    while (true)
    {
        if (n % 10 != 0) {
            n = n / 10;
            c += 1;
        }
        else
            break;
    }
    cout << c;

    return 0;
}
# КОД 7
#include <iostream>
#include <cmath>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int n; cin >> n;
    
    bool simp = false;
    float a = sqrt(n);

    // Ваш код:
    
    if (n <= 3) simp =  true;
    else 
    {
        int i = 2;
        while (i <= a) 
        {
            if (n % i == 0) { simp = false; break; }
            else { simp = true ; }
            //a % b == 0
            i++;
        }
    }
    
    if (n == 1) simp = false; 
    
    if (simp == true) { cout << "Простое"; }
    else if (simp == false) { cout << "Не простое"; }

    return 0;
}
# КОД 8
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
  
    int i = 1;
    
    while (i <= n) {
        int j = 1;
        int c = i;
        while (j <= n) {
            cout << c << ' ';
            c = c + i;
            j++;
        }
        cout << endl;
        i++;
    }

    return 0;
}
