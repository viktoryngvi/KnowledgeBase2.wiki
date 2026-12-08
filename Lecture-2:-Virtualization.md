
## Lecture 2:

### Virtualization (Sýndarvæðing):
Virtualization snýst um að nota hugbúnað til að skipta Vélinni upp í nokkrar sýndarvélar, operating systems, processes eða containers.

Maður ætti að virtualisa af nokkrum ástæðum:
1. Isolation: takmarkar áhrif crashes og árása
2. Sandboxing: prófa óþekktann hugbúnað í einangruðu umhverfi.
3. Multi tenancy: ólýkir notendur geta notað vélina án þess að hafa aðgang að kerfum hvor annara.
4. kostar minna og nýtir vélbúnaðinn betur

### Terminology:
- Host machine: Vélin sem er að keyra Virtualisationið
- Host OS: kerfið sett upp á Host machine
- Guest Machine: Vélin sem er sett upp á host
- Guest Host: Stýrikerfið sem er inni í vélinni
- Hypervisor(VMM): Hugbúnaður sem býr til, keyrir og stjórnar VM
- Orchestration: Sjálfvirk uppsetning, skölun og nettenging containera

Það eru til 2 tegundir af Hypervisor:
1. Bare-metal Hypervisor: Keyrir beint á vélbúnaði
2. Hosted Hypervisor: keyrir application á Host OS

### Virtualization methods:
- Full Virtualization: Guest OS keyrir beint á sýndarvélbúnaði
- Hardware assisted Virtualization: Nýtir Cpu-eiginleika til að hraða virtualization.
- Paravirtualization: Guest OS notar sérstaka drivers eða Hypercalls til að vinna með hypervisor... það getur samt bætt við afköst og dregið r compatability
- os-level virtualization: Containers deila sama kernel en hafa einangrað user space
- Emulation: Hermir eftir Vélbúnaði og instruction set. Getur jafnvel hermt eftir öðru CPU arcitecture.

| Eiginleikar| VM           | Containers |
|------------|--------------|------------|
|Kernel      | Eigin kernel | Sameiginlegur kernel |
|Stýrikerfi  | Eigin guest OS | Deilir kernel með host |
|auðlindanotkun| Meiri      | Minni      |
|Ræsing      |Hægari        | Hraðari    |
|einangrun   |Yfirleitt sterkari | yfirleitt veikari |

### Virtualization security Challanges:
- VM/Container Escape: ef eitt process kemst úr VM yfir í host
- Hypervisor vulnerabilities: Veikleiki í sameiginlegu lagi getur haft áhrif á allar VM
- Resourse exaustion: Einn í VM notar of mikið af sameiginlegum vélarkrafti
- Management plane: árás á host VM´s
- insecure immages: immage inniheldur veikleika

### Side channel Attacks:
Aflar upplýsingum óbeint með því að mæla hegðun sameiginlegs vélbúnaðar t.d cache timing.
sameigilegur vélbúnaður er CPU cache, branch predators, vector units og memmory controllers.

### Security by method:
- mest öryggi: Physical machine
- minna öryggi: Type 1 Hypervisor
- enn minna öryggi: Type 2 Hypervisor
- minnsta öryggi: Containers
- emulation er þanna einhverstaðar. getur verið byggt upp á öryggi en er það oftast ekki

### Migating security risks:
- Patch managemet: Halda Supervisors guest og containers uppfærðum
- Least privilege: Takamarka aðganginn.
- Secure configuration: Slökkva á ónotuðum ports og eiginleikum
- Network Segmentation: Einangra management, guest og host
- Secure images: Nota áreiðanleg images og kanna eftir veikleikum
- Monitoring og logging: Greina grugguga hegðun

 ### What is a container:
- Filesystem: Hvaða Skrár container, image og writeable layer
- Network: Network interfaces, IP og ports
- Users: User og Group ID
- Control Groups: takmarka auðlindanotkun

### SSH og Key pairs:
- SSH veitir dulkóðaða fjartengingu og shell Public key (.pub) má deila, private key geymist hjá þér og á aldrei að
afhenda öðrum. Server sannreynir að þú sért með réttan private key með public key.