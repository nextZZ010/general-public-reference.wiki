关于纠正单相交流电线号错误命名的说明
===

|邮件|19-05-17|
|:---|---:|
|修改|19-05-17|
|范围|应用了Arvo操作盘的电柜设计的设备|

<hr>

- 由于供电电压和降压手段等送配电方式上的国情差异，
  日本的日工沥青拌合设备使用的单相交流电一般从三相交流供电中的两根相线直接获取。
  所以日工所生产的沥青设备传统上不曾存在过“火线”“零线”的概念，
  长期以来单相交流供电的线号一直只以相线字母冠名。
  （例如操作电源 `R0` `T0`，料位计电源 `LVU` `LVV`，电脑及控制器电源 `U200` `V200`，等等）
  
  <br>![%图片描述%](https://raw.githubusercontent.com/nextZZ010/general-public-reference/master/rsc/png/gen/K_232_/img010.png)
  
- 而尽管中国国内普遍采用三相交流380V TN-CS系统供电，
  却由于概念和意识的缺乏，除了一部后加设计的内容（如粉尘搅拌缸和沥青电加热罐）以外，
  设备中单相交流供电的线号持续沿用了以相线字母冠名工作零线的错误命名方式。
  
  <br>![%图片描述%](https://raw.githubusercontent.com/nextZZ010/general-public-reference/master/rsc/png/gen/K_232_/img020.png)
  
- 在实际的生产实践中，虽然该错误产生的负面影响较小，尚未发生直接影响布线施工或设备运行的情况，
  但由此却造成了对各类装置电源电压的广泛错误理解，十分不利于追加或扩展新的内容，因此必须加以纠正。
  
  <br>![%图片描述%](https://raw.githubusercontent.com/nextZZ010/general-public-reference/master/rsc/png/gen/K_232_/img030.png)
  
- 另外，即使仅根据日工本身的命名规则判断，
  也还发现既存有较多的一次侧相名（ `R` `S` `T` ）与二次侧相名（ `U` `V` `W` ）混用，用途仅以数字线号区分，区分模糊混乱的情况。
  此类也属于错误命名，但负面影响较小，暂缓考虑纠正方案，拟在今后逐步纠正。
  
  <br>![%图片描述%](https://raw.githubusercontent.com/nextZZ010/general-public-reference/master/rsc/png/gen/K_232_/img040.png)

- 下表为一些常见的错误名称和拟纠正后的名称。

|原命名|暂定纠正命名|暂缓纠正命名方案（1）|暂缓纠正命名方案（2）|备注|
|---|---|---|---|---|
|R0/T0|R0/N0|L0/N0|L20A/N20A|主机操作电源|
|R1/R1|R1/N1|L1/N1|L20R/N20R|再生操作电源|
|LVU/LVV|LVU/LVN|LVL/LVN|L2ALV/N2ALV|主机料位计电源|
|LVR/LVT|LVU/LVN|LVL/LVN|L2RLV/N2RLV|再生料位计电源|
|U20x/V20x|U20x/N20x|L20x/N20x|L20C/N20C|操作台电源|
|U20x/V20x|U20x/N20x|L20x/N20x|L20P/N20P|PLC电源|
|U20x/V20x|U20x/N20x|L20x/N20x|L20U/N20U|不间断电源|

- 由于上述错误命名应用时间较久，若要全部纠正，难度过大。
  目前暂定将纠正的涉及范围限定在适用了对应Arvo操作盘的电柜设计的设备之内。
  取决于今后的销售策略，该设计也可能应用到原ZEUS操作盘之上，但仍采用原设计的设备则不做纠正。
  （已出货设备也不做纠正）
  
- 由此，可能造成一段时间内两种命名方式并存而带来混乱，特此说明，望谅解。
  （另外，部分电箱和接线盒由于责任范围不明确也不在纠正范围之内）

  <br>![%图片描述%](https://raw.githubusercontent.com/nextZZ010/general-public-reference/master/rsc/png/gen/K_232_/img050.png)  

<EOF dn="関与糾正単相交流電線号錯誤命名的説明">
