# Original MAME ROM audit — 2026-12-10

Canonical merged archive `roms/original/gorf.zip`; archive SHA-1 `520bff4662f3bd229c0cff583a814a7c4cd4e80b`. All 22 local ZIP members decompressed and CRC32/size verified. SHA-1 calculated from original decompressed bytes (not independently compared to MAME driver in this pass). Expanded printable dictionary scan with masks $7F/$1F, any entry opcode, constant predecessor displacement, decreasing physical offsets. No build/MAME execution. Original bytes preserved.

| Member | CRC32 | SHA-1 | Sum mod 256 | Longest candidate chain |
|---|---|---|---|---:|
| gorf-a.bin | 5b348321 | 76e2e3ad1a66755f1a369167fdb157690fd44a52 | ff | 3 |
| gorf-b.bin | 62d6de77 | 2601faf12d0ab4972c5535ffd722b03ecd8c097c | ff | 3 |
| gorf-c.bin | 1d3bc9c9 | 0b363a71d7585a4828e08668ebb2999c55e02721 | ff | 0 |
| gorf-d.bin | 70046e56 | 392214cc6ed4155bfe022d36f0f86c2594a5ab57 | ff | 4 |
| gorf-e.bin | 2d456eb5 | 720fb8b48e20c1fc281d8804259016c3c5364a07 | ff | 0 |
| gorf-f.bin | f7e4e155 | 9c9d6d3bfee6556dc7a01de81d6148dd02f04fc9 | ff | 0 |
| gorf-g.bin | 4e2bd9b9 | 9edccceea5af015275582553ed238c40c73d8f4f | ff | 0 |
| gorf-h.bin | fe7b863d | 5aa8d824814ee1c30eaf0044da78d3aa8220dcaa | ff | 0 |
| gorfirec/a.bin | 97cb4a6a | efdae9a437c665fb861665a38c6cb13fd848ad91 | ff | 3 |
| gorfirec/b.bin | e35701c0 | 30794aa97e1ec1c949f74e20a830224e1b5ae8b8 | 13 | 0 |
| gorfirec/c.bin | 16b0638b | 65e1e2e4df80140976915e0982ce3219b14beece | ff | 0 |
| gorfirec/d.bin | 0dccdfc4 | f55217e98169df41b8906f880ac78a2d0d56f68a | be | 3 |
| gorfirec/e.bin | 8e82804b | 24250edb30efa63c80514629c86c9372b7ca3020 | ff | 0 |
| gorfirec/f.bin | 715fb4d9 | c9f33162093e6ed7e3cb6bb716419e5bc43c0381 | ff | 0 |
| gorfirec/g.bin | fb5b7131 | 865ec4f912418f08ff08910ddd61ac7ebd7b30d5 | 39 | 0 |
| gorfirec/h.bin | 578ade88 | 78a27e08aeef7acb648ab9db62a3e87720792aff | fc | 0 |
| gorfpgm1/873b.x2 | 257236f8 | d1e8555fe5e6705ef88535bcd6071d1072b01386 | ff | 3 |
| gorfpgm1/873d.x4 | b5e821dc | 152840e353d567cbf5a86206dde70e5b64b27236 | ff | 3 |
| gorfpgm1/873g.x7 | 8a066456 | f64bcdadbc62566b55573039b03baf5358e24a36 | ff | 0 |
| gorfpgm1/873h.x8 | 56d40c7c | c7c9a618d9438a76121972ac029ad7036bcf8c6f | ff | 0 |
| gorfpgm1f/french_gorf.x11 | 759d7f66 | 339b719fc1ffe3c2be49fbd5cf562d06134abadc | 39 | 3 |
| gorfpgm1g/german.x11 | 3a3dbdcb | e20895d41d66d1a23cc445e4ae4628b16ebf83f2 | cc | 3 |

## Scan details

```json
[
  {
    "name": "gorf-a.bin",
    "sha1": "76e2e3ad1a66755f1a369167fdb157690fd44a52",
    "crc": "5b348321",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "cfa2",
      "len": 3,
      "names": [
        "!",
        "x",
        "}"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "0b12",
        "~ysmhb\\VPJD>82,&"
      ]
    ]
  },
  {
    "name": "gorf-b.bin",
    "sha1": "2601faf12d0ab4972c5535ffd722b03ecd8c097c",
    "crc": "62d6de77",
    "sum": "ff",
    "chain": {
      "mask": 127,
      "base": "1aa6",
      "len": 3,
      "names": [
        "uk]i",
        "uk]i",
        "5k])"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorf-c.bin",
    "sha1": "0b363a71d7585a4828e08668ebb2999c55e02721",
    "crc": "1d3bc9c9",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorf-d.bin",
    "sha1": "392214cc6ed4155bfe022d36f0f86c2594a5ab57",
    "crc": "70046e56",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "4406",
      "len": 4,
      "names": [
        "SERVE",
        "C",
        "F#F",
        "U2"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "0c4c",
        "7<F#F#F#F#F#&N<\""
      ],
      [
        "0d0c",
        "INSERT ADDITIONAL COIN"
      ],
      [
        "0d23",
        "SELECT 1 PLAYER GAME"
      ],
      [
        "0d3b",
        "SELECT 1 OR 2 PLAYER GAME"
      ],
      [
        "0d55",
        "FOR 2 PLAYER GAME"
      ],
      [
        "0d67",
        "OR FOR EXTRA SHIPS"
      ],
      [
        "0d7a",
        "WITH EXTRA SHIPS"
      ],
      [
        "0da2",
        "EMPIRE HAS ATTACKED"
      ],
      [
        "0db6",
        "YOUR ASSIGNMENT IS TO"
      ],
      [
        "0dcc",
        "REPEL THE INVASION AND"
      ],
      [
        "0de3",
        "LAUNCH A COUNTERATTACK"
      ],
      [
        "0e12",
        "HOSTILE SPACECRAFT"
      ],
      [
        "0e25",
        "AS YOU JOURNEY TOWARD"
      ],
      [
        "0e3b",
        "A DRAMATIC CONFRONTATION"
      ],
      [
        "0e54",
        "WITH THE ENEMY FLAG SHIP"
      ]
    ]
  },
  {
    "name": "gorf-e.bin",
    "sha1": "720fb8b48e20c1fc281d8804259016c3c5364a07",
    "crc": "2d456eb5",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorf-f.bin",
    "sha1": "9c9d6d3bfee6556dc7a01de81d6148dd02f04fc9",
    "crc": "f7e4e155",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorf-g.bin",
    "sha1": "9edccceea5af015275582553ed238c40c73d8f4f",
    "crc": "4e2bd9b9",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorf-h.bin",
    "sha1": "5aa8d824814ee1c30eaf0044da78d3aa8220dcaa",
    "crc": "fe7b863d",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff6",
        "bytes": "bf b3 b9 e2 03 eb bf 00 b9 5c b3 2d bf 61 00 47 4f 52 46 00 44 4e 41 00 02 24 81 4a 46 ff"
      }
    ],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfirec/a.bin",
    "sha1": "efdae9a437c665fb861665a38c6cb13fd848ad91",
    "crc": "97cb4a6a",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "cfa2",
      "len": 3,
      "names": [
        "!",
        "x",
        "}"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "0b24",
        "~ysmhb\\VPJD>82,&"
      ]
    ]
  },
  {
    "name": "gorfirec/b.bin",
    "sha1": "30794aa97e1ec1c949f74e20a830224e1b5ae8b8",
    "crc": "e35701c0",
    "sum": "13",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfirec/c.bin",
    "sha1": "65e1e2e4df80140976915e0982ce3219b14beece",
    "crc": "16b0638b",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfirec/d.bin",
    "sha1": "f55217e98169df41b8906f880ac78a2d0d56f68a",
    "crc": "0dccdfc4",
    "sum": "be",
    "chain": {
      "mask": 31,
      "base": "46b0",
      "len": 3,
      "names": [
        "N",
        "T",
        "W#&"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [
      [
        "0fd2",
        46,
        "ff"
      ]
    ],
    "texts": [
      [
        "029a",
        "42?2?2H2Q2Z2c2l2u2="
      ],
      [
        "0d13",
        "INSERTA OTRA MONEDA   "
      ],
      [
        "0d2a",
        "PULSA 1 JUGADOR     "
      ],
      [
        "0d42",
        "PULSA 1 O 2 JUGADORES    "
      ],
      [
        "0d5c",
        "PARA 2 JUGADORES "
      ],
      [
        "0d6e",
        "O PARA NAVES EXTRA"
      ],
      [
        "0d81",
        "CON NAVE EXTRA  "
      ],
      [
        "0da9",
        "ATACARA EL IMPERIO "
      ],
      [
        "0dbd",
        "TU DIFICIL MISION ES "
      ],
      [
        "0dd3",
        "REPELER ESTA INVASION "
      ],
      [
        "0dea",
        " CONTRAATACANDO PODRAS"
      ],
      [
        "0e19",
        "CONFRONTACION CON "
      ],
      [
        "0e2c",
        " LA ESCUADRA ENEMIGA "
      ],
      [
        "0e42",
        "DEFENDER NUESTRO SISTEMA"
      ],
      [
        "0e5b",
        "       PLANETARIO       "
      ]
    ]
  },
  {
    "name": "gorfirec/e.bin",
    "sha1": "24250edb30efa63c80514629c86c9372b7ca3020",
    "crc": "8e82804b",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfirec/f.bin",
    "sha1": "c9f33162093e6ed7e3cb6bb716419e5bc43c0381",
    "crc": "715fb4d9",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfirec/g.bin",
    "sha1": "865ec4f912418f08ff08910ddd61ac7ebd7b30d5",
    "crc": "fb5b7131",
    "sum": "39",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfirec/h.bin",
    "sha1": "78a27e08aeef7acb648ab9db62a3e87720792aff",
    "crc": "578ade88",
    "sum": "fc",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff9",
        "bytes": "bf fc b8 c5 b2 2a bf 61 00 ff ff ff ff ff ff 47 4f 52 46 00 44 4e 41 00 10 10 80"
      }
    ],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfpgm1/873b.x2",
    "sha1": "d1e8555fe5e6705ef88535bcd6071d1072b01386",
    "crc": "257236f8",
    "sum": "ff",
    "chain": {
      "mask": 127,
      "base": "1a93",
      "len": 3,
      "names": [
        "uk]i",
        "uk]i",
        "5k])"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfpgm1/873d.x4",
    "sha1": "152840e353d567cbf5a86206dde70e5b64b27236",
    "crc": "b5e821dc",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "3851",
      "len": 3,
      "names": [
        "D",
        "OVER",
        "GAME"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [
      [
        "0fd2",
        46,
        "ff"
      ]
    ],
    "texts": [
      [
        "029a",
        "42?2?2H2Q2Z2c2l2u2="
      ],
      [
        "0d13",
        "INSERT ADDITIONAL COIN"
      ],
      [
        "0d2a",
        "SELECT 1 PLAYER GAME"
      ],
      [
        "0d42",
        "SELECT 1 OR 2 PLAYER GAME"
      ],
      [
        "0d5c",
        "FOR 2 PLAYER GAME"
      ],
      [
        "0d6e",
        "OR FOR EXTRA SHIPS"
      ],
      [
        "0d81",
        "WITH EXTRA SHIPS"
      ],
      [
        "0da9",
        "EMPIRE HAS ATTACKED"
      ],
      [
        "0dbd",
        "YOUR ASSIGNMENT IS TO"
      ],
      [
        "0dd3",
        "REPEL THE INVASION AND"
      ],
      [
        "0dea",
        "LAUNCH A COUNTERATTACK"
      ],
      [
        "0e19",
        "HOSTILE SPACECRAFT"
      ],
      [
        "0e2c",
        "AS YOU JOURNEY TOWARD"
      ],
      [
        "0e42",
        "A DRAMATIC CONFRONTATION"
      ],
      [
        "0e5b",
        "WITH THE ENEMY FLAG SHIP"
      ]
    ]
  },
  {
    "name": "gorfpgm1/873g.x7",
    "sha1": "f64bcdadbc62566b55573039b03baf5358e24a36",
    "crc": "8a066456",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfpgm1/873h.x8",
    "sha1": "c7c9a618d9438a76121972ac029ad7036bcf8c6f",
    "crc": "56d40c7c",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff9",
        "bytes": "bf fc b8 c5 b2 2a bf 61 00 ff ff ff ff ff ff 47 4f 52 46 00 44 4e 41 00 10 10 80"
      }
    ],
    "fills": [],
    "texts": []
  },
  {
    "name": "gorfpgm1f/french_gorf.x11",
    "sha1": "339b719fc1ffe3c2be49fbd5cf562d06134abadc",
    "crc": "759d7f66",
    "sum": "39",
    "chain": {
      "mask": 31,
      "base": "4fcf",
      "len": 3,
      "names": [
        "N",
        "R",
        "SUPPLEMENTAIRE"
      ]
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff9",
        "bytes": "ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 47 4f 52 46 00 44 4e 41 00 12 15 80"
      }
    ],
    "fills": [
      [
        "076f",
        2180,
        "ff"
      ]
    ],
    "texts": [
      [
        "0043",
        "DEPOSER UN JETON"
      ],
      [
        "0063",
        "SELECTIONNER UN JEU"
      ],
      [
        "0087",
        "OU POUR DES VAISSEAUX"
      ],
      [
        "00a6",
        "A 1 OU 2 PARTICIPANTS"
      ],
      [
        "00c5",
        "DES DEMONS ROBOTS GORFIENS"
      ],
      [
        "00ea",
        "VOTRE DEVOIR EST DE"
      ],
      [
        "00fe",
        "REPOUSSER L INVASION ET DE"
      ],
      [
        "0119",
        "LANCER UNE CONTRE ATTAQUE"
      ],
      [
        "013f",
        "VOUS MESURER A DIFFERENTS"
      ],
      [
        "0159",
        "VAISSEAUX ENNEMIS SUR VOTRE"
      ],
      [
        "0175",
        "ROUTE VERS LA SUPREME"
      ],
      [
        "018b",
        "CONFRONTATION AVEC"
      ],
      [
        "019e",
        "LE VAISSEAU AMIRAL ENNEMI"
      ],
      [
        "01b8",
        "LES HAUTS RESULTATS"
      ],
      [
        "0201",
        "BATAILLES ASTRALES"
      ]
    ]
  },
  {
    "name": "gorfpgm1g/german.x11",
    "sha1": "e20895d41d66d1a23cc445e4ae4628b16ebf83f2",
    "crc": "3a3dbdcb",
    "sum": "cc",
    "chain": {
      "mask": 127,
      "base": "1a38",
      "len": 3,
      "names": [
        "+",
        "uk]J",
        "SIND"
      ]
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff9",
        "bytes": "ff ff ff ff ff ff ff ff ff ff ff ff ff 00 00 47 4f 52 46 00 44 4e 41 00 12 15 80"
      }
    ],
    "fills": [
      [
        "07b0",
        2114,
        "ff"
      ]
    ],
    "texts": [
      [
        "0044",
        "ZUSAETZLICHE MUENZEN"
      ],
      [
        "0059",
        "ZUSAETZLICHE MUENZEN EIN"
      ],
      [
        "0072",
        "WAEHLEN SIE EINEN SPIELER"
      ],
      [
        "009c",
        "FUER ZWEI SPIELER ODER"
      ],
      [
        "00b3",
        "FUER ZUSAETZLICHE SCHIFFE"
      ],
      [
        "00d9",
        "DIE GORF ROBOTER"
      ],
      [
        "00f5",
        "IHRE AUFGABE IST"
      ],
      [
        "0106",
        "DIE INVASION ABZUSCHLAGEN"
      ],
      [
        "0120",
        "UND EINEN GEGENANGRIFF"
      ],
      [
        "0154",
        "ZUM DRAMATISCHEN KAMPF MIT"
      ],
      [
        "016f",
        "DEM FEINDLICHEN FLAGSCHIFF"
      ],
      [
        "0196",
        "FEINDLICHE RAUMSCHIFFE"
      ],
      [
        "01b8",
        "DIE HOECHSTERGEBNISSE"
      ],
      [
        "026d",
        "EIN ODER ZWEI SPIELER"
      ],
      [
        "0283",
        "FUER ZWEI SPIELER"
      ]
    ]
  }
]
```

## Canonical standalone sets (supersedes merged archive location above)

Original uploaded merged archive SHA-1 520bff4662f3bd229c0cff583a814a7c4cd4e80b, Git blob dac4a17e3a6c61df1d5416406cddd329aabeafac. Historical member scan above describes that input. Repacked by exact MAME 0.289 ROM_LOAD names and SHA-1 from https://github.com/mamedev/mame/blob/mame0289/src/mame/bally/astrocde.cpp; compressed payloads retained, all 42 output members independently decompressed and CRC/size/SHA-1 matched to driver. All 22 input members also match driver. Five incorrect duplicate archive paths removed from reconciled PR tree. Original payloads unchanged. MAME execution/verifyroms CLI not run.

| Archive | Members | Bytes | Archive SHA-1 |
|---|---:|---:|---|
| gorf.zip | 8 | 24300 | b4de1fc5c0908015f5bba643886bb597496185a4 |
| gorfpgm1.zip | 8 | 24019 | e94aeab9e96b6c92c4025bfc2e47d175b1b1c6cf |
| gorfpgm1f.zip | 9 | 25501 | e055856513488ec0b6ecb9152d17e4d4c9e5f73b |
| gorfpgm1g.zip | 9 | 25555 | a3aa835dcf6d65d39ac922e4f46de0090f62bc4e |
| gorfirec.zip | 8 | 23900 | 804e2a064d6a68efa3df69818f8198d0dc90006a |
