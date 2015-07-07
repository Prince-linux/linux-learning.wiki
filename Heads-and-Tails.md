Head - Outputs the first part of files.

Tail - Outputs the last part of files.

1. head -n 5 /etc/passwd -- 
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
bin:x:2:2:bin:/bin:/bin/sh
sys:x:3:3:sys:/dev:/bin/sh
sync:x:4:65534:sync:/bin:/bin/sync
This prints the first part of users on the system.

2. tail -n 3 /etc/passwd -- 
go:x:116:125:Go User,,,:/var/go:/bin/bash
guest:x:1001:1001:guest,,,:/home/guest:/bin/bash
prince:x:1002:1002:Prince,,,:/home/prince:/bin/bash
This prints the last part of users on the system

3. dmesg | tail -n 10 -- 
[61820.148759] usb 1-1.2: USB disconnect, device number 8
[61820.162671] ipheth 1-1.2:4.2: Apple iPhone USB Ethernet now disconnected
[61820.362996] usb 1-1.2: new high-speed USB device number 9 using ehci-pci
[61820.459526] usb 1-1.2: New USB device found, idVendor=05ac, idProduct=1297
[61820.459533] usb 1-1.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[61820.459537] usb 1-1.2: Product: iPhone
[61820.459540] usb 1-1.2: Manufacturer: Apple Inc.
[61820.459543] usb 1-1.2: SerialNumber: 375067fb3f55d56f7e77448273c2405425bda977
[61820.515109] ipheth 1-1.2:4.2: Apple iPhone USB Ethernet device attached
[61820.569923] IPv6: ADDRCONF(NETDEV_UP): eth1: link is not ready
The dmesg command print or controls the kernel ring buffer. It's default action is to read all messages from the kernel ring buffer. so together with the pipe command which includes the tail command too, this printed the last 10 part of the kernel ring buffer.

4. cat /usr/share/dict/words | head -n 100 | tail -n 10 -- 
Acuff
Acuff's
Ada
Ada's
Adam
Adam's
Adams
Adan
Adan's
Adana
The cat command concatenate files and prints it on the standard output. This command together with the first pipe command | head -n 100 searches through the /usr/share/dict/words and prints the first hundred words in the dictionary but the second pipe command | tail -n 10 cuts the list short by sorting through the first hunderd and printing the last 10 words of the first hundred words in the path.

5. cat /etc/passwd | grep bash | tail -n 1 -- 
prince:x:1002:1002:Prince,,,:/home/prince:/bin/bash
This command searches through users on the system and with the pipe command | grep bash sorts users who are logged into the shell console and with the second pipe command | tail -n 1 prints out the last user on the system .
6. ls | tail -n 2 -- 
some-words.txt
sorted_fruit.txt
This sorts through files on the system and together with the pipe command | tail -2 prints out and lists the last 2 files on the system.

7. ls ~ | grep D | head -n 1 -- 
Desktop
This sorts through files on the sytem and together with the first pipe command | grep D sorts through files starting with only D and also with the second pipe command | head -n 1 list the first file .

8. /sbin/ifconfig | grep '^[a-z] | tail -n 2 -- This 

9. dmesg | grep Bluetooth | head -n 5 -- 
[    1.778621] usb 1-1.4: Product: Broadcom Bluetooth Device
[    7.827333] Bluetooth: Core ver 2.18
[    7.827365] Bluetooth: HCI device and connection manager initialized
[    7.827375] Bluetooth: HCI socket layer initialized
[    7.827377] Bluetooth: L2CAP socket layer initialized
This command together with the | grep Bluetooth | head -n 5 controls or read the kernel ring buffer and sorts for only bluetooth and reads the last 5 buffers. 

10. cat /usr/share/dict/words | grep ing | head -n 100 > ~/some-words.txt -- This command concatenate words in the dictionary and sorts them and also prints the first 100 with "ing" in it and instead of the normal standard output it copies the output and stores them in ( >~/) some-words.tx.

11. cat /usr/share/dict/words | head -n 100 | grep ing > ~/other-words.txt -- This command rather concatenate the first 100 words in usr/share/dict/words and then sorts them with "ing" and stores them in ( >~/) other-words.txt
