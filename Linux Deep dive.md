# Linux Deep dive


# Linux has three levels and some components inside each levels

1. Hardware is the base (Memory , CPUs(read and write to memory)) Devices such as disks and network interfaces
                     **Processor (CPU) Main Memory (RAM) Disks Network Ports**                                         

2. kernel core of the operating system ( kernel is software residing in memory that tells the CPU where to look
for its next task) Kernal act as mediator between hardware and any running program 
            **System Calls Process Management Memory Management Device Drivers**
 
3. Processes(User Process) the running programs that the kernel manages—collectively make up the system’s upper level, called user space.
                         **Graphical User Interface Servers Shell**



# Main Memory 

Memory computer ka sabse zaroori hissa hai. Ye sirf 0 aur 1 (bits) ka ek bahut bada storage area hai.

State : This means the process is going to start or process is waiting 
Image : This means how the bits are looking in memory 

Memory ek bits ka ocean hai. Un bits ki actual physical position ko Image kehte hain, aur wo bits milkar abhi kya kaam kar rahe hain, use State kehte hain.



# The Kernal

Kernel ka sabse bada kaam memory ko chhote-chhote hisson (subdivisions) mein baantna hai.

* Process Management: Kernel decide karta hai ki kaunsa process kab aur kitni der ke liye CPU use karega.

* Memory Management: Ye track rakhta hai ki kitni RAM khaali hai, kitni kisne use ki hai, aur kaunsi memory do programs ke beech shared hai.

* Device Drivers: Hardware (Disk, Keyboard) aur Software (Processes) ke beech mein ye "Middleman" hai. Hardware ko kaise chalana hai, ye Kernel ki zimmedari hai.

* System Calls: Jab bhi kisi program ko kuch "special" chahiye (jaise file kholna ya network use karna), wo System Call ke zariye Kernel se permission maangta hai.



# Process management

1. Illusion of Multitasking (Ek Dhoka)
Agar aapke paas single-core CPU hai, toh wo ek time par sirf ek hi process chala sakta hai. Hum browser aur Excel ek saath chala paate hain kyunki CPU itni tezi se switch karta hai ki humein pata hi nahi chalta.

* Time Slice: Har process ko CPU par bitane ke liye milne wala bahut chota waqt (milliseconds mein).

* Context Switch: Ek process ko hata kar dusre ko CPU par bithane ka jo kaam hai, use context switch kehte hain.

2. Context Switch ke 7 Steps (How Kernel does it?)
Jab ek process ka time khatam hota hai, toh Kernel ye 7 kaam karta hai:

Interrupt: Hardware timer bajta hai, CPU process ko rokta hai aur control Kernel ko de deta hai.

Save State: Kernel purane process ki "State" (bits ki arrangement) save karta hai taaki jab wo wapas aaye toh wahi se shuru ho sake.

Admin Tasks: Is beech jo naye I/O signals aaye hote hain, Kernel unhe handle karta hai.

Schedule: Kernel dekhta hai ki line mein agla process kaunsa hai.

Setup: Naye process ke liye memory aur CPU ready karta hai.

Set Timer: Naye process ko batata hai ki "Tumhare paas itna time hai."

User Mode: Kernel wapas piche hat jata hai aur process ko control de deta hai.

3. Multi-CPU vs Single-CPU
* Single-CPU: Sab line mein lagte hain aur bari-bari aate hain.

* Multi-CPU: Yahan cheezein thodi smooth hoti hain kyunki ek saath multiple processes alag-alag CPUs par chal sakte hain, lekin Kernel ko fir bhi multitasking manage karni padti hai taaki har CPU ka 100% use ho sake.


**Kernel kab chalta hai? Jab do processes ke beech mein Context Switch ho raha hota hai, wahi wo gap hai jahan Kernel apna kaam karta hai**



# Memory Management

1. Kernel ki 6 Memory Shartein (Rules)
Kernel ko memory manage karte waqt ye rules follow karne padte hain:

* Private Room: Kernel ka apna area secret hona chahiye.

* Isolations: Har process ka apna area ho; koi dusra usmein taang na adaaye.

* Sharing: Agar do processes ko ek hi data chahiye, toh wo memory share bhi kar sakein.

* Read-Only: Kuch memory sirf padhne ke liye ho (jaise code), taaki koi use change na kar sake.

* Virtual Expansion: Agar RAM khatam ho jaye, toh Hard Disk ka use karke "extra RAM" (Swap) dikhayi ja sake.



# Device Drivers and Management

1. Hardware ki Safety (VIP Access Only)
Hardware se baat karne ka haq sirf Kernel Mode ke paas hota hai.

2. Device Drivers: The "Translators"
Kernel ke andar Device Drivers hote hain. Inka kaam hai alag-alag hardware ki "bhasha" ko samajhna aur software ko ek Uniform Interface (ek jaisa rasta) dena.

3. Uniform Interface ka Matlab
Software ko farq nahi padta niche kaunsa hardware hai; Kernel ka Driver piche se translation handle kar leta hai. eg : Lekin Kernel aapke software ko sirf ek simple button deta hai: "Print".


# System Calls and Support

1. System Calls (Permission Maangna)
User process (aapka app) khud se file nahi khol sakta ya network nahi chala sakta. Wo Kernel ke aage hath jodta hai, jise hum System Call (syscall) kehte hain. open(), read(), write()—ye sab syscalls hain.

2. Naya Process kaise banta hai? (The Duo)
Linux mein naya program chalane ke liye do steps zaroori hain:
* fork() (The Xerox): Jab koi process fork() bolta hai, Kernel uski ek ek-dum ditto copy bana deta hai.
* exec() (The Identity Change): Copy banane ke baad, naya process exec(program) bolta hai. Kernel purane code ko nikaal kar naya program (jaise ls) wahan load kar deta hai.
**Zombie Process (Mura hua par zinda!)**
Child mar gaya, par Parent ne status nahi check kiya.
Child (Sirf entry bachi hai).
Parent ko wait() call karni chahiye ya Parent ko kill karo.
**Orphan Process (Anath Bachha)**
Parent mar gaya, par Child abhi bhi chal raha hai.
Tension nahi, PID 1 (init) ise adopt kar lega.

3. Pseudodevices (Nakli Hardware)
Ye aisi cheezein hain jo hardware jaisi dikhti hain par hoti sirf software code hain.

# Inode 
Linux mein file ka "Naam" (Filename) sirf ek label hai. Asli file ki details (kahan save hai, permissions kya hain, size kya hai) ek ID mein hoti hai jise Inode kehte hain.

# User Space
Memory ka wo bada hissa jahan saare normal processes (programs) chalte hain, use User Space kehte hain. Kernel isse alag apne "Kernel Space" mein rehta hai taaki koi app system ko crash na kar sake.

* User Space ki 3 Layers (The Service Levels)
Top Level (High-Level Apps): Ye wo hain jinhe user directly chhu sakta hai.
Examples: Web Browser (Chrome), User Interface (Desktop), ya koi specific GUI app.

Middle Level (Utility Services): Ye bade aur thode complex kaam karte hain jo upar wali apps ko chahiye hote hain.
Examples: Database servers, Mail services, Print services, ya DNS cache servers.

Bottom Level (Basic Services): Ye chhote aur simple kaam karte hain. Inka kaam hota hai system ke base ko chalana.

**Jab tum Kubernetes mein pods deploy karte ho, toh tum asli mein User Space ke components hi manage kar rahe hote ho.**

* Tu nice ya renice command se process ki priority set kar sakta hai.
OOM Score bhi set kr skta hai tu (User Space)
Cgroups we use to se what proces will use how much % of memory

# Users
Linux ke liye "billyjoe" ya "shivam" sirf insaano ke samajhne ke liye hai.

Kernel ko sirf numbers samajh aate hain, jinhe **User ID (UID)** kehte hain.

* Root: The "Superuser" (VVIP)
Root system ka sabse powerful user hai. Ye saare rules ka exception hai

* Groups: Permissions ko group level par manage karne ke liye.


# The Bourne Shell: /bin/sh
1. Shell kya hai? (The Interface)
Shell ek aisa program hai jo tumhare commands leta hai aur unhe execute karta hai. Jab tum terminal kholte ho, toh tum asli mein ek Shell se baat kar rahe hote ho.

Commands: Ye commands ya toh alag programs hote hain (jaise ls, grep) ya Shell ke apne built-in features.

Programming Environment: Shell sirf commands nahi chalata, ye khud ek programming language hai jisme logic, loops aur variables hote hain.

# The shell window
1. Terminal aur Prompt ka Structure
Jab tu terminal kholta hai, toh jo pehli line dikhti hai use Prompt kehte hain. Iska ek standard format hota hai:name@host:path($ or #)
**$ : normal user # sudo or super user**

2. Command chalane ka Formula
Formula : Program + Options + Arguments
Example: $ cat /etc/passwd

cat: Ye program ka naam hai (file padhne ke liye).

/etc/passwd: Ye argument hai (kis file ko padhna hai).

Options: Ye aksar dash (-) se shuru hote hain aur command ka behavior badal dete hain (e.g., ls -l).

3. Sudo ka Role (# vs $)
Always try kro sudo use krne ka kyunki ye record(log) create krta hai and kisne kya changes kiye hai wo sara MNCs main sudo audit logs main save rhte hai.

# Standard Input and Standard Output  (I/O Streams)

* stdin (0): Keyboard/Input (Default).
* stdout (1): Screen/Output (Default).
* CTRL-D (EOF - End of File)
* CTRL-C (Interrupt)

1. Redirection: my_script > output.log  Here you put you output from screen to your .log file 

2. Piping: cat logs.txt | grep "ERROR" Yaha stdout agle process ka stdin ban gaya hai ise piping khte hai 

# Basic Commands
1. File aur Directory (Folder) Management
ls , ls -l (Permission size), ls -a (Hidden Files) , cd , mkdir , touch , cp , mv , rm , rm -r (poora folder delete)

2. File ka Content Dekhna
cat , less , head , tail

3. System aur user info
pwd , whoami , top , df -h , free -m (Ram specs)

4. Permissions aur Power
sudo , chmod (File permission) , chown (File owner)

5. Networking Basics
ping , ifconfig 

**man <command_name> helps you to find info about that command**

# Shell Globbing (“Wildcards”)

1. The * Wildcard (Kitne bhi characters)
* ka matlab hai "kuch bhi aur kitna bhi".
• at* expands to all filenames that start with at.
• *at expands to all filenames that end with at.
• *at* expands to all filenames that contain at.

2. The ? Wildcard (Sirf ek character)
b?at: Ye boat aur brat ko match karega, lekin boaat ko nahi, kyunki beech mein do characters aa gaye.

3. Quotes ka Khel (' ')
echo * -> Saari files ke naam dikhayega.

echo '*' -> Sirf ek * print karega.


# Intermediate Commands
grep , less , pwd , diff , file , find , head , tail , sort

# Changing Your Password and Shell
1. Password Badalna (passwd)
2. Shell Badalna (chsh)

# Sytemctl Command 
It manages everything running on your linux machine ( Programs which are running on background ).
systemctl is the same command line tool from which you give order to systemd.

* Benifits or what is the aim of systemctl 
1. Background services run 
2. Dependecy management ( Service A is dependent on Service B so it helps)
3. Boot Management ( What needs to start when computer starts ) 




