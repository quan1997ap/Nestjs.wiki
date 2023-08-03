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

## 2. Crud API
```
   nest g resource users --no-spec
   nest g resource employees --no-spec
```