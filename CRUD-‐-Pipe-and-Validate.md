**Pipes have two typical use cases:**
* transformation: transform input data to the desired form (e.g., from string to integer)
* validation: evaluate input data and if valid, simply pass it through unchanged; otherwise, throw an exception


# PIPE - transformation

**Vì sao không dùng middleware thay cho pipe**
* How about creating validation middleware? This could work, but unfortunately it's not possible to create generic middleware which can be used across all contexts across the whole application. This is because middleware is unaware of the execution context, including the handler that will be called and any of its parameters.


**Các pipe cơ bản** [Nestjs pipe](https://docs.nestjs.com/pipes)

## Có 3 cách để [Binding pipes](https://docs.nestjs.com/pipes#binding-pipes):

### 1. pipe params
Dùng từ khóa **ParseIntPipe**

```
@Get(':id')
async findOne(@Param('id', ParseIntPipe) id: number) {
  return this.catsService.findOne(id);
}
```

### 2. pipe controler ( router )
VD: https://docs.nestjs.com/websockets/pipes#binding-pipes \
Dùng từ khóa **@UsePipes(new ValidationPipe())**

```
@UsePipes(new ValidationPipe())
@SubscribeMessage('events')
handleEvent(client: Client, data: unknown): WsResponse<unknown> {
  const event = 'events';
  return { event, data };
}
```


### 3. pipe global

## Custom pipe

```
@Injectable()
export class ValidationPipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) {
    return value;
  }
}


```

# PIPE - validate

