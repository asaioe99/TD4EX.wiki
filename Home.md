# 命令セット
|命令|2進表現|備考|
|---|---|---|
|ADD  A, Im | 0000 #### |             |
|MOV  A, B  | 0001 ???? | B + ????    |
|IN   A,[Im]| 0010 #### |             |
|MOV  A, Im | 0011 #### |             |
|MOV  B, A  | 0100 ???? | A + ????    |
|ADD  B, Im | 0101 #### |             |
|IN   B,[Im]| 0110 #### |             |
|MOV  B, Im | 0111 #### |             |
|PUSH A     | 1000 ???? | A + ????    |
|OUT [A], Im| 1001 #### |             |
|POP  A     | 1010 ???? | A + ????    |
|OUT [Im], A| 1011 #### |             |
|ADDS       | 1100 ???? | A + ????    |
|JC   Im    | 1101 #### |             |
|JNC  Im    | 1110 #### |             |
|JMP  Im    | 1111 #### |             |

※OUT命令は、表記を統一するためにも入れ替える予定

# 不具合
- setup()内「ready...」表示後に、一度LCD初期表示を行わなければならないが、それがない
- LCD非表示設定の追加（記録計測用）
- scoreの桁あふれ(16bit)
- バッファオーバーフロー？
```
push A
mov  A, 0b0001
push A
adds
pop  A
add  B, 0b0001
jnc  0x05
add  B, 0b0001
jnc  0x05
mov  B, A
push A
add  B, 0b0001
jnc  0x00
mov  A, 0b0000 //push A, 1
push A         //上記命令に変更可
JMP  0x08
```

上記実行により、scoreが書き換わることを確認

# LCD高速化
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

# 実行速度の変更について
pin14をhighにすると1Hzとなり、lowだと最高速度（現状30Hz）