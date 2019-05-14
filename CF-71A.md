```C++
//http://codeforces.com/problemset/problem/71/A
#include <iostream>
//#include <bits/stdc++.h>
#include <string>
#include <fstream>

using namespace std;

int num;
string a[10000];
ifstream fin;
string change(string &arr){
    int n = arr.size()-2;
    arr.erase(arr.begin()+1,arr.end()-1);
    string str = to_string(n);  //to string is a standard for c++ 11
    arr.insert(1,str);
    return arr;
}

int main()
{
    fin.open("test.txt");
    fin >> num;
    for(int i = 0; i < num; i++){
        fin >> a[i];
        if(a[i].size()>10)
            change(a[i]);
        cout << a[i]<<endl;
    }
    return 0;
}
```