# ? > Mirage (Ehax CTF)

## ? > challenge text:
    Not everything is served on the surface, some clues are tucked away where the browser quietly keeps its stash. Look beyond the visible, where small tokens hold big meaning. After all, the sweetest layers of deception are often wrapped in the smallest crumbs.

# ? > Link:
    http://chall.ctf.ehax.in:3456/

# ? > Process:

-> We can see there is a website where its written "This place is for users only.Admins must go elsewhere";So I thought there might be a hidden page on the website which admins can acces but there was no such page.

![website](./web_main.png)

![website](./web_site.png)

-> I tried entering username as admin,user,err_r but it did not work.

-> I thought there might be sql injection I put `admin ' or 1=1` but no error occured.

-> I inspected the page to find more

# <code style="color : orange">Final solution: </code>
    
**!-> After inspecting the page I saw cookies being set on response.**

![website](./network_log.png)

I turned on Burp Suite and then recorded the request in proxy and i saw cookies being sent.

`X-Mirage-Auth=dXNlcm5hbWU9dzFkb3cmcm9sZT11c2VyJmF1dGg9ZmFsc2U=`

![website](./burp.png)

From my previous experince I knew that  `dXNlcm5hbWU9dzFkb3cmcm9sZT11c2VyJmF1dGg9ZmFsc2U=` is a base64 string and after decoding it we get.

### So I decided to edit the cookies buy changing 

![website](./burp_1.png)
 
 ### To 

![website](./burp_2.png)

and got the flag

![website](./flag_0.png)

# Flag : <code style="color : green">  EHAX{7h3_pr0m153d_l4nd_15_of73n_4_m1} </code>

<hr style="border: none; border-top: 2px dotted white; width: 100%;">


# ? > pwnme (Ehax CTF)



## ? > challenge text:
    pwnme
    author: the_moon_guy
    Connect to the Remote Binary: nc chall.ctf.ehax.in 1925

# ? > Link:
    https://drive.google.com/file/d/1Z3NSml6mB5bXyc50y2aUPqy2cz1M5a-L/view?usp=sharing

# ? > Process:

-> This was a binary exploitation challenge which i was doing first time so i had to take help of youtube.

 `In the handout zip , we can see a dockerfile,flag,chall`

 ![website](./files.png)

# <code style="color : orange">Final solution: </code>

-> According to the Docker file the flag is in the same folder as `chall`
    so may be chall is using flag.txt somewhere after using commands i found that the chall file actually cats the flag.txt somewhere

 ![website](./docker.png)
![website](./12.png)


 -> I analysed the file in gdb but could see any ` main ` function

 ![website](./gdb.png)

 -> so i analysed the file in  ` ghidra ` tool i saw the function `FUN_004011b6` will output the flag when executed
 
 ![website](./ghidra1.png)

I used the code : `python3 -c  "from pwn import *; print(cyclic(104).decode())"` to find the offset when the input binary over flows 

![website](./offset.png)

So I knew that the offset was ` 104 ` and So after a few youtube videos and googling things;

I crafted this exploit = 
<code style="color : green">python3 -c 'import sys,struct; sys.stdout.buffer.write(b"A"*104 + struct.pack("<Q", 0x4011bb) + b"\n")' | ./chall</code>


![website](./final.png)
 
and it worked so I pasted it in the `
python3 -c 'import sys,struct; sys.stdout.buffer.write(b"A"*104 + struct.pack("<Q", 0x4011bb) + b"\n")' | nc chall.ctf.ehax.in 1925 ` in terminal and got the flag 

![website](./flag_1.png)

# Flag : <code style="color : green">  EHAX{pwn_m5_d1ddy_n0_j55pt55} 

# Thank you

### Username:  <code style="color : white"> W1dow</code>


