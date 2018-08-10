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

## 1.4 ListManager 클래스 구현  
![project04](https://github.com/puzzlepcs/TIL/blob/master/Java/img/LibraryProject04.PNG)  
### 1.4.1 Manager클래스 변경
Books객체들을 관리하는 자료 구조를 ArrayList로 변경. 기존의 ArrayManager대신, ListManager 클래스를 사용하여 관리.
[링크](https://github.com/puzzlepcs/JavaStudy/commit/cff9c1e024e40ab11f1cb6705a71caf9941354f0#diff-370f82d39db0ca2d37a39332ce1e29cb)
### 1.4.2 DuplicatedIsbnException
isbn이 중복되는 도서정보가 이미 존재하는 경우에는 도서를 목록에 저장하지 않고 DuplicationIsbnException 예외를 발생.
[링크](https://github.com/puzzlepcs/JavaStudy/commit/52c38210c9d93d01899903aee177c5c04871d3df#diff-370f82d39db0ca2d37a39332ce1e29cb)