# PIPE transform
Dùng để **validate** dữ liệu đầu vào khi client gửi lên trước khi truyền vào **Provider** ( thao tác với DB ) \
**Các pipe cơ bản** [Nestjs pipe](https://docs.nestjs.com/pipes)

## Có 3 cách để set pipe:

### 1. pipe params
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

# PIPE Validate
