This is roughly the process used for sending packets from a Tx ring when using `PACKET_MMAP` on Kernel version 4.4.0;

`packet_sendmsg()`

    `tpacket_snd()`
    
        `tpacket_fill_skb()`

        `// Start of do{} loop`
        `packet_current_frame()`
            `packet_lookup_frame()`
                `__packet_get_status()`
                
        `packet_pick_tx_queue()`
            `__packet_pick_tx_queue()`
        
        `__packet_set_status()`
        
        `packet_direct_xmit()`
            `netdev_start_xmit()`
                `__netdev_start_xmit()`
        
        `packet_increment_head()`

        `// Start of do{} loop`
        `packet_current_frame()`
            `packet_lookup_frame()`
                `__packet_get_status()`
        
        `packet_pick_tx_queue()`
            `__packet_pick_tx_queue()`
        
        `__packet_set_status()`
        
        `packet_direct_xmit()`
            `netdev_start_xmit()`
                `__netdev_start_xmit()`
        
        `packet_increment_head()`

        `// And so on...`

