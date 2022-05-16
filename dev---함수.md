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
  
##### search
```c
void search(Review* review[], int count)
```  
검색할 사용자 이름을 받고 `review` 중에서 일치하는 항목을 출력한다  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_search.png)  
 
##### read_r
```c
void read_recommend(Review* review[], int count)
```  
`review` 중 recommend 값이 1인 항목을 출력한다  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_read_recommend.png)  
 
##### read_nr
```c
void read_notrecommend(Review* review[], int count)
```  
`review` 중 recommend 값이 0인 항목을 출력한다  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_read_notrecommend.png)  
  
##### read_rating
```c
void read_conditional(Review* review[], int count)
```
최소 별점 값을 입력받고  
`review` 중 rating값이 그 이상인 모든 항목을 출력한다  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_read_rating.png)  
  
#### save
```c
void save(Review* review[], int count)
```
`review` 중 값이 NULL이 아닌 모든 항목을 data.txt로 저장한다  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_save.png)  
  
##### load
```c
void load(Review* review[], int count)
```
`review` 가 하나라도 존재하면 덮어쓸지 묻고  
확인 메시지 후에 data.txt 파일에 있는 내용을 불러온다  
  
![img](https://github.com/2022SCYM/TeamProject2022OSS/blob/main/screenshots/wiki_load.png)  
  