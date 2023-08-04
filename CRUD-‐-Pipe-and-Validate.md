# PIPE transform

**Pipes have two typical use cases:**
* transformation: transform input data to the desired form (e.g., from string to integer)
* validation: evaluate input data and if valid, simply pass it through unchanged; otherwise, throw an exception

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
