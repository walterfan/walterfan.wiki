# core concepts

## Handler

通常就是一个回调函数，也可以是函数对象， lambda 表达式

## io_service

它是一个输入输出异步服务，也可以理解为一个任务执行服务，类似一个线程池的升级版，它内部的事件循环会不断获取和执行已注册的 handler

## strand

它是一条链，让任务或者 handlers 都在这条链中执行，这样就不必担心这些 handlers 之间存在线程安全的问题，而无需显式地加锁

# Utilities
## work

## mutable_buffer

## signal_set

## signal_set

## BOOST_ASIO_ENABLE_HANDLER_TRACING

## timer
* basic_waitable_timer
  - wait
  - async_wait
  - expires_at
  - expires_from_now

### deadline_timer

### steady_timer
* expires_at
* expires_from_now

### system_timer

### high_resolution_timer

# network utilities
* address
* endpoint
* socket
* acceptor