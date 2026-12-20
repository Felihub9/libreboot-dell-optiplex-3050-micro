# Libreboot en un Dell OptiPlex 3050 Micro: gravació interna, versions BIOS i UEFI

Aquest repositori documenta, pas a pas, el procés real que vaig seguir per instal·lar
[Libreboot](https://libreboot.org) (firmware lliure basat en coreboot) en un Dell OptiPlex
3050 Micro de segona mà, gravant-hi el microprogramari des de Debian amb el jumper de
servei de la placa, **sense fer servir cap programador extern**.

Hi ha **dues guies**, una per cada versió de Libreboot que he instal·lat al mateix equip.

## Motivació i context

No volia telemetria de cap tipus, ni la de l'Intel ME ni la del firmware propietari del
fabricant. Després d'investigar quines plaques són compatibles amb Libreboot, el 3050 Micro
em va semblar que era la que encaixava millor per a mi.

Tot el que hi ha aquí ho vaig fer en un sol dispositiu real, com a exercici d'aprenentatge, i
ho publico perquè pugui servir de guia a altres persones.

## Quina guia triar

| | [Guia BIOS](docs/guia_bios_seagrub_26.01rev1.md) | [Guia UEFI](docs/guia_uefi_edk2_26.11rev4.md) |
|---|---|---|
| **Versió de Libreboot** | 26.01rev1 | 26.11rev4 |
| **Mode d'arrencada** | BIOS (SeaBIOS) | UEFI (EDK2) |
| **Payload** | `seagrub` (GRUB sobre SeaBIOS) | EDK2 |
| **Punt de partida** | BIOS original de Dell | Libreboot 26.01rev1 ja instal·lat |
| **Target de `lbmk`** | `dell3050micro_vfsp_16mb` | `dell_optiplex_3050_micro_16mb` |
| **Resultat de la compilació** | 33 imatges `.rom` | un paquet comprimit amb una sola ROM |
| **NVMe** | Funciona | Funciona |
| **HDMI i àudio per HDMI** | Funcionen | Funcionen |
| **DisplayPort** | Funciona | Funciona |
| **Suspensió** | Funciona | Funciona |
| **Estat** | Versió històrica | La més recent |

**Si comences ara**, la guia UEFI és la de la versió més recent. Segons la web de Libreboot,
a partir de la 26.11 GRUB i SeaBIOS ja no s'inclouen a la majoria de plaques. Tingues en
compte que, de moment, **només he fet el camí BIOS → UEFI**: no he provat d'anar directament
des de la BIOS original de Dell a la versió UEFI. La guia BIOS continua sent vàlida per a la
versió 26.01rev1 i té el camí des de la BIOS de Dell provat de cap a peus.

## ⚠️ Avís important

- **Vaig gravar el microprogramari sense programador extern.** No tenia el clip SOIC-8, si
  la gravació hagués fallat, no hauria pogut recuperar l'equip. És recomanable comprar-lo i
  provar el programador **abans** d'escriure res.
- Gravar el microprogramari **pot deixar l'equip inutilitzable**.
- **No gravis mai una imatge de *release* sense injectar-hi els fitxers del fabricant.**
  Les guies expliquen com compilar-la amb `lbmk`.
- Fes còpia del firmware original, comprova-la i guarda-la **fora de l'equip**. És un volcat
  complet de la teva flash: **no la pugis a cap lloc públic**.
- **L'Intel ME queda retallat, no eliminat.** Si el teu objectiu és el mateix que el meu,
  tingues-ho present.
- Procés fet en una sola unitat; en altres pot variar.

## Equip utilitzat

- Dell OptiPlex 3050 Micro (placa `0JP3NX`), xipset Intel B250.
- CPU Intel Core i5-6400T (Skylake, 4 nuclis), 2 × 16 GB DDR4, SSD NVMe de 500 GB.
- Debian 13 "Trixie" amb XFCE (kernel 6.12), en mode UEFI i amb Secure Boot desactivat.

## Estructura del repositori

```text
.
├── README.md                              ← aquest índex
├── LICENSE                                ← llicència (CC BY-NC-SA 4.0)
├── docs/
│   ├── guia_bios_seagrub_26.01rev1.md     ← guia de la versió BIOS (històrica)
│   └── guia_uefi_edk2_26.11rev4.md        ← guia de la versió UEFI
└── images/
    ├── jumper_posicio.jpg                 ← posició del jumper de servei
    └── jumper_posat.jpg                   ← jumper ja posat
```

Les dues fotos són les mateixes per a les dues guies, perquè la placa és la mateixa.

## Llicència

Els textos i les fotos d'aquest repositori es distribueixen sota la llicència
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): pots copiar-los i adaptar-los
citant-ne l'autoria, **no se'n pot fer ús comercial** i les adaptacions s'han de compartir amb la
mateixa llicència. Vegeu el fitxer [`LICENSE`](LICENSE). Només cobreix el contingut original d'aquest
repositori, no les obres de tercers que s'hi esmenten o s'hi enllacen (Libreboot, coreboot, flashprog,
deguard…), que tenen les seves pròpies llicències.

*Reserva de drets: no autoritzo l'ús dels textos i les fotos d'aquest repositori per entrenar models d'intel·ligència artificial.*

## Reconeixement

Aquest procés l'he fet amb l'ajuda de la IA, tant per investigar
prèviament la viabilitat de la gravació interna en aquest model com per guiar-me pas a pas i
interpretar els missatges i errors que anaven sortint. Totes les comandes i decisions
finals les he executat jo directament al meu dispositiu.

## Referències

- [Libreboot — pàgina oficial](https://libreboot.org)
- [Libreboot — instal·lació al Dell OptiPlex 3050 Micro](https://libreboot.org/docs/install/dell3050.html)
- [Libreboot — instal·lació i noms de les imatges](https://libreboot.org/docs/install/)
- [Libreboot 26.11 «Rubber Duck» — anunci de la versió](https://libreboot.org/news/libreboot2611.html)
- [lbmk — Codeberg](https://codeberg.org/libreboot/lbmk)
- [deguard — Codeberg](https://codeberg.org/libreboot/deguard)
