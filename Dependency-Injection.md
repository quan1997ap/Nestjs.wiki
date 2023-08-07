# 1. Chia phần xử lý 
  * Tách các phần xử lý logic qua service
  * Controller chỉ khai báo các API endpoint


# 2. Dependency Injection
## Vì sao phải dùng Dependency?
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


vd: https://www.typescriptlang.org/play?ssl=32&ssc=12&pln=1&pc=1#code/MYGwhgzhAECqEFMBOBlZA3AlsB0DeAUNMdABYIggD2AFAJTQBc06VmAJoSd9MFQHYQqIBADpqAcxrQA5AAkK1aAEloYALZxEqDNgQzodIiQC+BMwVCQY8ZACUEAByoQALlSQBPfMeKuEbvRMLGycvjx8gsJiktLyilQqapq2SA7Obh6eBkbcZmZWUCr8AFYIwO5IPtyOSJjoYP7QAPqRrmCY-MjQALzQXQDu0ACyYI70ANwT4ZFuSACuFR7StfWNuM21VFjsyMxg-J4A2gC6vdCnhlw8fqSYEKKbSNscyKIAZh4AomDApNI0bRYHDBA6eBg9AB80FcdwerQE7U6b0QrmkQL0ABp+gghhicEEGLlTARwhIEGjoPiEABpBCefaHQzVG68ARuKm6HDKQTtfggvqw+6PNodLpIUTktHUung6as6CYd7SACE1J5bgOILo1wVt2eQy+SGeSBoACIAHKJLY7br8KiuaCfeb8dhm4k3MwKpAU+ZIficpDAhAavk4eUkiyWdmOzplCrnQbFeOVaRHVJoINYrT2JwuSqeM50aazR3zbSZ4PnOPlVySik0DNchDF6O86A+5zV0q1+to1LpfNZIzl5CVvSiciUWhGTtUUT+QJ0IA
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

