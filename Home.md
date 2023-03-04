# Hi My name is Mohammad Obeidat, here you will find the Write-Up for FIX Challenge in JUST CTF v4 competition, that's held in Jordan University of Science and Technology, this competition has 7 categories (OSINT, Machines, Misc, Cryptography, Reverse Engineering, Digital Forensics, and Web)

this challenge is about a corrupted image, and you need to fix it to get the **FLAG **, in the below link you will find the challenge file 
https://www.mediafire.com/file/i5tatu7ot2dffzu/flag/file
first step I went to see the hex bytes to this file, I used **BLESS** command 
![01](https://user-images.githubusercontent.com/126258660/222916982-0eee5446-3cf8-4772-ac43-52238d6d8a21.png)
![02](https://user-images.githubusercontent.com/126258660/222916987-9b3f6d96-f334-4b19-9617-5b4d4d6a069e.png)
![03](https://user-images.githubusercontent.com/126258660/222917280-0e161bbf-f79a-493a-97f7-31a8785491f6.png)
When I investigate on image's hex bytes, I notice (37)hex duplicated as column by column, 
so we try to remove the columns that's I point on, so I write this command **XXD -p -c1 > 2003.txt** to get all bytes line by line in notepad 
then I wrote a PYTHON script to remove '37', and write in flag note to copy the output and put it in Cyber Chef, and finally render the hex bytes as IMAGE (https://gchq.github.io/CyberChef/)
![04](https://user-images.githubusercontent.com/126258660/222917561-b185da12-f7af-4a34-92a7-36770fa1c671.png)
![05](https://user-images.githubusercontent.com/126258660/222917614-1389414a-df7e-4846-b4f8-1a0f57ead3aa.png)
![06](https://user-images.githubusercontent.com/126258660/222917917-f0b217b5-3385-4990-a112-231ce8d2cb96.png)
![07](https://user-images.githubusercontent.com/126258660/222917966-04c084a8-8873-471b-a63a-99136ca913ba.png)
![FLAG (1)](https://user-images.githubusercontent.com/126258660/222918021-c8c3477c-c97f-447d-b07a-fb1673d0fd9e.png)
This is the flag : JUST{pyth0n_u53fu!_t0ol!!}

