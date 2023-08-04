## Concept
Controllers should handle HTTP requests and delegate more complex tasks to providers. 

Providers are plain JavaScript classes that are declared as providers in a [module](https://docs.nestjs.com/modules).

## 1. Init app
https://docs.nestjs.com/cli/overview
```
  npm install -g @nestjs/cli
  nest new my-nest-project
  cd my-nest-project
  npm run start:dev
```

## 2. Setup hot reload
https://docs.nestjs.com/recipes/hot-reload


## 3. Crud API
```
   nest g resource users --no-spec
   nest g resource employees --no-spec
```

=> Chọn **REST API** + **No Generate CRUD entry point**


## 4. Setting dynamic routing

### 4.1 Mặc định routing sẽ lấy theo _employee.controller.ts_

![image](https://github.com/quan1997ap/Nestjs/assets/38683698/a52bfb51-6b6c-449e-817d-8ae2be183bcb)

Khi import module vào **app.module.ts** thì sẽ có router **/employee**

![image](https://github.com/quan1997ap/Nestjs/assets/38683698/5c92866a-b15f-4cf1-a4ea-e2e110662caf)


### 4.2 Dynamic router

- File **app.module.ts**

![image](https://github.com/quan1997ap/Nestjs/assets/38683698/e1cfd26f-eb2d-4503-9ff0-ca502f2f88fe)


- File **employee.controller.ts**

![image](https://github.com/quan1997ap/Nestjs/assets/38683698/d26e307e-f7f7-4159-aaf7-42c5986fe229)


