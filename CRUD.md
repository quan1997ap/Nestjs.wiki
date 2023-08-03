## 1. Crud API
```
   nest g resource users --no-spe
```
## 2. Concept
Controllers should handle HTTP requests and delegate more complex tasks to providers. 

Providers are plain JavaScript classes that are declared as providers in a [module](https://docs.nestjs.com/modules).