Introduction: [中文](#中文) | [English](#English)\
Example: [MurmurHash3](#MurmurHash3) | [HighAccuracyGauge](#HighAccuracyGauge)
***
# 中文

## Delphi 版的 MurmurHash3

本程式能高速運算使資料能變成4位元組或16位元組的雜湊值，適合應用在資料排序的 ID 上。

並且在輸出 32 位元的連續資料源計算上也提供最佳化組合語言版的程式，使運算速度盡可能推高至極限。
因為測試時發現在較舊的 CPU 上處理 32 位元計算時效率較明顯差(詳細資訊在程式碼註解上有說明)

* MurmurHash3_32bit_x86、MurmurHash3_128bit_x86、MurmurHash3_128bit_x64
適用於連續資料源計算，速度較快些。

* TMurmurHash3_32bit_x86、TMurmurHash3_128bit_x86、TMurmurHash3_128bit_x64
適用於大型資料的分段計算，速度會稍微慢一點點。

如果計算的資料長度長到您覺得太長，您或許也可以將資料以區塊拆分放到不同核心上並行運算，然後再合併(推薦再次雜湊以防抵銷效應)。

## HighAccuracyGauge
高精度時間測量

利用 WindowsAPI QPC (QueryPerformanceCounter) 取得高精度時間，通常用來量測效能的極小差異。
***
# English

## MurmurHash3 for Delphi

This library performs high-speed hashing to convert data into 4-byte or 16-byte hash values, making it ideal for generating IDs used in data sorting.

For contiguous data sources with 32-bit output, it also provides assembly-optimized routines to push execution speed to the absolute limit. This is because testing revealed noticeably lower efficiency when handling 32-bit calculations on older CPUs (see code comments for details).

* MurmurHash3_32bit_x86, MurmurHash3_128bit_x86, MurmurHash3_128bit_x64
Designed for hashing contiguous data sources with faster execution speeds.
* TMurmurHash3_32bit_x86, TMurmurHash3_128bit_x86, TMurmurHash3_128bit_x64
Designed for incremental (chunked) hashing of large data, with slightly slower performance.

If your data is too large to process at once, you can split it into blocks to compute in parallel across multiple CPU cores, and then combine the results (re-hashing the combined output is recommended to prevent cancellation effects).

## HighAccuracyGauge
High-Precision Time Measurement

Utilizes the Windows API QPC (QueryPerformanceCounter) to obtain high-precision time, typically used to measure extremely small differences in performance.
***
# MurmurHash3
## function
MurmurHash3_32bit_x86、MurmurHash3_128bit_x86、MurmurHash3_128bit_x64
```delphi
procedure TForm1.Buttin1Click(Sender: TObject);
const
  s: AnsiString = 'test';
var
  I: Integer;
  Hash32: Cardinal;
  Hash128: UInt128;
begin
  Hash32 := MurmurHash3_32bit_x86(PAnsiChar(s)^, Length(s), 0);
  Hash128 := MurmurHash3_128bit_x86(PAnsiChar(s)^, Length(s), 0);
  Hash128 := MurmurHash3_128bit_x64(PAnsiChar(s)^, Length(s), 0);
end;
```

## record
TMurmurHash3_32bit_x86、TMurmurHash3_128bit_x86、TMurmurHash3_128bit_x64
```delphi
procedure TForm1.Button1Click(Sender: TObject);
const
  s: AnsiString = 'test';
var
  MurmurHash3_32bit: TMurmurHash3_32bit_x86;
  MurmurHash3_128bit_x86: TMurmurHash3_128bit_x86;
  MurmurHash3_128bit_x64: TMurmurHash3_128bit_x64;
  Hash: TBytes;
begin
  // MurmurHash3 32bit
  MurmurHash3_32bit.Reset;
  MurmurHash3_32bit.Update(PAnsiChar(s)^, Length(s));
  Hash := MurmurHash3_32bit.HashAsBytes;

  // MurmurHash3 128bit x86
  MurmurHash3_128bit_x86.Reset;
  MurmurHash3_128bit_x86.Update(PAnsiChar(s)^, Length(s));
  Hash := MurmurHash3_128bit_x86.HashAsBytes;

  // MurmurHash3 128bit x64
  MurmurHash3_128bit_x64.Reset;
  MurmurHash3_128bit_x64.Update(PAnsiChar(s)^, Length(s));
  Hash := MurmurHash3_128bit_x64.HashAsBytes;
end;
```

***
# HighAccuracyGauge
```delphi
var
  n: Int64;
  c: Currency;
  s: string;
begin
  Performance.ShotStart();
  // ...
  Performance.ShotEnd;
  n := Performance.LastTicks;    // Get ticks

  // The performance time conversion, [ns] is the smallest unit, [s] is the highest unit.
  // if ticktime = 123456789ns ...

  // Get string
  s := Performance.LastTimeStr;  // '123ms'
  s := Performance.LastTimeStrF; // '123.45ms'

  // Get numerical value.
  n := Performance.LastTime[_PTU_Microsecond];  // 123456
  c := Performance.LastTimeF[_PTU_Microsecond]; // 123456.789
end
```
