# PIPE transform

**Pipes have two typical use cases:**
* transformation: transform input data to the desired form (e.g., from string to integer)
* validation: evaluate input data and if valid, simply pass it through unchanged; otherwise, throw an exception

**Các pipe cơ bản** [Nestjs pipe](https://docs.nestjs.com/pipes)

## Có 3 cách để [Binding pipes](https://docs.nestjs.com/pipes#binding-pipes):

### 1. pipe params
```
@Get(':id')
async findOne(@Param('id', ParseIntPipe) id: number) {
  return this.catsService.findOne(id);
}
```

### 2. pipe controler ( router )
VD: https://docs.nestjs.com/websockets/pipes#binding-pipes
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

# VALIDATE

