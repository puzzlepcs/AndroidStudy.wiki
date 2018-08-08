# 1.Library Project
도서관리를 위한 간단한 프로그램.
## 1.1 절차식 프로그래밍으로 구현
![project01](https://github.com/puzzlepcs/TIL/blob/master/Java/img/LibrarayProject01.PNG)  
main함수를 위한 실행클래스에 데이터를 저장할 배열을 생성하고 기능을 담당하는 함수를 구현함.
[링크](https://github.com/puzzlepcs/JavaStudy/commit/52404c6985a534ad0b0c9eb211ffa44a4b67202b#diff-370f82d39db0ca2d37a39332ce1e29cb)

## 1.2 ArrayManager 클래스 구현
![project02](https://github.com/puzzlepcs/TIL/blob/master/Java/img/LibrarayProject02.PNG)  
ArrayManager라는 클래스를 통해서 배열을 관리.
[링크](https://github.com/puzzlepcs/JavaStudy/commit/ced6c81d41e034073285779a3047de632372c83e#diff-370f82d39db0ca2d37a39332ce1e29cb)

## 1.3 IManager 인터페이스 구현
![project03](https://github.com/puzzlepcs/TIL/blob/master/Java/img/LibraryProject03.PNG)  
매니저가 수행해야 하는 기능을 IManager에 명시함. 이렇게 인터페이스를 구현하면 다른 종류의 매니져 클래스를 구현하여도 main함수를 수정해야 하는 것을 최소화 할 수 있다.
[링크](https://github.com/puzzlepcs/JavaStudy/commit/a28393f3d8460ecf544baed96f8bd9f8370d7de1)