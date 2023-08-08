# 1. Chia phần xử lý 
  * Tách các phần xử lý logic qua service
  * Controller chỉ khai báo các API endpoint


# 2. Dependency Injection
## Vì sao phải dùng Dependency?
**Các Class có thể phụ thuộc vào nhau** \
**Vd** như class ClassA  phụ thuộc vào ClassB. KHi khởi tạo ClassA cần truyền vào instance của ClassB. \
Càng nhiều phụ thuộc thì càng khó kiểm soát. Mỗi lần muốn sử dụng thì phải khởi tạo 1 instance + các instance đi kèm nó. \
Dẫn tới việc kiểm soát các instance này rất khó. 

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
   *  **Injector**: Class quản lý các _containers.
         -  Khởi tạo **Injector** chúng ta **Provider**  các Class. 
            **Injector** sẽ nhận vào các Class và khởi tạo các instances ( quản lý instances đã khởi tạo )
         -  Trong class **Injector** cung cấp phương thức **get** đế lấy Instance tương ứng.
         -  Injector sẽ có **scope** tương ứng \
                + Injector Global \
                + Injector Module 
   *  Khi cần lấy 1 instance =>  Lấy thông qua method get của Injector.


**VD:** Run code at https://www.typescriptlang.org/play

```
    class UserService {
      hello() : void{
          console.log( 'Hello I am UserService' )
      }
    }

    class UserRepostory {
      test() : void{
          console.log( 'Hello I am UserRepostory' )
      }
    }
    class Injector {
      private _container = new Map();;
      constructor( private _provider: any[] = [] ){
          this._provider.forEach( (service : any) => this._container.set( service, new service() ) )
      }

      get( serviceKey: any ) {
          const serviceInstance = this._container.get(serviceKey);
          if( !serviceInstance ){
              throw Error("No provider not found")
          }
          return serviceInstance;
      }
    }


    const inject = new Injector( [UserService, UserRepostory] );
    const userService = inject.get(UserService);
    const repo = inject.get(UserRepostory)
    userService.hello()
    repo.test()
```

