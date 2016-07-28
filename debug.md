```
$ sudo codesign -s gdb-cert /usr/local/bin/gdb

λ ~/.julia/v0.5/IJulia/test heartbeat_segfault_inline_no● sudo gdb --args /Users/wookyoung/head/julia/usr/bin/julia-debug heartbeat.jl
GNU gdb (GDB) 7.11
```


heartbeat.jl
```
using ZMQ
function heartbeat_thread(sock::Ptr{Void})
           ccall((:zmq_device,ZMQ.zmq), Cint, (Cint, Ptr{Void}, Ptr{Void}),
                 ZMQ.QUEUE, sock, sock)
           nothing
end

function start_heartbeat(sock)
           ccall(:uv_thread_create, Cint, (Ptr{Int}, Ptr{Void}, Ptr{Void}),
                 threadid, heartbeat_c, sock.data)
end

const ctx = Context()
const heartbeat_c = cfunction(heartbeat_thread, Void, (Ptr{Void},))
const threadid = Array(Int, 128)
const heartbeat = Socket(ctx, ROUTER)

start_heartbeat(heartbeat)
```