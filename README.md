vymena-komponentu

autor: Vojtěch Horáček

cil:

Cílem tohoto návodu je ukázat, jak správně a bezpečně vyměnit grafickou kartu (GPU) ve stolním počítači bez nutnosti navštěvovat servis. Návod provede čtenáře celým procesem od přípravy počítače a odinstalování starých ovladačů až po instalaci nové grafické karty a potřebného softwaru. Díky výměně lze zvýšit grafický výkon počítače, zlepšit plynulost her a celkově zlepšit jeho využití

Výměna grafické karty (GPU) ve stolním počítači zabere zhruba 15 až 30 minut a vystačíš si s obyčejným křížovým šroubovákem. Níže najdeš kompletní postup od softwarové přípravy až po první spuštění.

citace zdroju:

BESTCOMP. Jak vyměnit grafickou kartu – návod krok za krokem [online]. 27. 7. 2025 [cit. 2026-12-17]. Dostupné z: https://www.bestcomp.cz/blog/jak-vymenit-grafickou-kartu-navod-krok-za-krokem/

GURU3D. Display Driver Uninstaller (DDU) download [online]. [cit. 2026-12-17]. Dostupné z: https://www.guru3d.com/download/display-driver-uninstaller-download/

NVIDIA. NVIDIA App [online]. [cit. 2026-12-17]. Dostupné z: https://www.nvidia.com/cs-cz/software/nvidia-app/

YOUTUBE. Video návod na výměnu grafické karty [online]. YouTube [cit. 2026-12-17]. Dostupné z: https://www.youtube.com/watch?v=QrvvZozdVNo



1. Příprava před samotnou výměnou

 <img width="500" alt="IMG_20261208_150715091" src="https://github.com/user-attachments/assets/80c65468-5953-4e5d-8472-21893efc0aee" />


Než začneš počítač rozebírat, připrav si systém i pracovní místo.
• Zkontroluj kompatibilitu. Ověř si, že se nová karta délkou vejde do skříně a že zdroj (PSU) má dostatečný výkon i potřebné napájecí kabely (6pin, 8pin nebo 16pin 12V-2x6).
• Odinstaluj staré ovladače. Pokud přecházíš mezi různými výrobci (například z NVIDIA na AMD nebo Intel), stáhni si nástroj Display Driver Uninstaller (DDU). Spusť Windows v nouzovém režimu, v DDU zvol možnost odinstalace ovladačů s vypnutím PC a nech program práci dokončit.
• Vypni a odpoj počítač. Počítač kompletně vypni, přepni kolébkový vypínač na zadní straně zdroje do polohy 0 a vytáhni napájecí kabel ze zásuvky.
• Odpoj kabely a vybij elektřinu. Odpoj kabel od monitoru i další periferie. Poté stiskni na pár sekund zapínací tlačítko na skříni, aby se vybily zbytkové kondenzátory, a dotkni se nenatřené kovové části skříně kvůli vybití statické elektřiny.


2. Vyjmutí staré grafické karty  

Polož počítač na bok (základní deskou dolů), aby se ti s komponentami lépe manipulovalo.
• Otevři skříň. Odšroubuj a sundej levou bočnici počítačové skříně.
• Odpoj přídavné napájení. Pokud do karty vedou napájecí kabely ze zdroje, stiskni plastovou pojistku na konektoru a opatrně je vytáhni.
• Odšroubuj záslepku. Na zadní straně skříně povol šroubky (případně odklop krytku), které drží kovový štítek grafické karty k šasi.
• Uvolni pojistku na desce. Na pravém konci PCIe slotu na základní desce najdeš plastovou páčku. Zatlač ji směrem k základní desce (u některých desek se posouvá do strany nebo se odjišťuje tlačítkem), dokud karta nepovolí.
• Vytáhni kartu. Uchop kartu oběma rukama za její okraje a rovnoměrným tahem kolmo vzhůru ji vytáhni ze slotu.

<img width="500" alt="IMG_20261208_150712549" src="https://github.com/user-attachments/assets/98e7cd8a-1c67-40ee-9756-da70eb9aa7e9" />


3. Instalace nové grafické karty


<img width="500" alt="IMG_20261208_150801151" src="IMG_20261208_150801151.jpg" />

Novou kartu drž vždy za okraje nebo chladič a nesahej na zlaté kontakty.
• Uprav záslepky ve skříni. Novější karty bývají širší a zabírají dva až tři sloty. Podle potřeby odstraň ze zadní stěny skříně další kovové záslepky.
• Zasuň kartu do slotu. Zarovnej konektor karty s dlouhým PCIe x16 slotem (nejblíže procesoru) a zkontroluj, že je pojistka slotu otevřená. Zatlač kartu rovnoměrně dolů, dokud pojistka slyšitelně nezacvakne.
• Přišroubuj kartu ke skříni. Upevni kovový štítek karty šroubky k zadní stěně skříně, aby se karta neprohýbala. U těžkých tříventilátorových modelů rovnou nainstaluj i podpěru, pokud byla v balení.
• Zapoj napájení. Připoj potřebné napájecí kabely ze zdroje do konektorů na kartě. Dbej na to, aby konektory seděly úplně nadoraz a pojistka zacvakla (zvláště u moderních 16pinových konektorů).

4. Dokončení a instalace ovladačů

<img width="500" alt="IMG_20261208_151430660" src="IMG_20261208_151430660.jpg" />


Před zakrytováním skříně je dobré ověřit, že vše správně naběhne.
• Zapoj monitor do grafické karty. Kabel (HDMI nebo DisplayPort) zapoj přímo do výstupu na nové grafické kartě, nikoliv do konektorů na základní desce.
• Spusť počítač. Zapoj napájecí kabel, přepni vypínač zdroje do polohy I a zapni PC. Obraz zpočátku naběhne v nízkém rozlišení, což je normální.
• Nainstaluj ovladače. Stáhni si nejnovější ovladače přímo z webu výrobce čipu — NVIDIA, AMD nebo Intel. Po instalaci počítač restartuj.
• Zavři skříň a otestuj. Nasaď zpět bočnici skříně. V zátěži (například ve hře nebo v programu GPU-Z) pak zkontroluj teploty a otáčky ventilátorů

Děkování.

tímto bych chtěl poděkovat Ondrovy Pumrovy a Kubovy Maisnerovy za pomoc výměny grafické karty

AI jsem použil jako návod pro výměnu GPU a pomoc při vytváření citaci podle norem
