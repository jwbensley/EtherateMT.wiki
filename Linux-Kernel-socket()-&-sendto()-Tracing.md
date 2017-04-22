Definitions:

```
libc socket syscall:
https://sourceware.org/git/?p=glibc.git;a=blob;f=sysdeps/unix/sysv/linux/x86_64/syscalls.list;h=889193ba7653e097037ea3ec75a07a1cbd3ffa70;hb=HEAD

Linux/include/linux/net.h
struct socket

Linux/include/linux/net.h
struct proto_ops ops

Linux/net/ipv4/af_inet.h
struct proto_ops inet_sockraw_ops

Linux/net/ipv4/af_inet.h
struct inet_protosw inetsw_array

Linux/net/ipv4/af_inet.h
struct proto raw_prot

Linux/net/can/raw.c
raw_sendmsg()

Linux/net/packet/af_packet.h
static const struct proto_ops packet_ops = {
	.family =	PF_PACKET,
	.owner =	THIS_MODULE,
	.release =	packet_release,
	.bind =		packet_bind,
	.connect =	sock_no_connect,
	.socketpair =	sock_no_socketpair,
	.accept =	sock_no_accept,
	.getname =	packet_getname,
	.poll =		packet_poll,
	.ioctl =	packet_ioctl,
	.listen =	sock_no_listen,
	.shutdown =	sock_no_shutdown,
	.setsockopt =	packet_setsockopt,
	.getsockopt =	packet_getsockopt,
	.sendmsg =	packet_sendmsg,
	.recvmsg =	packet_recvmsg,
	.mmap =		packet_mmap,
	.sendpage =	sock_no_sendpage,
};
```

EtherateMT calls `socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL))` so `Linux/net/packet/af_packet.c` is used, the `struct proto_ops` from above is used to define the socket virtual functions referencing the functions in `af_packet.c` so that fanout groups and TR/RX rings can be used:

`socket()` Calls:
```

Linux/net/socket.h
sock_create() > __sock_create()

    Linux/net/socket.h
    > __sock_create() > sock_alloc()

        Linux/net/socket.h
        > sock_alloc()
        < sock_alloc()
```

`sendto()` Calls:
```
Linux/net/socket.c
sendto() > sock_sendmsg()

    Linux/net/socket.c
    sock_sendmsg() >  security_socket_sendmsg()		

        Linux/security/security.c
        security_socket_sendmsg() > call_int_hook()

            Linux/security/security.c
            call_int_hook() > return

        Linux/security/security.c
        security_socket_sendmsg() > return

    Linux/net/source.c
    sock_sendmsg() > sock_sendmsg_nosec()

        Linux/net/source.c
        sock_sendmsg_nosec() > sock->ops->sendmsg() > inet_sendmsg()

            // If using IPv4 for example
            Linux/net/ipv4/af_inet.h
            inet_sendmsg() >  sock_rps_record_flow()

                Linux/net/sock.h
                sock_rps_record_flow()

            // If using raw sockets like the original Etherate, transmission processing would start here...
            Linux/net/can/raw.c
            raw_sendmsg()

            /* Instead we are using AF_PACKET (which ultimately means PF_PACKET but it forces the Kernel to use
               af_packet.c) so this is there the process for packet forwarding forks off from the normal Kernel
               assisted IPV4/6/UDP/TCP protocols:
            */
            Linux/net/packet/af_packet.c
            packet_sendmsg() > tpacket_snd()

               Linux/net/packet/af_packet.c
               tpacket_snd()
```