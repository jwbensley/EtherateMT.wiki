

```C

    tpacket_rcv()

        // SOF_TIMESTAMPING_SYS_HARDWARE is deprecated, returns SOF_TIMESTAMPING_RAW_HARDWARE
        tpacket_get_timestamp(skb, &ts, po->tp_tstamp)

```