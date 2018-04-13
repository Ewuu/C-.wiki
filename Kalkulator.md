#include <iostream>
#include <cstdlib>


using namespace std;

void rozdzielczosc();
void rozmiar();
int DPI1,DPI2;
int a,b,c,d;
char menu;

int main()
{
    cout << "KALKULATOR ROZDZIELCZOSCI I ROZMIARU OBRAZU"<<endl;
    cout << "Wybierz jedna z trzech opcji:"<<endl;
    cout << "1.Obliczanie rozdzielczosci obrazu (PX)"<< endl;
    cout << "2.Obliczanie rozmiaru obrazu (CM)"<< endl ;
    cout << "3.Wyjscie"<<endl;

for (;;){

    cout << "\n";
    cout << "Wybieram opcje nr: ";
    cin >> menu;
    cout << "\n";


    switch (menu)
    {

    case '1':
        cout << "Podaj szerokosc obrazu w centymentrach: ";
        cin >> a;
        cout << "Podaj wysokosc obrazu w centrymetrach: ";
        cin >> b;
        cout << "Podaj wartosc DPI:";
        cin >> DPI1;
        rozdzielczosc();
        cout << "\n";
        break;

    case '2':
        cout << "Podaj szerokosc obrazu w pikselach: ";
        cin >> c;
        cout << "Podaj wysokosc obrazu w pikselach: ";
        cin >> d;
        cout << "Podaj wartosc DPI: ";
        cin >> DPI2;
        rozmiar();
        cout << "\n";
        break;

    case '3':
        cout << "Aby wyjsc kliknij enter";
        cout << "\n";
        return EXIT_SUCCESS;

    default:
        cout << "Nie ma takiej opcji, wybierz jeszcze raz"<<endl;

    }
    
    
}
}


void rozdzielczosc(){
    int sz1;
    int wys1;
    sz1=(a/2.54)*DPI1;
    wys1= (b/2.54)*DPI1;
    cout << "Szerokosc x wysokosc(px): " << sz1 <<"x"<<wys1<<endl;
}

void rozmiar(){
    int sz2;
    int wys2;
    sz2=(c/DPI2)*2.54;
    wys2=(d/DPI2)*2.54;

    cout << "Szerokosc x wysokosc(cm): " << sz2 << "x" << wys2<<endl;
}
