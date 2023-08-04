# PIPE transform
Dùng để **validate** dữ liệu đầu vào khi client gửi lên trước khi truyền vào **Provider** ( thao tác với DB )

## 1. pipe params
## 2. pipe controler ( roouter )
VD: https://docs.nestjs.com/websockets/pipes#binding-pipes
```
@UsePipes(new ValidationPipe())
@SubscribeMessage('events')
handleEvent(client: Client, data: unknown): WsResponse<unknown> {
  const event = 'events';
  return { event, data };
}
```
## 3. pipe global

# PIPE Validate
