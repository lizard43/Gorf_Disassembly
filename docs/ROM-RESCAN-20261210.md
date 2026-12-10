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

## Original development disk exact-match sweep

All 22 merged input members CRC-verified again. Original WB research/gorf-recovery/gorf-original.dnaimg 316416 bytes. Indexed every 16-byte disk window with >=5 distinct values; every ROM offset tested; extend all matching seeds rightward, omit left-extendable duplicates. Coverage is union of matching ROM bytes, not proof of active execution or residue. Offsets hex, block one-based physical 1024-byte grouping. Results:
```json
[
  {
    "name": "gorf-a.bin",
    "covered": 1264,
    "matches": 32,
    "top": [
      {
        "rom": "76a",
        "disk": "42a3e",
        "len": 468,
        "block": 267
      },
      {
        "rom": "ae8",
        "disk": "48128",
        "len": 64,
        "block": 289
      },
      {
        "rom": "720",
        "disk": "429d2",
        "len": 54,
        "block": 267
      },
      {
        "rom": "6d3",
        "disk": "4296a",
        "len": 48,
        "block": 267
      },
      {
        "rom": "51c",
        "disk": "42513",
        "len": 40,
        "block": 266
      },
      {
        "rom": "e8e",
        "disk": "4875f",
        "len": 39,
        "block": 290
      },
      {
        "rom": "5c2",
        "disk": "42740",
        "len": 34,
        "block": 266
      },
      {
        "rom": "bf1",
        "disk": "4831b",
        "len": 34,
        "block": 289
      },
      {
        "rom": "ca5",
        "disk": "48488",
        "len": 31,
        "block": 290
      },
      {
        "rom": "9e2",
        "disk": "42d30",
        "len": 26,
        "block": 268
      },
      {
        "rom": "244",
        "disk": "e23",
        "len": 25,
        "block": 4
      },
      {
        "rom": "93e",
        "disk": "42c22",
        "len": 25,
        "block": 268
      }
    ]
  },
  {
    "name": "gorf-b.bin",
    "covered": 955,
    "matches": 35,
    "top": [
      {
        "rom": "cb5",
        "disk": "49ec1",
        "len": 71,
        "block": 296
      },
      {
        "rom": "de7",
        "disk": "42f17",
        "len": 59,
        "block": 268
      },
      {
        "rom": "db3",
        "disk": "42ee3",
        "len": 50,
        "block": 268
      },
      {
        "rom": "20a",
        "disk": "48d7c",
        "len": 36,
        "block": 292
      },
      {
        "rom": "b94",
        "disk": "49ca7",
        "len": 36,
        "block": 296
      },
      {
        "rom": "63b",
        "disk": "49465",
        "len": 34,
        "block": 294
      },
      {
        "rom": "2db",
        "disk": "48f17",
        "len": 33,
        "block": 292
      },
      {
        "rom": "1a8",
        "disk": "48cd4",
        "len": 31,
        "block": 292
      },
      {
        "rom": "1d7",
        "disk": "48d1f",
        "len": 31,
        "block": 292
      },
      {
        "rom": "c7d",
        "disk": "49e56",
        "len": 30,
        "block": 296
      },
      {
        "rom": "18c",
        "disk": "48cac",
        "len": 28,
        "block": 292
      },
      {
        "rom": "2b2",
        "disk": "48ed4",
        "len": 28,
        "block": 292
      }
    ]
  },
  {
    "name": "gorf-c.bin",
    "covered": 1886,
    "matches": 46,
    "top": [
      {
        "rom": "409",
        "disk": "437c5",
        "len": 140,
        "block": 270
      },
      {
        "rom": "505",
        "disk": "438dd",
        "len": 117,
        "block": 271
      },
      {
        "rom": "57a",
        "disk": "43960",
        "len": 117,
        "block": 271
      },
      {
        "rom": "495",
        "disk": "4385f",
        "len": 112,
        "block": 271
      },
      {
        "rom": "14b",
        "disk": "43400",
        "len": 81,
        "block": 270
      },
      {
        "rom": "281",
        "disk": "435a9",
        "len": 77,
        "block": 270
      },
      {
        "rom": "2ce",
        "disk": "43603",
        "len": 77,
        "block": 270
      },
      {
        "rom": "3bb",
        "disk": "4374d",
        "len": 70,
        "block": 270
      },
      {
        "rom": "71e",
        "disk": "43bb5",
        "len": 58,
        "block": 271
      },
      {
        "rom": "758",
        "disk": "43bff",
        "len": 58,
        "block": 271
      },
      {
        "rom": "228",
        "disk": "43534",
        "len": 54,
        "block": 270
      },
      {
        "rom": "b53",
        "disk": "4a964",
        "len": 53,
        "block": 299
      }
    ]
  },
  {
    "name": "gorf-d.bin",
    "covered": 1358,
    "matches": 54,
    "top": [
      {
        "rom": "d46",
        "disk": "4c800",
        "len": 471,
        "block": 307
      },
      {
        "rom": "d7b",
        "disk": "4cc00",
        "len": 418,
        "block": 308
      },
      {
        "rom": "ea0",
        "disk": "4c400",
        "len": 179,
        "block": 306
      },
      {
        "rom": "959",
        "disk": "4bce7",
        "len": 77,
        "block": 304
      },
      {
        "rom": "b5d",
        "disk": "4bfa6",
        "len": 67,
        "block": 304
      },
      {
        "rom": "b02",
        "disk": "4bf2b",
        "len": 65,
        "block": 304
      },
      {
        "rom": "8dc",
        "disk": "4bc53",
        "len": 48,
        "block": 304
      },
      {
        "rom": "ac5",
        "disk": "4bed1",
        "len": 41,
        "block": 304
      },
      {
        "rom": "a18",
        "disk": "4bdf9",
        "len": 38,
        "block": 304
      },
      {
        "rom": "762",
        "disk": "4ba4a",
        "len": 34,
        "block": 303
      },
      {
        "rom": "9c8",
        "disk": "4bd9b",
        "len": 34,
        "block": 304
      },
      {
        "rom": "793",
        "disk": "4ba7b",
        "len": 33,
        "block": 303
      }
    ]
  },
  {
    "name": "gorf-e.bin",
    "covered": 109,
    "matches": 8,
    "top": [
      {
        "rom": "ba0",
        "disk": "4cf12",
        "len": 32,
        "block": 308
      },
      {
        "rom": "ba3",
        "disk": "4cb15",
        "len": 29,
        "block": 307
      },
      {
        "rom": "c33",
        "disk": "49ed9",
        "len": 24,
        "block": 296
      },
      {
        "rom": "bfa",
        "disk": "49ec1",
        "len": 20,
        "block": 296
      },
      {
        "rom": "4a5",
        "disk": "4bc11",
        "len": 16,
        "block": 304
      },
      {
        "rom": "bcc",
        "disk": "4cb9e",
        "len": 16,
        "block": 307
      },
      {
        "rom": "bcc",
        "disk": "4cf9e",
        "len": 16,
        "block": 308
      },
      {
        "rom": "bcd",
        "disk": "4bc11",
        "len": 16,
        "block": 304
      }
    ]
  },
  {
    "name": "gorf-f.bin",
    "covered": 76,
    "matches": 4,
    "top": [
      {
        "rom": "87a",
        "disk": "4beaa",
        "len": 23,
        "block": 304
      },
      {
        "rom": "847",
        "disk": "4be79",
        "len": 19,
        "block": 304
      },
      {
        "rom": "7d9",
        "disk": "4bcd3",
        "len": 18,
        "block": 304
      },
      {
        "rom": "b60",
        "disk": "4bc11",
        "len": 16,
        "block": 304
      }
    ]
  },
  {
    "name": "gorf-g.bin",
    "covered": 34,
    "matches": 6,
    "top": [
      {
        "rom": "c",
        "disk": "4cb9e",
        "len": 16,
        "block": 307
      },
      {
        "rom": "c",
        "disk": "4cf9e",
        "len": 16,
        "block": 308
      },
      {
        "rom": "d",
        "disk": "4bc11",
        "len": 16,
        "block": 304
      },
      {
        "rom": "cbe",
        "disk": "4cb9e",
        "len": 16,
        "block": 307
      },
      {
        "rom": "cbe",
        "disk": "4cf9e",
        "len": 16,
        "block": 308
      },
      {
        "rom": "cbf",
        "disk": "4bc11",
        "len": 16,
        "block": 304
      }
    ]
  },
  {
    "name": "gorf-h.bin",
    "covered": 161,
    "matches": 6,
    "top": [
      {
        "rom": "426",
        "disk": "4c7c2",
        "len": 35,
        "block": 306
      },
      {
        "rom": "405",
        "disk": "4c794",
        "len": 33,
        "block": 306
      },
      {
        "rom": "3d4",
        "disk": "4c742",
        "len": 27,
        "block": 306
      },
      {
        "rom": "3be",
        "disk": "4c71d",
        "len": 22,
        "block": 306
      },
      {
        "rom": "3ef",
        "disk": "4c76d",
        "len": 22,
        "block": 306
      },
      {
        "rom": "a48",
        "disk": "42c25",
        "len": 22,
        "block": 268
      }
    ]
  },
  {
    "name": "gorfirec/a.bin",
    "covered": 1171,
    "matches": 29,
    "top": [
      {
        "rom": "770",
        "disk": "42a3e",
        "len": 456,
        "block": 267
      },
      {
        "rom": "afa",
        "disk": "48128",
        "len": 64,
        "block": 289
      },
      {
        "rom": "726",
        "disk": "429d2",
        "len": 54,
        "block": 267
      },
      {
        "rom": "6d9",
        "disk": "4296a",
        "len": 48,
        "block": 267
      },
      {
        "rom": "ea0",
        "disk": "4875f",
        "len": 39,
        "block": 290
      },
      {
        "rom": "5c6",
        "disk": "42740",
        "len": 34,
        "block": 266
      },
      {
        "rom": "c03",
        "disk": "4831b",
        "len": 34,
        "block": 289
      },
      {
        "rom": "cb7",
        "disk": "48488",
        "len": 31,
        "block": 290
      },
      {
        "rom": "9e0",
        "disk": "42d30",
        "len": 26,
        "block": 268
      },
      {
        "rom": "244",
        "disk": "e23",
        "len": 25,
        "block": 4
      },
      {
        "rom": "a33",
        "disk": "42db6",
        "len": 24,
        "block": 268
      },
      {
        "rom": "d8b",
        "disk": "4864a",
        "len": 24,
        "block": 290
      }
    ]
  },
  {
    "name": "gorfirec/b.bin",
    "covered": 592,
    "matches": 21,
    "top": [
      {
        "rom": "cc4",
        "disk": "49ec1",
        "len": 71,
        "block": 296
      },
      {
        "rom": "df8",
        "disk": "42f17",
        "len": 59,
        "block": 268
      },
      {
        "rom": "dc4",
        "disk": "42ee3",
        "len": 50,
        "block": 268
      },
      {
        "rom": "ba1",
        "disk": "49ca7",
        "len": 36,
        "block": 296
      },
      {
        "rom": "64e",
        "disk": "49465",
        "len": 34,
        "block": 294
      },
      {
        "rom": "c8c",
        "disk": "49e56",
        "len": 30,
        "block": 296
      },
      {
        "rom": "632",
        "disk": "4943c",
        "len": 28,
        "block": 294
      },
      {
        "rom": "fbb",
        "disk": "4bccc",
        "len": 25,
        "block": 304
      },
      {
        "rom": "acc",
        "disk": "49b16",
        "len": 24,
        "block": 295
      },
      {
        "rom": "cac",
        "disk": "49e76",
        "len": 24,
        "block": 296
      },
      {
        "rom": "bc5",
        "disk": "49cd9",
        "len": 23,
        "block": 296
      },
      {
        "rom": "367",
        "disk": "48fdd",
        "len": 22,
        "block": 292
      }
    ]
  },
  {
    "name": "gorfirec/c.bin",
    "covered": 1819,
    "matches": 43,
    "top": [
      {
        "rom": "41a",
        "disk": "437c5",
        "len": 140,
        "block": 270
      },
      {
        "rom": "516",
        "disk": "438dd",
        "len": 117,
        "block": 271
      },
      {
        "rom": "58b",
        "disk": "43960",
        "len": 117,
        "block": 271
      },
      {
        "rom": "4a6",
        "disk": "4385f",
        "len": 112,
        "block": 271
      },
      {
        "rom": "15c",
        "disk": "43400",
        "len": 81,
        "block": 270
      },
      {
        "rom": "292",
        "disk": "435a9",
        "len": 77,
        "block": 270
      },
      {
        "rom": "2df",
        "disk": "43603",
        "len": 77,
        "block": 270
      },
      {
        "rom": "3cc",
        "disk": "4374d",
        "len": 70,
        "block": 270
      },
      {
        "rom": "72f",
        "disk": "43bb5",
        "len": 58,
        "block": 271
      },
      {
        "rom": "769",
        "disk": "43bff",
        "len": 58,
        "block": 271
      },
      {
        "rom": "239",
        "disk": "43534",
        "len": 54,
        "block": 270
      },
      {
        "rom": "b94",
        "disk": "4a964",
        "len": 53,
        "block": 299
      }
    ]
  },
  {
    "name": "gorfirec/d.bin",
    "covered": 777,
    "matches": 37,
    "top": [
      {
        "rom": "9b9",
        "disk": "4bce7",
        "len": 77,
        "block": 304
      },
      {
        "rom": "bbe",
        "disk": "4bfa6",
        "len": 67,
        "block": 304
      },
      {
        "rom": "b56",
        "disk": "4bf2b",
        "len": 65,
        "block": 304
      },
      {
        "rom": "93c",
        "disk": "4bc53",
        "len": 48,
        "block": 304
      },
      {
        "rom": "b2a",
        "disk": "4bed1",
        "len": 41,
        "block": 304
      },
      {
        "rom": "a7a",
        "disk": "4bdf9",
        "len": 38,
        "block": 304
      },
      {
        "rom": "7c2",
        "disk": "4ba4a",
        "len": 34,
        "block": 303
      },
      {
        "rom": "a28",
        "disk": "4bd9b",
        "len": 34,
        "block": 304
      },
      {
        "rom": "7f3",
        "disk": "4ba7b",
        "len": 33,
        "block": 303
      },
      {
        "rom": "6fc",
        "disk": "4b8f2",
        "len": 27,
        "block": 303
      },
      {
        "rom": "99e",
        "disk": "4bccc",
        "len": 25,
        "block": 304
      },
      {
        "rom": "f87",
        "disk": "4c528",
        "len": 24,
        "block": 306
      }
    ]
  },
  {
    "name": "gorfirec/e.bin",
    "covered": 108,
    "matches": 8,
    "top": [
      {
        "rom": "bb6",
        "disk": "4cf12",
        "len": 32,
        "block": 308
      },
      {
        "rom": "bb9",
        "disk": "4cb15",
        "len": 29,
        "block": 307
      },
      {
        "rom": "c49",
        "disk": "49ed9",
        "len": 23,
        "block": 296
      },
      {
        "rom": "c10",
        "disk": "49ec1",
        "len": 20,
        "block": 296
      },
      {
        "rom": "be2",
        "disk": "4cb9e",
        "len": 17,
        "block": 307
      },
      {
        "rom": "be2",
        "disk": "4cf9e",
        "len": 17,
        "block": 308
      },
      {
        "rom": "4a5",
        "disk": "4cb9f",
        "len": 16,
        "block": 307
      },
      {
        "rom": "4a5",
        "disk": "4cf9f",
        "len": 16,
        "block": 308
      }
    ]
  },
  {
    "name": "gorfirec/f.bin",
    "covered": 93,
    "matches": 7,
    "top": [
      {
        "rom": "852",
        "disk": "4beaa",
        "len": 23,
        "block": 304
      },
      {
        "rom": "81f",
        "disk": "4be79",
        "len": 19,
        "block": 304
      },
      {
        "rom": "7b1",
        "disk": "4bcd3",
        "len": 18,
        "block": 304
      },
      {
        "rom": "f91",
        "disk": "4cb9e",
        "len": 17,
        "block": 307
      },
      {
        "rom": "f91",
        "disk": "4cf9e",
        "len": 17,
        "block": 308
      },
      {
        "rom": "af8",
        "disk": "4cb9f",
        "len": 16,
        "block": 307
      },
      {
        "rom": "af8",
        "disk": "4cf9f",
        "len": 16,
        "block": 308
      }
    ]
  },
  {
    "name": "gorfirec/g.bin",
    "covered": 17,
    "matches": 2,
    "top": [
      {
        "rom": "c13",
        "disk": "4cb9e",
        "len": 17,
        "block": 307
      },
      {
        "rom": "c13",
        "disk": "4cf9e",
        "len": 17,
        "block": 308
      }
    ]
  },
  {
    "name": "gorfirec/h.bin",
    "covered": 0,
    "matches": 0,
    "top": []
  },
  {
    "name": "gorfpgm1/873b.x2",
    "covered": 913,
    "matches": 33,
    "top": [
      {
        "rom": "cc4",
        "disk": "49ec1",
        "len": 71,
        "block": 296
      },
      {
        "rom": "df8",
        "disk": "42f17",
        "len": 59,
        "block": 268
      },
      {
        "rom": "dc4",
        "disk": "42ee3",
        "len": 50,
        "block": 268
      },
      {
        "rom": "21d",
        "disk": "48d7c",
        "len": 36,
        "block": 292
      },
      {
        "rom": "ba1",
        "disk": "49ca7",
        "len": 36,
        "block": 296
      },
      {
        "rom": "64e",
        "disk": "49465",
        "len": 34,
        "block": 294
      },
      {
        "rom": "2ee",
        "disk": "48f17",
        "len": 33,
        "block": 292
      },
      {
        "rom": "1bb",
        "disk": "48cd4",
        "len": 31,
        "block": 292
      },
      {
        "rom": "1ea",
        "disk": "48d1f",
        "len": 31,
        "block": 292
      },
      {
        "rom": "c8c",
        "disk": "49e56",
        "len": 30,
        "block": 296
      },
      {
        "rom": "19f",
        "disk": "48cac",
        "len": 28,
        "block": 292
      },
      {
        "rom": "2c5",
        "disk": "48ed4",
        "len": 28,
        "block": 292
      }
    ]
  },
  {
    "name": "gorfpgm1/873d.x4",
    "covered": 1279,
    "matches": 54,
    "top": [
      {
        "rom": "d4d",
        "disk": "4c800",
        "len": 471,
        "block": 307
      },
      {
        "rom": "d82",
        "disk": "4cc00",
        "len": 418,
        "block": 308
      },
      {
        "rom": "ea7",
        "disk": "4c400",
        "len": 125,
        "block": 306
      },
      {
        "rom": "9b9",
        "disk": "4bce7",
        "len": 77,
        "block": 304
      },
      {
        "rom": "bbe",
        "disk": "4bfa6",
        "len": 67,
        "block": 304
      },
      {
        "rom": "b56",
        "disk": "4bf2b",
        "len": 65,
        "block": 304
      },
      {
        "rom": "93c",
        "disk": "4bc53",
        "len": 48,
        "block": 304
      },
      {
        "rom": "b2a",
        "disk": "4bed1",
        "len": 41,
        "block": 304
      },
      {
        "rom": "a7a",
        "disk": "4bdf9",
        "len": 38,
        "block": 304
      },
      {
        "rom": "7c2",
        "disk": "4ba4a",
        "len": 34,
        "block": 303
      },
      {
        "rom": "a28",
        "disk": "4bd9b",
        "len": 34,
        "block": 304
      },
      {
        "rom": "7f3",
        "disk": "4ba7b",
        "len": 33,
        "block": 303
      }
    ]
  },
  {
    "name": "gorfpgm1/873g.x7",
    "covered": 17,
    "matches": 2,
    "top": [
      {
        "rom": "c13",
        "disk": "4cb9e",
        "len": 17,
        "block": 307
      },
      {
        "rom": "c13",
        "disk": "4cf9e",
        "len": 17,
        "block": 308
      }
    ]
  },
  {
    "name": "gorfpgm1/873h.x8",
    "covered": 139,
    "matches": 5,
    "top": [
      {
        "rom": "394",
        "disk": "4c7c2",
        "len": 35,
        "block": 306
      },
      {
        "rom": "373",
        "disk": "4c794",
        "len": 33,
        "block": 306
      },
      {
        "rom": "342",
        "disk": "4c742",
        "len": 27,
        "block": 306
      },
      {
        "rom": "32c",
        "disk": "4c71d",
        "len": 22,
        "block": 306
      },
      {
        "rom": "35d",
        "disk": "4c76d",
        "len": 22,
        "block": 306
      }
    ]
  },
  {
    "name": "gorfpgm1f/french_gorf.x11",
    "covered": 0,
    "matches": 0,
    "top": []
  },
  {
    "name": "gorfpgm1g/german.x11",
    "covered": 45,
    "matches": 6,
    "top": [
      {
        "rom": "207",
        "disk": "4c401",
        "len": 24,
        "block": 306
      },
      {
        "rom": "207",
        "disk": "4c95b",
        "len": 24,
        "block": 307
      },
      {
        "rom": "207",
        "disk": "4cd26",
        "len": 24,
        "block": 308
      },
      {
        "rom": "22f",
        "disk": "4c426",
        "len": 21,
        "block": 306
      },
      {
        "rom": "22f",
        "disk": "4c980",
        "len": 21,
        "block": 307
      },
      {
        "rom": "22f",
        "disk": "4cd4b",
        "len": 21,
        "block": 308
      }
    ]
  }
]
```

## Interpretation of strongest anchors

Program 2 unique covered bytes A–H: 1264,955,1886,1358,109,76,34,161; sum 5843/32768 (17.83%). CHRTBL at CPU $076A, disk $42A3E, 468 bytes = 39 twelve-byte glyphs; parsed 39 source DB rows and compared 468/468 equal. Native sine lookup table at CPU $0AE8 disk $48128 length 64 matches source block 75. FBEXP3 prior Space Zap provenance disk $437C5 length 140 now Program 2 CPU $2409 and Program 1 CPU $241A. Correl candidate native sequence disk $42740 length 34 at $05C2 (P2), $05C6 (P1). DO native loop frame disk $0E23 25 bytes at $0244 in both. Disk blocks 306–308 include overlapping production text records; 471 bytes at disk $4C800 and 418 at $4CC00 are not independent ROM coverage. Disk $4C400 (179 bytes, P2 $3EA0) explicitly contains 1981 MIDWAY MFG CO. ALL RIGHTS RESERVED. Important chronology correction: 1979 describes host/system lineage, not an independently established date for every disk byte; original disk contains later title data. Exact matches establish shared original code/data, not necessarily residual unused development memory or direction of copying. No source or original media changes.

## Relocation-aware anchored comparison — Program 2

Fresh CRC-verified standalone gorf.zip (8 chips) and original 316416-byte disk. Group exact >=16-byte anchors with >=5 distinct seed bytes by common disk-minus-ROM displacement. Join anchors separated by <=32 bytes; retain >=64-byte spans with >=70% exact bytes and at least two anchors. Inspect differing operands in situ; not a general Z80 decoder or proof all spans executable. Seven clusters: A $0E6A disk $4873B 75 bytes/69 equal; B CPU $1DB3 disk $42EE3 111/109; C CPU $2B53 disk $4A964 100/99; D CPU $393E disk $4BCCC 138/130; D $3813 disk $4BB63 119/108; D $3762 disk $4BA4A 82/76; D $3A7D disk $4BE79 72/64. Total 697 bytes, 645 equal, 52 changed (nonoverlapping ROM spans), 92.54% identity. These are anchored spans, not additional exact bytes; do not add whole spans to prior 5843-byte exact union.

- A: JP M,$8F57 -> $0E86; JP $8F63 -> $0E92; JP P,$8F63 -> $0E92; all destination delta -$80D1. Disk native branch target $8F63 maps to production $0E92, inside the matched routine. Candidate original compiled address at disk $4873B is $8F3B only if local layout verified; no global disk base inferred.
- B: JP C,$31F5 -> $1DEF (delta -$1406).
- C: single byte F0 -> D0 at CPU $2B88, not yet classified.
- D $393E: CALL $33E9 -> $1F3E, CALL $344C -> $1F74, LD HL,$C491 -> $390C, CALL $342C -> $1F63. Different deltas imply independently placed dependencies, not uniform global relocation.
- D $3813: JP NC,$C3E9 -> $3899; JP Z,$C3DC -> $388C; JP NZ,$C3C5 -> $3875; JP $C3D9 -> $3889; all -$8B50. Other changes FD -> DD twice and F0 -> D0 once; validate instruction boundaries before calling index-register/field changes.
- D $3762: JP $C29B -> $37B3 and JP Z,$C292 -> $37AA both -$8AE8; FD -> DD, FC -> DC remain candidate operand changes.
- D $3A7D: JP P,$C68F -> $3A93, JP Z,$C69A -> $3A9E, JP C,$C6AC -> $3AB0 all -$8BFC; CALL $C659 -> $3A6C delta -$8BED.

Independent local relocation groups establish conserved native instruction structure and changed placement. No globally uniform address transform; no claim of newly found unused host dictionary. Headerless threaded bodies remain a separate next step. No ROM/source/build modifications.

## Foundational thread correspondence

Original disk named CF entries MAX $1B39, MIN $1B4E, MOD $1B6F, / $1B7A, NAND $1B8A, NOR $1B97, MOVE $1BC8; duplicate entries at offsets +$3F400. Compared with explicit production source DW sequences in src/Gorf_Disassembly.asm. Original cells: MAX 0285 0499 0240 121A 02E1 0294 0074; MIN 0285 0490 0240 122F 02E1 0294 0074; MOD 03E8 0294 0074; / 03E8 02E1 0294 0074; NAND 04ED 04DD 0074; NOR 04FE 04DD 0074; MOVE 03F8 0619 0074. Source correspondence yields 0285 2DUP, 0499 <, 0490 >, 0240 0BRANCH, 02E1 SWAP, 0294 DROP, 0074 RETURN, 03E8 /MOD, 04ED AND, 04FE OR, 04DD COM, 03F8 2*, 0619 BMOVE. Branch targets 121A and 122F are inline operands, not vocabulary. Production source sequence equivalence for seven definitions; actual production numeric cells not freshly extracted in this pass, so no claim of byte-exact production token mapping. Duplicate contiguous run around MAX: 2045 bytes. Original media and executable source unchanged.

## Verified production execution-cell mapping

Fresh decompression of canonical gorf.zip first member gorf-a.bin, 4096 bytes, CRC32 5B348321 matched ZIP and previously verified MAME manifest. Seven contiguous CF definitions at $0410–$0452 inclusive (67 bytes). Explicit source sequences and original disk cells from preceding section establish 13 distinct host-to-production execution addresses. All 28 execution cells agree with one consistent per-word map; two inline branch cells separately resolve to entry+11 in both builds. No uniform relocation delta. Host dictionary XT inferred from successor links with physical minus $092A; not a CPU mapping for whole disk.

| Word | Host XT | Production XT |
|---|---|---|
| 2DUP | $0285 | $00A9 |
| < | $0499 | $01A8 |
| > | $0490 | $01DA |
| 0BRANCH | $0240 | $03EA |
| SWAP | $02E1 | $00CE |
| DROP | $0294 | $00B1 |
| RETURN | $0074 | $0061 |
| /MOD | $03E8 | $0335 |
| AND | $04ED | $0215 |
| OR | $04FE | $0220 |
| COM | $04DD | $0120 |
| 2* | $03F8 | $013B |
| BMOVE | $0619 | $0236 |

| Definition | Disk physical XT | Inferred host XT | Production XT | Production cells |
|---|---|---|---|---|
| MAX | $1B39 | $120F | $0410 | 00A9 01A8 03EA 041B 00CE 00B1 0061 |
| MOVE | $1BC8 | $129E | $041F | 013B 0236 0061 |
| MIN | $1B4E | $1224 | $0426 | 00A9 01DA 03EA 0431 00CE 00B1 0061 |
| NAND | $1B8A | $1260 | $0435 | 0215 0120 0061 |
| NOR | $1B97 | $126D | $043C | 0220 0120 0061 |
| MOD | $1B6F | $1245 | $0443 | 0335 00B1 0061 |
| / | $1B7A | $1250 | $044A | 0335 00CE 00B1 0061 |

MAX branch $121A -> $041B; MIN branch $122F -> $0431. Both target the DROP cell at offset +11 from colon entry. Seven source-defined words reordered between host and production (host MAX MIN MOD / NAND NOR MOVE; production MAX MOVE MIN NAND NOR MOD /). Mapping describes identical logical thread structure, not necessarily identical native primitive implementations. No native execution or build performed.
