EtherateMT uses a ring buffer in `PACKET_MMAP` mode to send and receive packets. For Tx, one can tune the size of the ring buffer, how many frames will be stored in it, how many are sent in each “burst”. For Rx similar options also exist. Fiddle with these options and the frame size option to test the performance of different frame sizes and buffer sizes (page aligning buffers and frames for example can improve performance). See the CLI help option (`-h`) to see all available options.

Note, the following are conditions that are checked in when using `PACKET_MMAP` mode:
* The ring block size (`tp_block_size`) must be a multiple of `PAGE_SIZE`
* The ring block size (`tp_block_size`) should be chosen to be a power of two or there will be a waste of memory.
* The frame size (`tp_frame_size`) must be greater than `TPACKET_HDRLEN`
* The frame size (`tp_frame_size`) must be a multiple of `TPACKET_ALIGNMENT`
* The frame number (`tp_frame_nr`) must be exactly `frames_per_block*tp_block_nr`
