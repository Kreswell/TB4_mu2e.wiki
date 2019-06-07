
## Firmware commands for USB and unpowered ethernet port

Normally accessed as 172.16.10.10 port 5000 (5001, 5002) on the test stand.

This is for
Firmware Ver 3.08,
Compile Date Jul 14 2017.
(As obtained from the ID command.)

<pre>
>h1
H1          - Mu2E CRV Front End Board V3, Help Page 1of3, H1, H2, HT -
Read ASCII
  RDC         Read Spill Data Word Count(H) plus 8 word header
  RD  adr     FPGA Addr, Adr16Hex, returns=Data16Hex
  RDI adr c   FPGA Read/and Incr, A16H,  c=WrdCnt(D) Default=16
  RDM adr c i FPGA Read/NoIncr FPGA A16H,c=WrdCnt(D), i=WrdsPerline
Read BINARY
  RDSEL d     RDB ReadOut mode, 1=FEB, 0=Controller (Mode auto saved to FRAM)
  RDB WCnt r  Read Spill Data as 16bit BINARY, WCnt(H)= # words to Read
              if r=1 data read ptrs unmodified, default 0=reset ptrs
              1st Sends 8 word Control Header then Data
              if no WrdCnt RDB returns WrdCnt= Last Spills Word Cnt
              if WrdCnt=0, Stop any Active Req, WrdCntMax=0x2000000
  RDBR a c    Read any A16H(no Incr), Rtns Bin 16bit Data,c=#Wrds(H) to Rd
              if Adr a=0, stop any active RDB or RDBR cmd
Write
  WR  a d     FPGA Write Addr16(H), Data16(H)
AFE Chips
  AFERD f a c Read AFE Reg,  f=fpga(1-4), A16H=(0x100...), c=WordCnt
  AFEWR f a d Write AFE Reg, f=fpga(1-4), A16H=(0x100...), d=Data16
  AFERESET f  Soft Reset on AFE chips per fpga, f=(1-4,5=all)
  PWR n       ENA/DISABLE, 2 AFE5807s per FPGA, 0=ALL OFF, 1,2,3,4 (5=all on)
Flash
  FL 1        USB Flash Load, Erase/Load Xilinx *.bin file, Resets FPGA(s)
  FT n        Re-load FPGA with Flash data, n=fpga 0-3 (4=ALL)
Misc
  ADC n       Read uC ADC Chs, n=1=noText, cmd 'TH' for temperature
  A0 n        Read ADC ADS1259, Read n times(default=1) rtns fltPnt Data
  DACs        Use command 'H2' for DAC help
  GAIN g r    Set PGA280 Gain= 1,2,4,8,16,32,64,128 (r=1 to reset chip)
  ID c        Display code versions and serail number, c=Clear Counters
  LINK s      RJ45 LVDS Link direction, 0=REC, 1=XMIT
  MUX f       Mux select on ADG1609 differential input, f=fpga(0-3)
  TRIG s      External Input Source, 0=RJ45(CLK/TRIG), 1=LEM0(TRIG)
Save/Restore
  DSAV        Save Device Setup to FLASH (one page available)
  DREC        Recall Device Setup from FLASH,('DREC 0' Restores uC constants)
Socket
  SET         Network Setup Registers
  SOCK        Display Network Socket Status
  QUIT s      Close Network Socket, s=socket 0-3, Default=this connection
Status
  CMB t       Read 16 Chs TEMP+ROM, (Refresh=320mS), t=1=Show data only
  HDR c       Spill Header, Updated by RDB Cmd, (c=1 clrs UserReqOvr cnt)
  STAT        FPGA Setup Registers and Bias Voltages
  STAB f      DAQ Status, 22_Wrds_uC+38_WrdsPerFPGA, f=1-4,def=4,(or 'STB')
h2
H2          - Mu2E CRV, Help Page 2of3, H1, H2, HT -
DAC SLP-PED Correction, DAC Addr Range 30-3f
              Slope(s) +/- flt point number (ie. 1.002 or -1.005)
              Ped(s)   16Bit Signed, Pos 0-7fff, Neg ffff=-1...8001
  DRD a       Reads adr A16H, a=A16H, rtns=Data16H (Applys Inv Corrections)
  DWR a d     Writes adr A16H, d=Data16H (Applys Correction Factors)
  DCR a       Read Corrections adr=A16H, rtns Slope(Float32bit), Ped(6Bit)
  DCW a s p   Write Corrections adr=A16H, s=Slope(Flt32bit), p=Ped(Sign16Bit)
  DCW examp   'DCW 30 -1.002 fffe' , Correction for addr 30 is -Slope and -Ped
  DCI s p     Init all Corrections, s=Slope(Float32Bit), p=Ped(signed 16Bit)
Misc
  RESET       uC Reset, if USB fails on restart Dis/Connect USB cable
  STAR c      Enable Status Disp @15sec Rate(socket0 only),1=ON, else OFF
  SN pwd n    Serial number, password, n=0-9999, no input reads stored number
  TH          Display on board temperature reading
Socket
  NETSAV      Network Setup Save to flash
  NETRST      Network Setup restore defaults
  RDEBLK n    Wiznet Block Read 256 bytes, n=(Blk 0-3),1-3 Req Reset when done
  WG          Wiznet ARP GateWay Init, (hangup testing on prototype)
  WI          Wiznet Reset and re-initialize (hangup testing on prototype)
FRAM
  FDUMP adr   FRAM, Display memory block (128 words), a=A16H(13bits,8KBytes)
  FRS         FRAM, Status register read
  FRD a       FRAM, Read  a=A16H(13bit) def=0, rtns data16  'FRS'=Chip Status
  FWR a d     FRAM, Write a=A16H(13bit), d=16bit(hex)
Flash
  FE          Complete FLASH Erase, take 70 seconds
  FZ c        Check/Display un-erased FLASH data, c=word cnt(H) to check
  FI          Reset all FPGAs using ProgramB Input
  FS          FPGA download Size, SumCheck, FLASH ID
  RF  a       Read flash at a=A16H, returns=Data16
  RFI a c     Read/Incr Flash at a=A16H, c=WrdCnt(D)
SDram
  SR0 a c     SDram(SR0-SR3) Mem Read A16H (def=0), read count(H)(def=16)
  SW0 a d     SDram(SW0-SW3) Mem Write A16H (def=0), data(H) increments
                   Def data: SW0=0, SR1=all 1, SR2=all 2, SR3=all 3
  S0          SDram0 Memory Read/Write with Add/Data display
  S4 f s      SDram Memory 16-Word blocks Wr/Rd TEST, fpga0-3, s=siz(H)
nError
  ER0         Clears ECC Reboot Counter
  ER1         Trigger Single Bit ECC error, No reset, clrs nErr LED
  ER2         Trigger Double Bit ECC error, Reset board
ht
HT          - Mu2E CRV, Help Page 3of3, H1, H2, HT -
PHY TEST
  PACE e     DP83640 PHY, Enable Capture buffers (ena=1,dis=0)
  PACR c     DP83640 PHY, Read Capture buffers (count=1-100)
  PACS l p   DP83640 PHY, Send packet,l=loopCnt(D),p=PayLdSz(even and > 2)

MDIO
  PR         MDIO Physical Link Read Reg
  PS         MDIO Physical Link Status

Trig Setup
  TRIG 1     LEMO SRC, (TRIG 0 if Valid FM Signal, else Noise Trigs)
  WR 303 302 Single spill, TestPulse Ena, TrigSrc
  RD 76      Spill Status, 2=done
  Trigger    Extern Pulse or Software
-

</pre>


## Commands for the PoE ethernet port (should connect to readout controller)

?? Documented in DAQ someplace ??

## Built in web server

The v3 CRV FEB firmware serves a simple HTML page on port 80.  Here is an example of the output:
<div style="background-color:#CCFFCC">
<font color="#003399" size="6"><b><i>Mu2e CRV FEB </i></b></font><pre width="88">Addr  8 Word Header  : RDB Cmd Updates Header<br>(06A) Spill WrdCnt+8 : 00000000  (0)<br>(066) Spill Trig Cnt : 00000000  (0)<br>(068) Spill Cycle    : 0000      (0)<br>(021) Chan Mask Reg  : 0000<br>( uC) Board ID       : 0000<br>(076) Spill Status   : 0000      4=GateOpen, 2=SpillEnd, 1=Busy<br>---------------------<br>( 6A) Wrd Cnt FPGA0  : 00000000  CSR0=0000  CMBs_Connected=4<br>(46A) Wrd Cnt FPGA1  : 00000000  CSR0=0000  CMBs_Connected=4<br>(86A) Wrd Cnt FPGA2  : 00000000  CSR0=0000  CMBs_Connected=4<br>(C6A) Wrd Cnt FPGA3  : 00000000  CSR0=0000  CMBs_Connected=4<br>---------------------<br>( uC) Total Word Cnt : 0<br>( uC) LastUserReqSiz : 0<br>( uC) UserReq OvrRun : 0<br>( uC) FPGA1of4 OvrRun: 0000      BIT(3,0)HI WrdCnt>0x02000000, TotErrs=0<br>(305) Sample Length  : 0080      (128) ADC Samples Per Trig (254 Max)<br>---------------------<br>FPGA0 Word Count Calc: 0         (128sLEN)*(16Wrds)*(0TRGs) + HDRs=(0TRGs)*8<br>FPGA1 Word Count Calc: 0         (128sLEN)*(16Wrds)*(0TRGs) + HDRs=(0TRGs)*8<br>FPGA2 Word Count Calc: 0         (128sLEN)*(16Wrds)*(0TRGs) + HDRs=(0TRGs)*8<br>FPGA3 Word Count Calc: 0         (128sLEN)*(16Wrds)*(0TRGs) + HDRs=(0TRGs)*8<br>-------- fpga regs --------<br>(002) SDRam Wr Ptr   : 0<br>(004) SDRam Rd Ptr   : 0<br>(023) Test Counter   : 1C<br>(072) Time Stamp     : 00000<br>(074) Pulse Trg Dly  : 0<br>(075) Spill Error    : 0<br>(300) FlashGate CSR  : 0<br>(301) FlshGate ON nS : 25.12<br>(302) FlshGate OFF nS: 50.24<br>(303) Trigger Cntrl  : 2<br>(304) PipeLine Dly nS: 200.96<br>(305) Sample Length  : 80<br>(306) Test Pulser    : 237<br>(308) TstPulsLen(sec): 2<br>(309) TstPulsGap(sec): 4<br>--------- uC regs ---------<br>( uC) MuxChan        : 0<br>( uC) Trig Src RJ45  : 0<br>( uC) Link Dir REC   : 0<br>( uC) ADC MUX Reg    : 0<br>( uC) BiasVolt Ch0   :  0.11<br>( uC) BiasVolt Ch1   :  0.21<br>( uC) BiasVolt Ch2   :  0.44<br>( uC) BiasVolt Ch3   :  0.11<br>( uC) BiasVolt Ch4   :  0.19<br>( uC) BiasVolt Ch5   :  0.32<br>( uC) BiasVolt Ch6   :  0.11<br>( uC) BiasVolt Ch7   :  0.11<br></pre>
</div>

