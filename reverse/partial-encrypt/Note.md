# Intro 
1. use virtual protect to enable code excute via outter main function just allocate and excute read only encrypt memory 
2. debug run on windows
```

r2 -d .\partialencryption.exe 123123
// notice doo will reopen in debug mode without args
db main
dc 

pxw @ rsp + 0x60

// print
db 0x7ff743c813b0
// flag check
db 0x7ff743c8120d

db 0x7ff743c813e0
db 0x7ff743c81449
db 0x7ff743c814b2
db 0x7ff743c8151b

// set regitster
dr zf=1

// compare code slip
0x7ff743c8120d      833800         cmp dword [rax], 0
0x7ff743c81210      754a           jne 0x7ff743c8125c  

```

