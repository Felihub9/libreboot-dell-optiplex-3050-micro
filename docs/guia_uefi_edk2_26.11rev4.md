# Instal·lació de Libreboot UEFI (EDK2) a un Dell OptiPlex 3050 Micro per gravació interna

> Aquesta és la guia **UEFI** (Libreboot 26.11rev4, payload EDK2). Si busques la versió BIOS
> (GRUB + SeaBIOS, Libreboot 26.01rev1), és a [`guia_bios_seagrub_26.01rev1.md`](guia_bios_seagrub_26.01rev1.md).
> Tornar a l'[índex](../README.md).

Aquesta guia documenta el procés que vaig seguir per instal·lar
[Libreboot](https://libreboot.org) (firmware lliure basat en coreboot) amb la versió UEFI
en un Dell OptiPlex 3050 Micro, gravant-hi el microprogramari des de Debian amb el jumper de
servei de la placa, sense fer servir cap programador extern.

## Motivació i context

Aquesta guia continua la de la versió BIOS: el mateix equip, el mateix objectiu (no volia
telemetria de cap tipus, ni la de l'Intel ME ni la del firmware propietari del fabricant) i
el mateix procediment de gravació. Després de tenir la versió BIOS funcionant, volia provar
la versió UEFI.

Abans de tocar res vaig confirmar:

- Segons la web de Libreboot, la **26.11 «Rubber Duck»** (12 de novembre de 2026) i les
  posteriors només porten el payload **EDK2 UEFI** a la majoria de plaques; GRUB, SeaBIOS i
  MemTest86+ ja no s'hi inclouen. A la 26.11rev4, el target del 3050 Micro només va generar
  una ROM UEFI.
- Es pot gravar el microprogramari des de la BIOS de Dell amb el **jumper de servei**, que
  desactiva la protecció d'escriptura de la memòria flaix (igual que a la guia BIOS).
- Libreboot salta el Boot Guard amb *deguard* i retalla l'Intel ME, **automàticament** si es
  compila des del codi font.
- El Debian que ja tenia instal·lat arrencava en mode UEFI i amb partició EFI (ESP), que és
  el que demana la documentació de Libreboot per a aquest firmware.
- **Punt crític:** igual que a la guia BIOS, vaig compilar la ROM amb `lbmk` perquè hi
  quedin injectats els fitxers del fabricant (ME, FSP, configuració de *deguard*). No he
  provat de gravar cap imatge de *release* ja feta.

> **L'ME queda retallat, no eliminat.** A la guia BIOS, el log de compilació mostrava la
> partició FTPR de l'ME com a `NOT removed` i el bit HAP com a `NOT SET`. Amb aquesta ROM
> UEFI, la regió de l'ME tampoc estava buida (vegeu el pas 4) i no he comprovat el bit HAP.
> Si el teu objectiu és el mateix que el meu, tingues-ho present.

Aquest document recull el procés tal com el vaig fer en un dispositiu real.

## ⚠️ Avís important

- **Vaig gravar el microprogramari sense programador extern.** No tenia el clip SOIC-8, si
  la gravació hagués fallat, no hauria pogut recuperar l'equip. És recomanable comprar-lo i
  provar el programador **abans** d'escriure res.
- Gravar el microprogramari **pot deixar l'equip inutilitzable**. No interrompis una
  escriptura un cop iniciada.
- **No gravis mai una imatge de *release* sense injectar-hi els fitxers del fabricant**
  (porten el prefix `DO_NOT_FLASH`).
- Fes còpia del firmware actual, comprova-la amb diverses lectures i guarda-la **fora de
  l'equip**. És un volcat complet de la teva flash: **no la pugis a cap lloc públic**.
- Revisa cada ordre de `flashprog`: `-r` llegeix i `-w` escriu.
- **El camí que vaig fer va ser Libreboot 26.01rev1 → 26.11rev4**, des d'un Libreboot ja
  instal·lat. **No he provat d'anar directament des de la BIOS original de Dell a l'EDK2.**
  La disposició de la flash és la mateixa (descriptor, ME i BIOS), però no ho puc afirmar
  com a provat.
- La documentació de Libreboot avisa que, en canviar de firmware, convé gravar la imatge
  **sencera**. Jo vaig gravar la ROM completa de 16 MiB i va acabar en `VERIFIED`.
- Procés fet en una sola unitat; en altres pot variar.

## Equip utilitzat

- Dell OptiPlex 3050 Micro (placa `0JP3NX`), xipset Intel B250.
- CPU Intel Core i5-6400T (Skylake, 4 nuclis), 2 × 16 GB DDR4, SSD NVMe de 500 GB.
- NIC Realtek (sense regió GbE a la memòria flaix, no cal gestionar la MAC).
- **Punt de partida:** Libreboot 26.01rev1 (versió BIOS, vegeu l'altra guia) ja instal·lat.
- Debian 13 "Trixie" amb XFCE (kernel 6.12), en mode UEFI, amb partició EFI (vfat, muntada a
  `/boot/efi`) i amb Secure Boot desactivat.
- Un monitor HDMI amb teclat USB per veure el primer arrencament. Aquesta vegada vaig
  treballar directament des de l'equip, sense SSH.

## Pas 1 — Comprovar l'estat de partida (només lectura)

```bash
sudo dmidecode -t bios | head -8
[ -d /sys/firmware/efi ] && echo "Arrencat en mode UEFI"
lsblk -f
findmnt /boot/efi
mokutil --sb-state
```

Confirma que el sistema arrenca en mode UEFI, que hi ha una partició EFI muntada a
`/boot/efi` i que el Secure Boot està desactivat. Si el teu Debian està instal·lat en mode
BIOS (sense partició EFI), la documentació de Libreboot recomana convertir-lo a EFI **abans**
o després de gravar; aquesta guia no ho cobreix.

## Pas 2 — Preparar `lbmk` 26.11rev4

Vaig fer servir un directori nou, perquè el `~/lbmk` de la guia BIOS conté el `flashprog`
ja compilat i el volia conservar:

```bash
cd ~
git clone https://codeberg.org/libreboot/lbmk lbmk_uefi
cd lbmk_uefi
git checkout 26.11rev4
sudo ./mk dependencies debian
```

Per gravar vaig reutilitzar el `flashprog` de `~/lbmk/elf/flashprog/flashprog`. Si comences
de zero, compila'l abans amb `./mk -b flashprog`. Igual que a la guia BIOS, **no executis
`./mk` amb `sudo`** (només `./mk dependencies debian` ho necessita) i **no l'interrompis
amb `Ctrl+C`**.

## Pas 3 — Compilar la ROM

Compilació llarga, dins de `tmux`:

```bash
tmux new -s uefi
cd ~/lbmk_uefi
export XBMK_THREADS=4
./mk -b coreboot dell_optiplex_3050_micro_16mb > ~/compilacio_uefi.log 2>&1; echo "ACABAT codi=$?"
```

Per sortir sense aturar-la: `Ctrl+b` i després `d`; per tornar-hi: `tmux attach -t uefi`.

El nom del target ha canviat respecte a la guia BIOS: ara és
`dell_optiplex_3050_micro_16mb` (abans, `dell3050micro_vfsp_16mb`). No he provat si el nom
antic encara funciona.

**A mi la primera compilació va fallar** (`ACABAT codi=1`) per un problema amb el
repositori `LvglPkg`; ho explico a «Problemes que vaig trobar», amb la solució que vaig
aplicar. Un cop arreglat, va acabar amb `ACABAT codi=0`.

## Pas 4 — Comprovar la ROM abans de tocar res

A diferència de la guia BIOS, el resultat ja no són 33 imatges, sinó un paquet comprimit amb
**una sola ROM**:

```bash
ls ~/lbmk_uefi/bin/
mkdir -p ~/rom_uefi
tar -xf ~/lbmk_uefi/bin/libreboot-26.11rev4_dell_optiplex_3050_micro_16mb.tar.xz -C ~/rom_uefi
cd ~/rom_uefi/bin/dell_optiplex_3050_micro_16mb/
ls -l
stat -c '%s' *.rom
```

La ROM és `uefi_edk2_dell_optiplex_3050_micro_16mb_libgfxinit_corebootfb.rom`, de
16.777.216 bytes (16 MiB, la mida de la memòria flaix), sense cap `DO_NOT_FLASH`. El nom
indica `uefi` (mode d'arrencada), `edk2` (payload), `libgfxinit` (inicialització de gràfics)
i `corebootfb` (framebuffer d'alta resolució). Comprovo l'estructura sobre una còpia:

```bash
mkdir -p ~/ifdchk && cd ~/ifdchk
cp ~/rom_uefi/bin/dell_optiplex_3050_micro_16mb/uefi_edk2_dell_optiplex_3050_micro_16mb_libgfxinit_corebootfb.rom rom.bin
~/lbmk/elf/coreboot/default/ifdtool -x rom.bin
tr -d '\377' < flashregion_2_intel_me.bin | wc -c
grep -abo '\$FPT' rom.bin | head -3
~/lbmk/elf/coreboot/default/cbfstool rom.bin print
sha256sum rom.bin
```

Descriptor a `0x0`, ME a `0x1000`–`0x111fff` i BIOS des de `0x112000`, la mateixa disposició
que a la guia BIOS. La regió de l'ME **no estava buida** (362.523 bytes diferents de `0xFF`,
la mateixa xifra que a la guia BIOS) i la marca `$FPT` apareixia a `0x1010`. El `cbfstool`
va llistar, entre d'altres, el microcodi, `fspm`, `fsps` i el payload. Anota el hash de la
ROM: el necessitaràs al pas 8.

## Pas 5 — Posar el jumper de servei

Amb l'equip **apagat i desendollat**, obre'l (cargol posterior, fes lliscar la tapa) i
treu la safata del disc. El jumper és a prop de la pila de botó, al costat del connector
SATA, etiquetat `JMP1`. Segons la documentació de Libreboot, curtcircuitar-lo desactiva la
protecció de la memòria flaix.

<p align="center">
  <img src="../images/jumper_posicio.jpg" width="380" alt="Placa del 3050 Micro amb un requadre vermell que marca els pins on ha d'anar el jumper de servei">
  <img src="../images/jumper_posat.jpg" width="380" alt="Placa del 3050 Micro amb el jumper de servei ja posat, marcat amb una fletxa vermella">
</p>

A l'esquerra, la posició on cal posar-lo (requadre vermell); a la dreta, el jumper de color negre ja posat (marcat amb una fletxa vermella). Després torna a endollar l'equip.

## Pas 6 — Habilitar l'accés a la memòria flaix des de Linux

`flashprog` necessita accés a `/dev/mem`, per això cal `iomem=relaxed` al nucli:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.bak-uefi
sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="quiet"/GRUB_CMDLINE_LINUX_DEFAULT="quiet iomem=relaxed"/' /etc/default/grub
sudo update-grub
sudo grep -c "iomem=relaxed" /boot/grub/grub.cfg
sudo reboot
```

El `sed` només funciona si la línia és exactament `GRUB_CMDLINE_LINUX_DEFAULT="quiet"`;
revisa el teu fitxer. El `grep -c` ha de donar més de 0 **abans** de reiniciar. Després,
`cat /proc/cmdline` ha de mostrar el paràmetre.

## Pas 7 — Detectar el xip i comprovar els registres

Primer, només detectar el xip (no llegeix ni escriu):

```bash
sudo ~/lbmk/elf/flashprog/flashprog -p internal
```

Va trobar el xip de 16.384 kB i va dir `The Flash Descriptor Override Strap-Pin is set`, la
confirmació que el jumper fa efecte. Si no ho diu, **no continuïs**.

**No vaig repetir la còpia de seguretat**: ja tenia les de la guia BIOS (tres lectures de la
BIOS de Dell amb el mateix hash, i una del Libreboot 26.01rev1 instal·lat), guardades fora de
l'equip. Si no les tens, fes-les ara tal com es descriu a la guia BIOS, pas 7, **abans de
continuar**: són el teu únic camí de retorn.

Abans d'escriure, vaig mirar els registres de protecció:

```bash
sudo ~/lbmk/elf/flashprog/flashprog -p internal -VV > ~/flashprog_VV_uefi.log 2>&1
grep -nE "BIOS_CNTL|PR[0-4]|GPR0|FRAP|FREG" ~/flashprog_VV_uefi.log
```

Amb Libreboot ja instal·lat, el `BIOS_CNTL` valia `0x8b` (BIOS Lock Enable activat) i
`flashprog` va avisar `Setting BIOS Control at 0xdc from 0x8b to 0x89 failed`. Això no va
impedir l'escriptura. Les regions seguien en lectura i escriptura (`FRAP = 0xffff`),
`PR0`–`PR4` i `GPR0` com a `unused`, i l'*Override Strap-Pin* seguia actiu.

## Pas 8 — Gravar el microprogramari

Dins de `tmux`, perquè una caiguda de la sessió no talli l'escriptura:

```bash
tmux new -s flash
sha256sum ~/rom_uefi/bin/dell_optiplex_3050_micro_16mb/uefi_edk2_dell_optiplex_3050_micro_16mb_libgfxinit_corebootfb.rom
```

El hash ha de coincidir amb el del pas 4. Si coincideix:

```bash
sudo ~/lbmk/elf/flashprog/flashprog -p internal -w ~/rom_uefi/bin/dell_optiplex_3050_micro_16mb/uefi_edk2_dell_optiplex_3050_micro_16mb_libgfxinit_corebootfb.rom 2>&1 | tee ~/flash_write_uefi.log
```

Va acabar amb:

```text
Reading old flash chip contents... done.
Erasing and writing flash chip... Erase/write done.
Verifying flash... VERIFIED.
```

> Si no surt `VERIFIED`, **no apaguis, no desendollis i no reiniciïs**: mentre l'equip
> continuï encès, l'escriptura es pot tornar a intentar.

Un cop verificat, vaig fer `sync` i vaig **desendollar el cable** en lloc d'apagar des del
sistema, igual que a la guia BIOS, per precaució. Després vaig tornar a endollar i encendre
amb el monitor per HDMI.

## Pas 9 — Primera arrencada i verificació

El Debian que ja hi havia (UEFI, amb partició EFI) va arrencar sol, sense reinstal·lar res.
Segons la documentació de Libreboot, amb `Esc` durant l'arrencada s'obre el menú d'EDK2, i
la disposició de teclat per defecte és UK QWERTY (jo no ho vaig comprovar). Per confirmar
el firmware actiu:

```bash
sudo dmidecode -t bios | head -8
sudo dmesg | grep -i "EFI v"
ls /sys/firmware/efi
sudo efibootmgr
mokutil --sb-state
sudo dmesg | grep -iE "nvme" | tail -20
for c in /sys/class/drm/card*-*; do echo "$c: $(cat $c/status)"; done
aplay -l
```

```text
Vendor: coreboot
Version: libreboot 26.11rev4
ROM Size: 16 MB
efi: EFI v2.7 by EDK II
```

`dmidecode` ja mostra la versió de Libreboot (a la guia BIOS mostrava la de coreboot).
`efibootmgr` va llistar, entre d'altres, `Enter Setup`, una entrada del disc NVMe creada
automàticament, `UEFI Shell`, `iPXE Network Boot` i l'entrada `debian`
(`\EFI\debian\shimx64.efi`). El Secure Boot continuava desactivat.

El disc NVMe va aparèixer muntat en lectura i escriptura, sense missatges de desconnexió.
El port HDMI estava detectat (`connected`) amb el monitor endollat; els altres dos
(`DP-1` i `HDMI-A-2`) apareixien com a `disconnected` perquè no hi havia res connectat.
`aplay -l` va mostrar la targeta analògica i tres dispositius HDMI, i la reproducció
d'àudio per HDMI funciona. La suspensió també funciona.

## Pas 10 — Neteja

Un cop comprovat que tot funciona, vaig treure els canvis temporals:

```bash
sudo sed -i 's/ iomem=relaxed//' /etc/default/grub
sudo update-grub
sudo grep -c "iomem=relaxed" /boot/grub/grub.cfg
```

L'últim ha de donar `0`. Després de reiniciar, `cat /proc/cmdline` ja no ha de mostrar el
paràmetre. Finalment, amb l'equip desendollat, vaig treure el jumper de servei. Des del
sistema no es pot saber si el jumper és posat (`flashprog` necessita `iomem=relaxed` per
llegir-ne l'estat); si després no pots gravar internament, torna'l a posar.

## Resultat

L'equip arrenca amb Libreboot 26.11rev4 (coreboot amb EDK2 UEFI) amb la CPU original,
confirmat amb `dmidecode` → `libreboot 26.11rev4` i `EFI v2.7 by EDK II`. Debian arrenca per
si sol en mode UEFI. El disc NVMe, la sortida HDMI, l'àudio per HDMI i la suspensió
funcionen. No vaig necessitar cap procediment de recuperació.

## Problemes que vaig trobar

- **La compilació falla amb `ACABAT codi=1` (`LvglPkg`):** al log hi havia un error en fer
  `git reset --hard 659b5024…` dins de `LvglPkg`, amb el missatge `Could not parse object`.
  `lbmk` va clonar el repositori des de GitHub (`MrChromebox/LvglPkg`), però el commit que
  demana ja no hi és (la branca `main` s'havia mogut), i no va provar l'alternativa. Vaig
  comprovar amb dos clons de prova que **GitHub no té aquest commit i el mirall de Codeberg
  sí**. La solució és intercanviar `subgit` i `subgit_bkup` al fitxer de configuració perquè
  provi primer Codeberg:

  ```bash
  cd ~/lbmk_uefi
  F=config/submodule/edk2_fs_drivers/default/edk2_module_LvglPkg/module.cfg
  cp "$F" ~/module.cfg.orig
  nano "$F"
  ```

  Contingut final del fitxer:

  ```text
  subgit="https://codeberg.org/libreboot/LvglPkg.git"
  subgit_bkup="https://github.com/MrChromebox/LvglPkg.git"
  subhash="659b502401d9439443dc636acb10ca711afe8bc5"
  ```

  Després vaig tornar a llançar la compilació i va acabar amb codi 0. És una **modificació
  local**: a la branca `origin/master` el commit fixat era el mateix, així que no vaig
  trobar cap arreglat oficial. Pot ser que en versions posteriors ja no calgui.
- **`config/coreboot` no existeix:** a la 26.11rev4 els targets són a
  `config/module/coreboot/<nom_del_target>/`, no on els buscava per la guia BIOS.
- **`Run this first: git config --global user.name`, `lock` de només lectura i `iomem=relaxed`
  sense efecte:** els mateixos problemes que a la guia BIOS, amb la mateixa solució.

## Limitacions conegudes

- **Camí no provat des de la BIOS de Dell.** Vaig anar de Libreboot 26.01rev1 a 26.11rev4.
  No sé si el camí directe des de la BIOS original funciona igual.
- **DisplayPort no comprovat amb aquest firmware.** Només he provat HDMI. Amb la versió BIOS,
  HDMI i DisplayPort funcionaven. El `DP-1` apareix com a `disconnected` simplement perquè
  no hi havia res endollat.
- **L'ME continua present.** La regió de l'ME té 362.523 bytes que no són `0xFF`, igual que
  a la guia BIOS; no he comprovat el bit HAP d'aquesta ROM.
- **No he comprovat que el payload que s'arrenca sigui l'EDK2 llegint la ROM.** Ho dedueixo
  del nom de la ROM i de `EFI v2.7 by EDK II` al `dmesg`.
- **El nom antic del target** (`dell3050micro_vfsp_16mb`) no l'he provat a la 26.11rev4.
- **Secure Boot:** continua desactivat, no he provat d'activar-lo amb EDK2.
- **Avís de `i915` al `dmesg`:** `Not enough lanes (0) for DP on [ENCODER:… DDI E/PHY E]`,
  amb una traça del nucli. És el mateix avís que a la versió BIOS; no atura l'arrencada i no
  n'he investigat l'origen.
- **No sé què canvia la `26.11rev4`** respecte de les revisions anteriors de la 26.11 per a
  aquesta placa.

## Reconeixement

Aquest procés l'he fet amb l'ajuda de la IA, tant per investigar
prèviament la viabilitat de la versió UEFI en aquest model com per guiar-me pas a pas i
interpretar els missatges i errors que anaven sortint. Totes les comandes i decisions
finals les he executat jo directament al meu dispositiu.

He fet això com a exercici propi d'aprenentatge i ho publico per ajudar altres persones
que els pugui interessar fer aquest procés.

## Referències

- [Libreboot — pàgina oficial](https://libreboot.org)
- [Libreboot 26.11 «Rubber Duck» — anunci de la versió](https://libreboot.org/news/libreboot2611.html)
- [Libreboot — el payload EDK2 UEFI](https://libreboot.org/docs/install/edk2.html)
- [Libreboot — instal·lació al Dell OptiPlex 3050 Micro](https://libreboot.org/docs/install/dell3050.html)
- [Libreboot — instal·lació i noms de les imatges](https://libreboot.org/docs/install/)
- [Libreboot — tornar a afegir payloads antics (GRUB, SeaBIOS)](https://libreboot.org/docs/install/legacy.html)
- [Libreboot — compilar des del codi font](https://libreboot.org/docs/build/)
- [lbmk — Codeberg](https://codeberg.org/libreboot/lbmk)
- [LvglPkg — Codeberg](https://codeberg.org/libreboot/LvglPkg)
- [deguard — Codeberg](https://codeberg.org/libreboot/deguard)
