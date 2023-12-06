# Docker darslar!
## Docker nima?

>
Docker - bu konteynerlar deb ataladigan paketlarda dasturiy ta'minotni etkazib berish uchun operatsion tizim darajasidagi virtualizatsiyadan foydalanadigan xizmat sifatidagi platformalar (PaaS) mahsulotlari. Konteynerlar bir-biridan ajratilgan va o'zlarining dasturiy ta'minoti, kutubxonalari va konfiguratsiya fayllarini birlashtiradi; ular bir-biri bilan aniq belgilangan kanallar orqali muloqot qilishlari mumkin. Barcha konteynerlar bitta operatsion tizim yadrosi tomonidan boshqariladi va shuning uchun virtual mashinaga qaraganda kamroq resurslardan foydalanadi.
>

>
Docker - bu ochiq kodli konteynerlashtirish platformasi bo'lib, uning yordamida siz ilovangizni va uning barcha bog'liqliklarini konteyner deb ataladigan standartlashtirilgan birlikka to'plashingiz mumkin. Konteynerlar engil vaznga ega, bu ularni ko'chma qiladi va ular asosiy infratuzilmadan va bir-biridan konteynerdan ajratilgan. Docker tasvirini operatsion tizimga bog'liq holda docker o'rnatilgan har qanday mashinada docker konteyneri sifatida ishlatishingiz mumkin.

__Docker quyidagilar tufayli mashhur:__

-Portativlik.
-Qayta ishlab chiqarish qobiliyati.
-Samaradorlik.
-Masshtablilik.
>

Dockerfile nima?
Dockerfile DSL (domenga xos til) dan foydalanadi va Docker tasvirini yaratish bo'yicha ko'rsatmalarni o'z ichiga oladi. Dockerfile tasvirni tezda yaratish jarayonlarini belgilaydi. Ilovangizni yaratishda siz Docker faylini tartibda yaratishingiz kerak, chunki Docker dasturi barcha ko'rsatmalarni yuqoridan pastgacha bajaradi.

>
__Docker qanday ishlaydi__
Docker mijoz-server arxitekturasidan foydalanadi. Docker mijozi docker demoni bilan gaplashadi, bu docker konteynerlarini qurish, ishga tushirish va tarqatishda yordam beradi. Docker mijozi bir xil tizimda demon bilan ishlaydi yoki biz Docker mijozini Docker demoni bilan masofadan ulashimiz mumkin. UNIX rozetkasi yoki tarmoq orqali REST API yordamida docker mijozi va demon bir-biri bilan o'zaro aloqada bo'ladi. Docker ishi haqida ko'proq bilish uchun [Docker arxitekturasiga](https://www.geeksforgeeks.org/architecture-of-docker/) murojaat qiling .
>
![image](https://github.com/AsadbekNurmamatov2002/Docker/assets/144318530/47d2566a-f6cb-4550-8cc8-c6cd02277f91)
>
Docker Image nima?
Bu bir nechta qatlamlardan tashkil topgan fayl bo'lib, Docker konteynerida kodni bajarish uchun foydalaniladi. Ular docker konteynerlarini yaratish uchun ishlatiladigan ko'rsatmalar to'plamidir. Docker Image - bu dasturni ishga tushirish uchun zarur bo'lgan barcha narsalarni o'z ichiga olgan bajariladigan dasturlar to'plami. Ushbu rasm konteyner qanday yaratilishi kerakligi haqida ma'lumot beradi, qaysi dasturiy komponentlar va qanday ishlashini aniqlaydi. Docker Container - bu dasturni ishga tushirish uchun zarur bo'lgan barcha bog'liqliklar bilan dastur kodini birlashtirgan virtual muhit. Ilova bir hisoblash muhitidan ikkinchisiga tez va ishonchli ishlaydi.
>
>
Docker konteyneri nima?
Docker konteyneri tasvirning ish vaqti namunasidir. Ishlab chiquvchilarga ilovalarni kutubxonalar va boshqa bog'liqliklar kabi barcha kerakli qismlar bilan paketlash imkonini beradi. Docker konteynerlari - bu Docker tasvirlarining ish vaqti namunalari. Konteynerlar ilova uchun zarur bo'lgan to'liq to'plamni o'z ichiga oladi, shuning uchun dastur izolyatsiya qilingan tarzda ishga tushirilishi mumkin. Misol uchun, deylik, NGINX SERVER bilan Ubuntu OS tasviri mavjud bo'lsa, bu rasm docker run buyrug'i bilan ishga tushirilganda, konteyner yaratiladi va NGINX SERVER Ubuntu OS da ishlaydi.
>
>
## Docker Hub nima?
Docker Hub - bu omborlar xizmati va u bulutga asoslangan xizmat bo'lib, odamlar Docker konteyner rasmlarini itarishadi, shuningdek Docker konteyner tasvirlarini Docker Hub-dan istalgan vaqtda yoki istalgan joyda internet orqali olishadi. Umuman olganda, bu tasvirlarni topish va qayta ishlatishni osonlashtiradi. U Docker rasmlarini saqlash va almashish mumkin bo'lgan shaxsiy yoki umumiy registr sifatida rasmlaringizni surish kabi xususiyatlarni taqdim etadi

Asosan DevOps jamoasi Docker Hub-dan foydalanadi. Bu ochiq manbali vosita va barcha operatsion tizimlar uchun bepul. Bu biz tasvirlarni saqlaydigan va kerak bo'lganda tasvirlarni tortib oladigan xotiraga o'xshaydi. Biror kishi Docker Hub-dan rasmlarni surish/tortishishni xohlasa, u Docker haqida asosiy bilimga ega bo'lishi kerak. Keling, Docker asbobining talablarini muhokama qilaylik.
>
>
__Docker Compose nima?__
Docker Compose YAML-ga asoslangan ko'p konteynerli ilovani bajaradi. YAML fayli Docker Swarm bilan integratsiyalangan Docker Compose konteynerlarini joylashtirish uchun zarur boʻlgan barcha konfiguratsiyalardan iborat boʻlib, konteynerlarni qurish va joylashtirish boʻyicha koʻrsatmalar beradi. Docker Compose bilan har bir konteyner bitta xostda ishlash uchun tuzilgan.
>
>
Docker Desktopni qanday yuklab olish mumkin?
Docker Desktop docker konteynerlari, docker tasvirlari va docker tarmoqlarida ishlash uchun GUI-ni taqdim etadi. Docker ish stoli Docker Engine, Docker CLI, Docker Compose, Kubernetes va ilovalarni konteynerlashtirish ko'rinishida yaratish, jo'natish va ishga tushirish uchun zarur bo'lgan boshqa vositalarni o'z ichiga olgan alohida muhitni ta'minlaydi, bu esa uni yanada qulayroq qiladi. [Docker ish stolini qanday o'rnatish haqida ko'proq bilish uchun Docker Desktop Namuna rasmiga](https://www.geeksforgeeks.org/docker-desktop-sample-image/) qarang .
>
>
__Docker buyruqlari__
Docker-da "n" sonli buyruqlar mavjud, ulardan ba'zilari asosan ishlatiladi.

-Docker Run
-Docker Pull
-Docker PS
-Docker Stop
-Docker Start
-Docker rm
-Docker RMI
-Docker Images
-Docker exec
-Docker Login
>
>
__Docker dvigateli__
Konteynerlarni joylashtiradigan dastur Docker Engine deb ataladi. Docker Engine - bu mijoz-serverga asoslangan dastur. Docker dvigateli 3 ta asosiy komponentdan iborat:

-1Server: U Docker-da Docker tasvirlari, konteynerlari, tarmoqlari va hajmlarini yaratish va boshqarish uchun javobgardir. Bu demon jarayoni deb ataladi.
-2REST API: U ilovalarning Server bilan qanday ishlashi mumkinligini belgilaydi va unga nima qilishni buyuradi.
-3Mijoz: Mijoz bu docker buyruq qatori interfeysi (CLI) bo'lib, u bizga docker buyruqlari yordamida Docker bilan o'zaro ishlash imkonini beradi.
>

>
__Nima uchun Docker-dan foydalanish kerak__
Docker ilovani va uning bog'liqliklarini to'plash uchun ishlatilishi mumkin, bu esa uni engil va ishonchli kodni tezroq etkazib berishni osonlashtiradi. Docker dasturni ishlab chiqarish muhitida ishga tushirishni osonlashtiradi, agar docker dvigateli mashinada o'rnatilgan bo'lsa, docker konteyneri platformadan mustaqil bo'lishi mumkin.
>
>
__AWS uchun Docker nima?__
Docker dasturni konteynerlar shaklida ishga tushirish uchun eng kuchli vositadir. Docker konteyneri engil vaznga ega va har qanday operatsion tizimda ishlashi mumkin.

AWS Amazon Elastik Konteyner Xizmatini (Amazon ECS) taqdim etadi, bu to'liq boshqariladigan konteyner xizmati bo'lib, uning yordamida siz docker konteynerlarini o'rnatishingiz, masshtablashingiz va boshqarishingiz mumkin. Amazon ECS unumdorligiga ko'ra eng ishonchli platforma bo'lib, u boshqa AWS xizmati bilan birlashtirilishi mumkin, masalan, yukni muvozanatlash, xizmatlarni aniqlash va konteyner salomatligi monitoringi. [Amazon Elastik Konteyner Xizmati (Amazon ECS)](https://www.geeksforgeeks.org/introduction-to-amazon-elastic-container-service-ecs/) haqida ko'proq bilish uchun .
>
***
* __1-savol: Qisqasi Docker Hub nima?__
 __Docker Hub - bu foydalanuvchi/ishlab chiquvchilar o'zlari yaratgan tizim tasvirlarini saqlashi va almashishi va ularni boshqa dasturiy ta'minot ishlab chiquvchilari uchun tasvirlarga osongina kirish va qayta foydalanishga imkon beradigan umumiy ro'yxatga olish kitobidir.__
* __2-savol: Docker Hub-dan foydalanish uchun nima kerak?__
 -Docker Hub-dan foydalanish uchun foydalanuvchi Docker Hub platformasida hisob qaydnomasiga ega bo'lishi kerak. Agar sizda Docker Hub-da hisob  qaydnomangiz bo'lmasa, uni qo'shiq qilib yaratishingiz mumkin. Docker-da hisob qaydnomangiz bo'lgandan so'ng, siz Docker Hub-ga va undan rasmlarni surish  va tortish kabi operatsiyalarni bajarishingiz mumkin.-
* __Dockerning afzalliklari nimada?__

        Portativlik - Har qanday mashinada ishlaydi

        Izolyatsiya - Konteynerlar bir-biridan ajratilgan

        Qayta ishlab chiqarish - Rasmlarga osongina kirish va qayta foydalanish mumkin.

        Resurs samaradorligi - Konteynerlar asosiy kompyuterning yadrosini baham ko'radi, bu esa unumdorlikni oshiradi.__


*  __4-savol: Docker jurnallari nima?__
-Docker demoni va Docker konteynerlari docker jurnallarini matnli xabarlar ko'rinishida yaratadi, bu sizga muammolarni bartaraf etishda, ilovalaringiz  ishlashini kuzatishda va Docker muhitingiz holati haqida ma'lumot to'plashda yordam beradi.-
* __5-savol: Docker Build nima?__
 Docker build - bu Dockerfile yordamida docker tasvirini yaratish uchun ishlatiladigan buyruq.
* __6-savol: Docker Ubuntu nima?__
 -"Docker Ubuntu" - Ubuntu-ga asoslangan operatsion tizimlar bilan Docker xizmatidan foydalanish uchun ishlatiladigan atama. Running Docker mashhur Linux tarqatish Ubuntu uchun eng mos keladi.