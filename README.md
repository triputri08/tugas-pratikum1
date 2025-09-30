
#include <iostream>
using namespace std;


void operasiMatematika(int *x, int y, long long *z) {
    *x = 0;   
    *z = 1;   

    for (int n = 1; n <= y; n++) {
        *x += (n * n);        
        *z *= (2 * n - 1);    
    }
}

int main() {
    int x;
    long long z;
    int y;

    cout << "Masukkan nilai y: ";
    cin >> y;

    operasiMatematika(&x, y, &z);

    cout << "Hasil penjumlahan kuadrat (Σn^2) = " << x << endl;
    cout << "Hasil perkalian bilangan ganjil (∏(2n-1)) = " << z << endl;

    return 0;
}
