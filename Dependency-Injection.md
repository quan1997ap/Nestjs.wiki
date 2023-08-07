# 1. Chia phần xử lý 
  * Tách các phần xử lý logic qua service
  * Controller chỉ khai báo các API endpoint


# 2. Chia phần xử lý 

Các Class có thể phụ thuộc vào nhau \
Vd như class ClassA  phụ thuộc vào ClassB. KHi khởi tạo ClassA cần truyền vào instance của ClassB. \
Càng nhiều phụ thuộc thì càng khó kiểm soát. Mỗi lần muốn sử dụng thì phải khởi tạo 1 instance + các instance đi kèm nó. \
Dẫn tới việc kiểm soát các instance này rất khó. \
```
class ClassA {
  b: ClassB
  construtor( _b: ClassB ){
     this b = _b;
  }
}

class  ClassB {
   hello(){
      console.log('b') 
   }
} 

const b = new ClassB();
const a = new ClassA(b)
```


##  Dependency Injection Patterm
###  Concept
   *  **Container**: Chứa tất cả các thành phần phụ thuộc. Khi cần dùng thì lấy từ container


