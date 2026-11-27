# Australian Defence Force Cyber Skills Challenge 2026

## Reverse Engineering

Description of challenge: A recovered telemetry module named gps_module appears to handle positional verification routines. Although it looks like a standard GPS parser at first glance, its behavior suggests something far more deliberate: the firmware attempts to authenticate the drone based on geographic location, and remains dormant otherwise. This is unusual; the original UAV specification includes no geofencing of any kind.

Tools: Ghidra, GDB

The first thing we should do is to take a look at the file to see exactly what we are dealing with.

```
file gps_module
```

<img src="/ADFCSC2026/img/RE1.png" width=50% height=50%>


The file is a 64-bit ELF executable. By using Chmod to change permissions the file can be dynamically run, however after executing the file the behaviour was exactly as the description described, it does nothing.

Let us look at the code in Ghidra, to see what is happening.

<img src="/ADFCSC2026/img/RE3.png" width=50% height=50%>

The pseudo C code shows us exactly what is happening and the execution flow. We see the coordinates are hard coded in the variable coords as -82.8628S, 135.0000E. The aes key is derived from a function “derive_aes_key_from_coords” with the coordinates as the first argument and round_keys as the second one. Afterwards pcVar3 gets an input from a function, if the function is equal to zero, a jump is taken to a non returning subroutine. If the conditional is not triggered iVar2 is equal to a function parsing a location data.

Whilst iVar2 is equal to zero or inside the geo-fence function, a string is displayed, then the code continues to decrypt a key, and display it on the screen.

<img src="/ADFCSC2026/img/RE4.png" width=50% height=50%>

Since the conditionals instructions are JE which is the same as JZ which triggers on a zero flag, setting breakpoints at the testing instructions and changing the register of EAX to 0x1 can prevent the code from executing the jumps.

Using GDB we can set breakpoints at the memory addresses and set the registers, so we end up with the FLAG: HTB{Y0U_F0UND_P0551BL3_R00TK1T5_!!}.

<img src="/ADFCSC2026/img/RE6.png" width=50% height=50%>

## Forensics and Malware Analysis

Description of challenge: We were given an executable file and had to answer questions prompted by a netcat terminal to obtain the flag.

Tools: IDA, Detect it Easy, UPX

The first question asked for the MD5 hash of the file. Using Detect it Easy we are able to directly obtain the MD5, SHA1, and SHA2.

MD5: 596c7b8801ce3d4428e01773449ae9dceebc95d470f7d00e29a2928be1d09de1

The second question asked wether the file was packed. From parsing the file in Detect it Easy we see that the file is packed and also what it was packed with, UPX, which allows us to unpack it directly.

<img src="/ADFCSC2026/img/malware2.png" width=50% height=50%>

Using Detect it Easy on the unpacked file gives us another hash as the file has changed, which answers the third question about the Imhash.

Imhash after unpacking: 594733ea26698876bc21b300c7871672

The malware contacts the IP: 77.74.198.52 and tries to process inject to Svhost.exe, using IDA we found the hardcoded string to the exe it is trying to inject into.

<img src="/ADFCSC2026/img/malware4.png" width=50% height=50%>

Answering all the questions correctly gives us the FLAG: HTB{unp4ck1ng_4nd_Str1ngs_1s_4ll_y0u_n33d_cf615f368d5183085e8ed10718dac4af}.

<img src="/ADFCSC2026/img/malware5.png" width=100% height=100%>

# Author

Etienne Quartey-Papafio\
Malware Analyst & Reverse Engineer\
GitHub: https://github.com/EtienneQuarteyPapafio



