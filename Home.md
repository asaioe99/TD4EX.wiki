# TD4EXとは
TD4EXとは、[「CPUの創りかた」](https://www.amazon.co.jp/CPU%E3%81%AE%E5%89%B5%E3%82%8A%E3%81%8B%E3%81%9F-%E6%B8%A1%E6%B3%A2-%E9%83%81/dp/4839909865/ref=sr_1_1?adgrpid=55808225419&gclid=EAIaIQobChMI55mC3eeT-gIVmIjCCh0KoAjiEAAYASAAEgLTc_D_BwE&hvadid=618672914090&hvdev=c&hvlocphy=1009294&hvnetw=g&hvqmt=e&hvrand=938859018949069601&hvtargid=kwd-591544479989&hydadcr=15818_13600556&jp-ad-ap=0&keywords=cpu%E3%81%AE%E5%89%B5%E3%82%8A%E6%96%B9&qid=1663142261&sr=8-1) で紹介されているTD4のアーキテクチャを拡張したものです。具体的には、4bit×16個のRAMやスタックポインタ用のレジスタとそれに関連する4個の命令が追加されています。

# 使用方法
## 命令セット
|命令|2進表現|備考|
|-----------|-----------|---------------------------|
|ADD  A, Im | 0000 #### | A = A + Im                |
|MOV  A, B  | 0001 0000 | A = B                     |
|READ A,[B] | 0010 #### | A = *B                    |
|MOV  A, Im | 0011 #### | A = Im                    |
|MOV  B, A  | 0100 0000 | B = A                     |
|ADD  B, Im | 0101 #### | B = B + Im                |
|IN   B     | 0110 #### | B = INPUT(3bit:except MSB)|
|MOV  B, Im | 0111 #### | B = Im                    |
|PUSH A     | 1000 0000 | *sp = A, sp--             |
|WRT [A], Im| 1001 #### | *A = Im                   |
|POP  A     | 1010 0000 | A = *(sp+1), sp++         |
|WRT [Im], A| 1011 #### | *Im = A                   |
|OUT [Im]   | 1100 #### | output = *Im              |
|JC   Im    | 1101 #### | if (c_flag==1) pc = Im    |
|JNC  Im    | 1110 #### | if (c_flag==0) pc = Im    |
|JMP  Im    | 1111 #### | pc = Im                   |

## 実行速度の変更について
pin14をhighにすると1Hzとなり、lowだと最高速度（現状30Hz）

# 不具合
- spの値に関する不具合（検証中）
- ROMボードに関する不具合

# 実装上の特徴

## LCD高速化
- I2Cクロック変更
  - http://moparlab.sblo.jp/article/40501595.html
  - https://qazsedcftf.blogspot.com/2019/04/esp32arduinoi2c.html

LiquidCrystal_I2C.cpp(https://github.com/johnrickman/LiquidCrystal_I2C) の以下を書き換え

```c:LiquidCrystal_I2C.cpp
void LiquidCrystal_I2C::init_priv()
{
	Wire.begin();
	Wire.setClock(400000); //これを追加
	_displayfunction = LCD_4BITMODE | LCD_1LINE | LCD_5x8DOTS;
	begin(_cols, _rows);  
}
```

# 競技方法
0x00番地のRAMの最上位bitが1になると、"*"が表示され、動作が終了します。この動作終了までの実行ステップ数を得点として、より大きな得点を得ることが目的です。

サンプル１：54016点
```
0x00 add  A, 0x01
0x01 jnc  0x00
0x02 add  A, 0x01
0x03 jnc  0x02
0x04 add  A, 0x01  
0x05 jnc  0x04
0x06 add  A, 0x01
0x07 jnc  0x06
0x08 add  A, 0x01
0x09 jnc  0x08
0x0A add  A, 0x00
0x0B add  A, 0x01
0x0C jnc  0x0A
0x0D add  B, 0x01
0x0E jnc  0x01
0x0F push A, 0x0F
```
サンプル２：423719点
```
0x00 add  A ,  0
0x01 add  A ,  1
0x02 jnc  0
0x03 add  A ,  1  
0x04 jnc  3
0x05 add  A ,  1
0x06 jnc  5
0x07 add  B ,  1
0x08 jnc  2
0x09 mov  B ,  1
0x0A read A , [B] + 1
0x0B jc   E
0x0C wrt [1],  A
0x0D jmp  8
0x0E wrt [1],  A
0x0F push A,   0b1000
```
サンプル３：69648点
```
0x00 add  A, 1
0x01 jnc  0
0x02 add  A, 1
0x03 jnc  2
0x04 add  A, 1
0x05 jnc  4
0x06 add  B, 1
0x07 jnc  1
0x08 out [F]
0x09 in   B + 1001
0x0A jc   E
0x0B mov  A, B + 1000
0x0C wrt [F], A
0x0D jmp  7
0x0E wrt [F], A
0x0F push A + 1000
```

# TD4EX2とは

ROMボードの製作費用や不具合を圧縮し、LCD上でプログラミングできるように改良したもの。

## 必要部品
- arduino LED shield (https://www.amazon.co.jp/gp/product/B097JC2FSH/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
- arduino Leonardo (https://www.amazon.co.jp/gp/product/B0786LJQ8K/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)

頑張れば１台1100円くらいで作れそう

## 製作方法
上記必要部品を購入し、shieldを載せてTD4EX2.inoを書き込めば完成です。

## ADDSのCALL化
アイデアのみ。ret命令とかどうしようか。

以下、CALL SUB
```
POP  A
MOV  B, A
POP  A
ADD  A, 1
JC   p2
p1:
ADD  B, 1
ADD  A, 1
JNC  p1
p2:
MOV  A, B
PUSH A
RET
```
