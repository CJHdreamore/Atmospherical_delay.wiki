## 数据来源

- AIUB FTP Server [url](http://ftp.aiub.unibe.ch/CODE/)


## 网站内容

总述：AIUB上存放的文件夹是基于GNSS的分析数据，每一天都会更新。数据的格式分为：`international`和`Bernese`两种。

网站上包含了以下几部分的内容

### 概览（General remarks）

- 所有的文件名都是大写的；

- 几乎所有的文件夹都是采用了UNIX下的压缩，扩展名为.Z

- 文件名代表的时间信息：
> mm: 月；   yy: 年;   ddd： 一年中的天数;   dddh：天数+小时（A-X）; yyyy:年； wwww:GPS周； yymm：年月；
> wwwwd: GPS周和一周的第几天； yyddd: 年和一年的第几天

### 提供了CODE数据的参考文献

- 最终结果系列：final product

- 快速结果系列：rapid product

- 超快速结果系列: ultra-rapid product

PS:我不懂快速和超快速的区别是什么，精度吗？

### `Bernese`格式的数据文件

目前该网站使用的Bernese GNSS 软件版本为： **BSWUSER52**

- BSWUSER52：所有BSW Version 5.2的文件集合

- ATM： Bernese 大气层和电离层的文件   （my focus）

- ORB： Bernese clock,ERP,DCB文件

- STA： Bernese station coordinate files，卫星测站的坐标文件。（my focus）

- /download/BSWUSER52/ATM/yyyy/：以年为划分的文件夹

#### 内容提要：

1.文件夹：BSWUSER52

1.1子文件夹： ATM 

1.1.1yyyy: 某一年的大气层和电离层数据

- CODyyddd.TRP.Z: 某一年的某一天的大气时延（troposphere）的最终计算结果(final solution)

这就是GPS直接测量大气时延的结果。(measurements)

- COEyyddd.TRP.Z: 某一年某一天的大气时延的EUREF结果。(基于EUREF的测站）

- COEyyddd.INX.Z：电离层信息，IONEX格式，基于EUREF测站。

- COEyyddd.ION.Z：电离层信息，Bernese格式，基于EUREF.

1.2 子文件夹： STA

- CODE.STA: 所有的Bernese station的信息。

- IGS.STA：坐标转化的信息？(Translation of the igs.SNX station information)

- EUREF.STA: Translation of the euref.SNX station information.

(IGS和EUREF相当于是两套不同的测站网络)

- yyyy：每一个子文件夹下都有一个按照年划分的"子子文件夹"

>  CODyyddd.CRD.Z    Daily coordinate files of the CODE  final
                      global solution as from week 1706

    CODwwww7.CRD.Z    Weekly coordinate files of the CODE
                      final global solution as from week 0978

    COEwwww7.CRD.Z    Weekly coordinate files of the CODE EUREF
                      solution as from week 0886

### CODE的核心数据

#### 标准国际格式

- 精确的轨道信息：SP3c

- 时钟信息: RINEX

- solution files: SINEX

(GPS是有个计算软件，input file,就会直接得到solution file吗.....)

- 地转信息: IERS 

- 电离层信息: IONEX

- 导航信息: RINEX

- 大气层信息：Troposphere SINEX

#### 内容提要

三大部分： 快速、超快速、预测结果。(rapid,ultra-rapid,predicted GNSS based products)

- √CODE.ACN ：分析算法/模型的概括。 

- COD.EPH_U: CODE ultra-rapid GNSS orbits

- √COD.TRO_U: CODE ultra-rapid troposphere product in SINEX format

- √COD.SNX_U.Z：包含了测站的坐标，ERPs和卫星天线偏置的信息。

- COD.SUM_U: 最近的超快速轨道的测站信息总结。

- COD.ION_U:最近的更新数据，快速的电离层测算结果（1 day）

- CODwwwwd.TRO_R: SINEX format,对流层的早期快速结果(early rapid solution)。

- CORGddd0.yyI.Z: INOEX format，电离层快速结果。

#### 以年份为划分的子文件夹
yyyy/:

- √CODGddd0.yyI.Z: **that's what i want!** IONEX format,CODE **final ionosphere product**

- CODwwww7.SUM.Z： CODE weekly summary file，其中包含了某一周工作的测站信息。

### CODE的再处理(reprocessing,2017)数据

CODE文件夹 → yyyy/:

- CODwwwwd.TRO.Z: 每天的大气层信息，SINEX file,final solution.


### CODE MGEX processing

综合考虑了工作状态下的GPS,GLONASS,Galileo,BeiDou,QZSS 五个卫星系统后的数据处理结果。


***

问题记录：

**Q1**： final product,rapid product,ultra-rapid product的区别？

> A1: [参考网站](http://acc.igs.org/) 

> **Final products**:数据的质量最高。a weekly basis,by each Friday,with a delay up to 13 to 20 days. highest quality and consistency!

> **Rapid products**:用户几乎无法察觉final products和rapid products之间的差距，虽然final products实际上更精确，但rapid products在观测后的17个小时就可以发布出来，实在是很快了。

> **Ultra-rapid products**:为了实时运用而诞生的产物。一天中会发布四次ultra-rapid products：3:00,9:00,15:00,21：00 UTC.


**Q2**: 什么是GPS WEEK?

> GPS系统内部采用的时间系统，时间零点的定义1980年1月5日夜晚与1980年1月6日凌晨之间0点。最大时间单位是周（一周：604800秒）。每1024周（即7168天）为一循环周期。第一个GPS周循环点为1999年8月22日0时0分0秒。即从这一刻起，周数重新从0开始算起。

>星期记数规则是：Sunday为0，Monday为1，以此类推，依次记作0~6，GPS周记数（GPS Week Number）为“GPS周 星期记数”。




