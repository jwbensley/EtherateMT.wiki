Below is a high level view of the call flow executed to send packets from a Tx ring when using `PACKET_MMAP` on Kernel version 4.4.0. A `do` loop runs which `memcpy()`'s each packet in the Tx ring (with `TP_STATUS_SEND_REQUEST`) into an `sk_buff` in Kernel memory. The `sk_buff` is then queued for transmission and the Tx function called. The loop then starts over if there are more packets in the Tx ring waiting to be transmitted (the next item in the ring buffer has status `TP_STATUS_SEND_REQUEST`).

```
packet_sendmsg()

    tpacket_snd()
    
        // Start of do{} loop
        packet_current_frame()
            packet_lookup_frame()
                __packet_get_status()
                
        tpacket_fill_skb()
                
        packet_pick_tx_queue()
            __packet_pick_tx_queue()
        
        __packet_set_status()
        
        packet_direct_xmit()
            netdev_start_xmit()
                __netdev_start_xmit()
        
        packet_increment_head()
        

        // Start of do{} loop
        packet_current_frame()
            packet_lookup_frame()
                __packet_get_status()
                
        tpacket_fill_skb()
        
        packet_pick_tx_queue()
            __packet_pick_tx_queue()
        
        __packet_set_status()
        
        packet_direct_xmit()
            netdev_start_xmit()
                __netdev_start_xmit()
        
        packet_increment_head()

        // And so on...
```

