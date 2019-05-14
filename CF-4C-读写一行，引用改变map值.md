本次主要学习到了使用引用&来改变map中的值，如何用c语言读取一行gets，读取文件，消除一行，消除行尾的\n
```C++
//#include <iostream>
//#include <fstream>
//#include <string>
//#include <unordered_map>
//
//using namespace std;
//
//ifstream fin;
//int num;
//unordered_map <string,int> stor;
//string temp;
//
//int main()
//{
//    fin.open("test.txt");
//    if(!fin)cout<<"warning: no such file";
//    fin>>num;
//    for(int i=0;i<num;i++){
//        fin>>temp;
//        if (stor.find(temp)==stor.end()){
//     //       stor.insert({temp,0});
//            stor[temp];
//            cout<<"OK"<<endl;
//
//        }
//        else{
//            stor[temp]++;
//            cout<<temp<<stor[temp]<<endl;
//
//        }
//    }
//
//    return 0;
//}


//there will be extra \n when using file as input, use a[strlen(a)-1]=0;to cut \n
//https://blog.csdn.net/baidu_36649389/article/details/77370475
#include <iostream>
#include <vector>
#include <string>
#include <map>
#include <set>
#include <queue>
#include <deque>
#include <stack>
#include <algorithm>
#include <limits>
#include <functional>
#include <iterator>
#include <sstream>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <cmath>
#include <complex>
using namespace std;
#define MAX_LINE 100

int main() {
    map<string, int> z;
    char buf[MAX_LINE];
    int N;

    FILE *fp = NULL;
    fp = fopen("test.txt","r");

    fscanf(fp,"%d", &N);
    fgets(buf,MAX_LINE,fp);  //to cut the first line 
    for (int i = 0; i < N; ++i) {
        fgets(buf,MAX_LINE,fp);
        buf[strlen(buf)-1]=0;  //cut \n for each line
        int &r = z[buf]; //why &here？
        if (r == 0)
            puts("OK");
        else
            printf("%s%d\n", buf, r);
        ++r;
    }
    return 0;
}
// to get a num in a map ,we must get the addr &to modify it. or you won't modify it
//#include <iostream>
//#include <vector>
//#include <string>
//#include <map>
//#include <set>
//#include <queue>
//#include <deque>
//#include <stack>
//#include <algorithm>
//#include <limits>
//#include <functional>
//#include <iterator>
//#include <sstream>
//#include <cstdio>
//#include <cstdlib>
//#include <cstring>
//#include <cmath>
//#include <complex>
//using namespace std;
//
//int main() {
//    map<string, int> z;
//    char buf[100];
//    int N;
//    scanf("%d", &N);
//    gets(buf);
//    for (int i = 0; i < N; ++i) {
//        gets(buf);
//        int &r = z[buf];//why &here？ without & ++r is useless
//        int s = z[buf];// s is an assignment not z[buf]
//        printf("r%d s%d z[buf]%d\n",r,s,z[buf]);
//        if (r == 0)
//            puts("OK");
//        else
//            printf("%s%d\n", buf, r);
//        ++r; //only &r can change the z[buf]
//        s;
//        printf("after ++r operation\nr%d s%d z[buf]%d\n",r,s,z[buf]);
//
//    }
//    return 0;
//}
```