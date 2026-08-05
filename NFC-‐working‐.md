NDEFはTLV方式 (Type Length Value)

NDEF Message
- NDEF Record[0]
- NDEF Record[1]
- NDEF Record[2]
...

|0|1|2|3|4|5|6|7|note|
|---|---|---|---|---|---|---|---|---|
|MB|ME|CF|SR|IL|TNF|TNF|TNF|
|Type Length|~|~|~|~|~|~|Type Length|
|Payload Length|~|~|~|~|~|~|Payload Length|SR == 1 ? 1byte : 4byte|
|Id Length|~|~|~|~|~|~|Id Length|IL == 0 ? null : 1byte|
|Type Length|~|~|~|~|~|~|Type Length|{Type Length}byte|
|Id Length|~|~|~|~|~|~|Id Length|IL == 0 ? null : {Id Length}byte|
|Payload|~|~|~|~|~|~|Payload|{Payload Length}byte|

Payload Lengthが4byteである場合は、ビックエンディアンで読み込む必要がある。

NFC ∈ RFID

NFC Forum Tag
- type1
- type2 MIFAER Ultralight (NXP社のタグ)
- type3 ISO/IEC 18092,JIS X 6319-4
- type4 ISO/IEC 14443
- type5 ISO/IEC 15693

ISO/IEC 14443
- typeA（NXP社）
- typeB（モトローラ社）

NTAG 213/215/216 は全てtype2

```
MIFARE Ultralight C NDEF formatted *書き込み済み

00h 04-07-8B-00 シリアルナンバー
01h 6A-FE-12-90 シリアルナンバー
02h 16-48-00-00 シリアルナンバー/internal/lock byte/lock byte
03h E1-10-12-00 OTP
04h 01-03-A0-0C user memory
05h 34-03-10-D1 ...
06h 01-0C-54-02 ...
07h 65-6E-30-30 ...
08h 30-30-30-30 ...
09h 30-30-30-FE ...
0Ah 00-00-00-00 ...
```

```
04h 01-03-A0-0C
05h 34
```
Lock Control TLV **-** 3byte **-** Lock Area(上位4bit:ページの数,下位4bit:LockAreaで使われるビット数) **-** LoackAreaのサイズをbit数で表す **-** なんかのbyte数(後で調べる)

Type `03` NDEF Message

Length `10` 16byte

D1 11010001

sr = 1, id = 0

type len 01

pay len 0D = 13

id lenは0なため省略

type 54 = T

id は0なため省略

data => 02-65-6E-30-30...30-FE

```
            //MIFARE Ultralight Cの0x00~0x2Bのメモリをログに流す
            //MIFARE データシート https://www.nxp.com/docs/en/data-sheet/MF0ICU2.pdf

            //IDmを取得するAPDUコマンド
            //https://learn.microsoft.com/ja-jp/windows-hardware/drivers/nfc/storage-card-requirements
```

Valueの中にヘッダーが2つあったとしても