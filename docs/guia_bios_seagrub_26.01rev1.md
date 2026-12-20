# Instal·lació de Libreboot a un Dell OptiPlex 3050 Micro per gravació interna

> **Versió històrica (BIOS).** Aquesta és la guia de la versió **BIOS** (GRUB + SeaBIOS, Libreboot 26.01rev1).
> La versió més recent, amb UEFI (EDK2, Libreboot 26.11rev4), és a
> [`guia_uefi_edk2_26.11rev4.md`](guia_uefi_edk2_26.11rev4.md). Tornar a l'[índex](../README.md).

Aquesta guia documenta el procés que vaig seguir per instal·lar
[Libreboot](https://libreboot.org) (firmware lliure basat en coreboot) en un Dell
OptiPlex 3050 Micro, gravant-hi el microprogramari des de Debian amb el jumper de servei de la placa, sense fer
servir cap programador extern.

## Motivació i context

No volia telemetria de cap tipus, ni la de l'Intel ME ni la del firmware propietari del
fabricant.

Abans de tocar res vaig confirmar:

- El 3050 Micro és a la llista oficial de Libreboot (afegit a la 20241008). Cal la
  **20241206 rev3 o posterior**: les anteriors tenien un error amb els SSD NVMe que podia
  fer perdre dades.
- Es pot gravar el microprogramari des de la BIOS de Dell amb el **jumper de servei**, que desactiva la
  protecció d'escriptura de la memòria flaix.
- Libreboot salta el Boot Guard amb *deguard* i retalla l'Intel ME amb `me_cleaner`,
  **automàticament** si es compila des del codi font.
- **Punt crític:** les imatges de les *releases* no porten els fitxers del fabricant (ME,
  FSP, configuració de *deguard*). Gravar-les sense injectar-los deixa l'equip
  inservible. Compilant amb `lbmk` aquest pas ja queda inclòs.

> **L'ME queda retallat, no eliminat.** Al log de compilació, la partició FTPR de l'ME
> apareix com a `NOT removed` i el bit HAP com a `NOT SET`. Per tant, aquest procés
> **redueix** l'ME però no l'apaga del tot, i no he mesurat què fa o deixa de fer
> després. Si el teu objectiu és el mateix que el meu, tingues-ho present.

Aquest document recull el procés tal com el vaig fer en un dispositiu real.

## ⚠️ Avís important

- **Vaig gravar el microprogramari sense programador extern.** No tenia el clip SOIC-8, si la gravació hagués
  fallat, no hauria pogut recuperar l'equip. És recomanable comprar-lo i provar el programador **abans** d'escriure
  res. En el meu cas, tenia una Raspberry Pi 3B+ (que la documentació de Libreboot descriu com a programador vàlid),
  però no la vaig necessitar.
- Gravar el microprogramari **pot deixar l'equip inutilitzable**. No interrompis una
  escriptura un cop iniciada.
- **No gravis mai una imatge de *release* sense injectar-hi els fitxers del fabricant**
  (porten el prefix `DO_NOT_FLASH`).
- Fes còpia de la BIOS original, comprova-la amb diverses lectures i guarda-la **fora de
  l'equip**. És un volcat complet de la teva flash: **no la pugis a cap lloc públic**.
- Revisa cada ordre de `flashprog`: `-r` llegeix i `-w` escriu. Segons la investigació
  prèvia, una guia de tercers posa `-r` a l'ordre d'escriptura.
- Procés fet en una sola unitat; en altres pot variar.

## Equip utilitzat

- Dell OptiPlex 3050 Micro (placa `0JP3NX`), BIOS Dell 1.32.0, xipset Intel B250.
- CPU Intel Core i5-6400T (Skylake, 4 nuclis), 2 × 16 GB DDR4, SSD NVMe de 500 GB.
- NIC Realtek (sense regió GbE a la memòria flaix, no cal gestionar la MAC).
- Debian 13 "Trixie" amb XFCE (kernel 6.12), en mode UEFI i amb Secure Boot desactivat.
- Un segon ordinador per accedir per SSH i guardar les còpies, i un monitor HDMI amb
  teclat USB per veure el primer arrencament.

## Pas 1 — Comprovar el maquinari (només lectura)

```bash
sudo dmidecode -s system-product-name
sudo dmidecode -s bios-version
sudo dmidecode -t baseboard | grep "Product Name"
lscpu | grep -E "Model name|Stepping"
lspci -nn | grep -iE "isa|ethernet|nvme|vga"
mokutil --sb-state
apt policy flashprog flashrom
```

Confirma la placa, la BIOS, el xipset, la NIC i el Secure Boot desactivat. Debian 13 només
ofereix `flashrom`; Libreboot fa servir `flashprog`, que es compila amb les seves eines.

## Pas 2 — Preparar `lbmk` i compilar `flashprog`

```bash
sudo apt install git tmux
git clone https://codeberg.org/libreboot/lbmk
cd lbmk
git checkout 26.01rev1
git config --global user.name "<el_teu_nom>"
git config --global user.email "<el_teu_correu>"
sudo ./mk dependencies debian
./mk -b flashprog
```

Vaig usar l'etiqueta `26.01rev1`, la darrera estable. No vaig trobar cap anunci oficial
que expliqui què canvia respecte a la `26.01`. **No executis `./mk` amb `sudo`** (només
`./mk dependencies debian` ho necessita) i **no l'interrompis amb `Ctrl+C`** (vegeu
«Problemes que vaig trobar»).

## Pas 3 — Compilar la ROM

Compilació llarga, dins de `tmux` perquè no mori si es talla l'SSH:

```bash
tmux new -s rom
cd ~/lbmk
export XBMK_THREADS=4
./mk -b coreboot dell3050micro_vfsp_16mb > ~/compilacio_rom.log 2>&1; echo "ACABAT codi=$?"
```

Per sortir sense aturar-la: `Ctrl+b` i després `d`; per tornar-hi: `tmux attach -t rom`.
Per defecte `lbmk` fa servir **un sol fil**; amb `XBMK_THREADS=4` va trigar menys de 45
minuts (no cronometrat). Quan acabi (`ACABAT codi=0`), comprova l'ME i *deguard*:

```bash
grep -n "ME/TXE firmware version" ~/compilacio_rom.log
grep -n "ME11" ~/lbmk/config/vendor/3050micro/pkg.cfg
```

Va mostrar l'ME **11.6.0.1126** i la configuració de la placa amb `ME11bootguard="y"` i el
delta `optiplex_3050`.

## Pas 4 — Comprovar la ROM abans de tocar res

```bash
cd ~/lbmk/bin/dell3050micro_vfsp_16mb/
ls | wc -l
ls | grep -c DO_NOT_FLASH
stat -c '%s' *.rom | sort | uniq -c
```

Va generar **33 imatges**, cap amb `DO_NOT_FLASH`, totes de 16.777.216 bytes (16 MiB, la mida
de la memòria flaix). El nom és `payload_placa_inittype_displaytype_keymap.rom`:

- **Payload:** `seagrub` (SeaBIOS que carrega GRUB), `seabios` o `seauboot`.
- **Pantalla:** `txtmode` (mode de text, aspecte de BIOS clàssica) o `corebootfb`
  (framebuffer d'alta resolució). Aquesta descripció ve de la documentació de GNU Boot, un
  fork de Libreboot amb les mateixes convencions de noms.
- **Teclat:** només afecta el menú de GRUB.

Vaig triar `seagrub_dell3050micro_vfsp_16mb_libgfxinit_corebootfb_esqwerty.rom`: `seagrub`
per tenir GRUB sobre SeaBIOS, i `corebootfb` perquè volia una pantalla d'arrencada
d'alta resolució en lloc del mode de text. Comprovo l'estructura sobre una còpia:

```bash
mkdir -p ~/ifdchk && cd ~/ifdchk
cp ~/lbmk/bin/dell3050micro_vfsp_16mb/seagrub_dell3050micro_vfsp_16mb_libgfxinit_corebootfb_esqwerty.rom rom.bin
~/lbmk/elf/coreboot/default/ifdtool -x rom.bin
tr -d '\377' < flashregion_2_intel_me.bin | wc -c
grep -abo '\$FPT' rom.bin | head -3
sha256sum rom.bin
```

Descriptor a `0x0`, ME a `0x1000`–`0x111fff` (1.118.208 bytes) i BIOS des de `0x112000`. La
regió de l'ME **no estava buida** (362.523 bytes diferents de `0xFF`) i la marca `$FPT`
apareixia a `0x1010`. Anota el hash i copia la ROM a un segon ordinador amb `scp`
comprovant que coincideix.

## Pas 5 — Posar el jumper de servei

Amb l'equip **apagat i desendollat**, obre'l (cargol posterior, fes lliscar la tapa) i
treu la safata del disc. El jumper és a prop de la pila de botó, al costat del connector
SATA, etiquetat `JMP1`. Segons la documentació de Libreboot, curtcircuitar-lo desactiva la
protecció de la memòria flaix.

<p align="center">
  <img src="../images/jumper_posicio.jpg" width="380" alt="Placa del 3050 Micro amb un requadre vermell que marca els pins on ha d'anar el jumper de servei">
  <img src="../images/jumper_posat.jpg" width="380" alt="Placa del 3050 Micro amb el jumper de servei ja posat, marcat amb una fletxa vermella">
</p>

A l'esquerra, la posició on cal posar-lo (requadre vermell); a la dreta, el jumper de color negre ja posat (marcat amb una fletxa vermella).
Després torna a endollar l'equip.

## Pas 6 — Habilitar l'accés a la memòria flaix des de Linux

`flashprog` necessita accés a `/dev/mem`, per això cal `iomem=relaxed` al nucli:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.bak-libreboot
sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="quiet"/GRUB_CMDLINE_LINUX_DEFAULT="quiet iomem=relaxed"/' /etc/default/grub
sudo update-grub
sudo grep -c "iomem=relaxed" /boot/grub/grub.cfg
sudo reboot
```

El `sed` només funciona si la línia és exactament `GRUB_CMDLINE_LINUX_DEFAULT="quiet"`;
revisa el teu fitxer. El `grep -c` ha de donar més de 0 **abans** de reiniciar. Després,
`cat /proc/cmdline` ha de mostrar el paràmetre.

## Pas 7 — Detectar el xip i fer la còpia de la BIOS original

Primer, només detectar el xip (no llegeix ni escriu):

```bash
sudo ~/lbmk/elf/flashprog/flashprog -p internal
```

Va trobar el xip de 16.384 kB i va dir `The Flash Descriptor Override Strap-Pin is set`, la
confirmació que el jumper fa efecte. Si no ho diu, **no continuïs**. Després, tres lectures
seguides i comparació de hashes:

```bash
mkdir -p ~/backup_dell && cd ~/backup_dell
sudo ~/lbmk/elf/flashprog/flashprog -p internal -r dell_1.rom
sudo ~/lbmk/elf/flashprog/flashprog -p internal -r dell_2.rom
sudo ~/lbmk/elf/flashprog/flashprog -p internal -r dell_3.rom
sudo chown "$USER":"$USER" ~/backup_dell/*.rom
sha256sum dell_*.rom
ls -l dell_*.rom
```

Els tres fitxers van donar el **mateix hash** i feien 16.777.216 bytes. Per comprovar que la
còpia era útil, n'hi vaig extreure les regions amb `ifdtool -x dell_1.rom`: la regió de
l'ME no estava buida (5.436.356 bytes diferents de `0xFF`).

Abans d'escriure, vaig mirar els registres de protecció:

```bash
sudo ~/lbmk/elf/flashprog/flashprog -p internal -VV > ~/flashprog_VV.log 2>&1
grep -nE "BIOS_CNTL|PR[0-4]|GPR0|FRAP|FREG" ~/flashprog_VV.log
```

Amb el jumper posat: bloqueig del BIOS desactivat (`BIOS_CNTL = 0x89`), regions en lectura
i escriptura (`FRAP = 0xffff`) i `PR0`–`PR4` i `GPR0` com a `unused`. Finalment, copia les
tres lectures a un segon ordinador i comprova-hi el hash:

```bash
scp <usuari>@<ip_del_3050>:~/backup_dell/dell_1.rom ~/backup_dell3050/
sha256sum ~/backup_dell3050/dell_1.rom
```

**Aquesta còpia és el teu únic camí de retorn a la BIOS de Dell.** No continuïs sense
tenir-la comprovada fora de l'equip.

## Pas 8 — Gravar el microprogramari

Dins de `tmux`, perquè una caiguda de l'SSH no talli l'escriptura:

```bash
tmux new -s flash
sha256sum ~/lbmk/bin/dell3050micro_vfsp_16mb/seagrub_dell3050micro_vfsp_16mb_libgfxinit_corebootfb_esqwerty.rom
```

El hash ha de coincidir amb el del pas 4. Si coincideix:

```bash
sudo ~/lbmk/elf/flashprog/flashprog -p internal -w ~/lbmk/bin/dell3050micro_vfsp_16mb/seagrub_dell3050micro_vfsp_16mb_libgfxinit_corebootfb_esqwerty.rom 2>&1 | tee ~/flash_write.log
```

Va acabar amb:

```text
Erasing and writing flash chip... Erase/write done.
Verifying flash... VERIFIED.
```

> Si no surt `VERIFIED`, **no apaguis, no desendollis i no reiniciïs**: mentre l'equip
> continuï encès, l'escriptura es pot tornar a intentar.

Un cop verificat, vaig fer `sync` i vaig **desendollar el cable** en lloc d'apagar des del
sistema: la documentació de Libreboot avisa que la BIOS de Dell pot escriure variables a la
flash durant l'apagada i corrompre el que acabes d'escriure. Després vaig tornar a endollar
i encendre amb el monitor per HDMI.

## Pas 9 — Primera arrencada i verificació

El Debian que ja hi havia (UEFI, amb `/boot` dins la partició arrel ext4) va arrencar sense
reinstal·lar res. Per confirmar el firmware actiu:

```bash
sudo dmidecode -t bios | head -8
cat /proc/cmdline
lscpu | grep -E "Model name|CPU\(s\)"
sudo dmesg | grep -iE "nvme" | tail -20
for c in /sys/class/drm/card*-*; do echo "$c: $(cat $c/status)"; done
aplay -l
```

```text
Vendor: coreboot
Version: 25.12-260-gd6b0cf470a08-dirty
ROM Size: 16 MB
```

L'i5-6400T amb els 4 nuclis i els 31 GiB de RAM visibles. El disc NVMe va aparèixer amb les
tres particions, muntat en lectura i escriptura i sense missatges de desconnexió. **Les dues
sortides de vídeo de la placa, HDMI i DisplayPort, funcionen.** `aplay -l` va mostrar la
targeta analògica i dos dispositius HDMI, i la reproducció d'àudio per HDMI funciona (la
documentació de Libreboot indica que cal seleccionar-lo al servidor d'àudio). La versió que
mostra `dmidecode` és la de coreboot, no la de Libreboot.

## Pas 10 — Neteja

Un cop comprovat que tot funciona, vaig treure els canvis temporals:

```bash
sudo sed -i 's/ iomem=relaxed//' /etc/default/grub
sudo update-grub
sudo grep -c "iomem=relaxed" /boot/grub/grub.cfg
```

L'últim ha de donar `0`. Després, amb l'equip desendollat, vaig treure el jumper de servei.
Des del sistema no es pot saber si el jumper és posat (`flashprog` necessita
`iomem=relaxed` per llegir-ne l'estat); si després no pots gravar internament, torna'l a
posar.

## Resultat

L'equip arrenca amb Libreboot 26.01rev1 (coreboot) amb la CPU original, confirmat amb
`dmidecode` → `coreboot`. No vaig necessitar cap procediment de
recuperació.

## Problemes que vaig trobar

- **`Run this first: git config --global user.name`:** `lbmk` fa servir `git` internament i
  necessita una identitat configurada (els valors poden ser qualssevol).
- **`cannot create '.../lbmk/lock': Permission denied`:** el fitxer `lock` era de només
  lectura i venia d'una execució anterior interrompida amb `Ctrl+C`; canviar-ne el
  propietari no ho arreglava. Vaig comprovar que no hi havia cap `./mk` en marxa
  (`pgrep -af "mk -b"`) i el vaig esborrar (`rm -f ~/lbmk/lock`).
- **Compilació d'un sol fil:** ho vaig veure al log (`CPUS=1`) i la vaig reiniciar amb
  `XBMK_THREADS=4`.
- **Línies d'error al log de compilació:** `Not a supported Inno Setup installer!` i `This is
  not a supported input!` venien de l'extracció del paquet de Dell, on `lbmk` prova
  diverses eines fins que una funciona; al final 7-Zip el va extreure (`Everything is Ok`)
  i la compilació va acabar amb codi 0.
- **`iomem=relaxed` sense efecte:** la primera vegada vaig reiniciar sense `update-grub`.
  Ho vaig detectar amb `cat /proc/cmdline`.

## Limitacions conegudes

- **La CPU no estava confirmada explícitament.** El meu i5-6400T és Skylake i no vaig
  trobar cap prova que aquest model concret estigués provat amb Libreboot. Va funcionar a
  la meva unitat, cosa que no garanteix res per a una altra.
- **Avís de `i915` al `dmesg`:** `Not enough lanes (0) for DP on [ENCODER:118:DDI E/PHY
  E]`, amb una traça del nucli. No atura l'arrencada i no li vaig veure cap efecte. No
  n'he investigat l'origen.
- **Missatges que no sé si ja sortien amb la BIOS de Dell:** `dell_smbios: Unable to run
  on non-Dell system` (probablement esperat) i `Bluetooth: hci0: Reading supported
  features failed (-16)`. No vaig desar el `dmesg` d'abans de la gravació per comparar.
- **El rellotge (RTC)** es posava a `01:00` UTC del dia de la compilació en cada
  arrencada. No he determinat si és la pila de botó (CR2032) o el firmware; Debian
  corregeix l'hora per xarxa.
- **No sé què canvia la `26.01rev1`** respecte de la `26.01`, ni vaig saber interpretar el
  bit `WRSDIS=1` dels registres (no va impedir cap escriptura).


## Reconeixement

Aquest procés l'he fet amb l'ajuda de la IA, tant per investigar
prèviament la viabilitat de la gravació interna en aquest model com per guiar-me pas a pas i
interpretar els missatges i errors que anaven sortint. Totes les comandes i decisions
finals les he executat jo directament al meu dispositiu.

He fet això com a exercici propi d'aprenentatge i ho publico per ajudar altres persones
que els pugui interessar fer aquest procés.

## Referències

- [Libreboot — pàgina oficial](https://libreboot.org)
- [Libreboot — instal·lació al Dell OptiPlex 3050 Micro](https://libreboot.org/docs/install/dell3050.html)
- [Libreboot — instal·lació i noms de les imatges](https://libreboot.org/docs/install/)
- [Libreboot — compilar des del codi font](https://libreboot.org/docs/build/)
- [Libreboot — gravació externa per SPI](https://libreboot.org/docs/install/spi.html)
- [lbmk — Codeberg](https://codeberg.org/libreboot/lbmk)
- [deguard — Codeberg](https://codeberg.org/libreboot/deguard)
- [GNU Boot — instal·lació (descripció de `txtmode` i `corebootfb`)](https://www.gnu.org/software/gnuboot/web/docs/install/install.html)
