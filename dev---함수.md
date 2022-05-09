##### write
```c
void write(Review** review)
```  
해당 포인터에 새로운 리뷰 구조체의 포인터를 할당  
`review` 새로운 review를 넣을 Review 구조체 포인터의 포인터  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_testwrite.png)  
  
##### read
```c
void read(Review* review)
```  
해당 리뷰를 출력  
해당 리뷰가 존재하지 않을경우 (`review`의 값이 `NULL`일 경우)에는 데이터 없음을 출력  
`review` 출력할 Review 구조체의 포인터
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_testread.png)  
  
##### edit
```c
void edit(Review** review)
```  
리뷰 수정메뉴 출력 및 수정  
`review` 내용을 수정할 Review 구조체 포인터의 포인터  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_testedit.png)  
  
##### del
```c
void del(Review** review)
```
삭제 컨펌 메시지 및 해당 리뷰 삭제  
주어진 포인터에 NULL값을 할당한다  
`review` 삭제할 Review 구조체 포인터의 포인터
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_testdel.png)  