## Core Idea

Compare tropospheric single path delays measured by GPS and calculated by NWP model.

Comment:这两种估计大气时延的方式可以融合为一个模型，相互补充其时空域上分辨率的不足。


## Two ways

### 1.GPS

- institute: undifferenced ground based GPS observations

- method: Bernese Software 4.2,

- aim: undifferenced slant path delays caused by the neutral atmosphere


### 2.NWP

- data: European Centre for Medium Range Weather Forecasts (ECMWF)

- method: Ray Tracing.

### 3.Comparison

- agreement: **1-1.5 cm** for zenith total delay

- impact factor:  the amount of water vapor present in the atmosphere.

## Slant Total Delays

### 1.Definition

* general：dry + wet + water

* NWP view： 

       ZTD is a function of surface pressure,surface temperature and precipitable water.

       high elevation STD and ZTD are strongly correlated.

       low elevation angles the STD values decorrelated with respect to ZTD.
     
  comment: 对于TG而言，偏离星下点的小角度测量意味着high elevation,因此STD可以用ZTD来计算。

### 2.Zenith delays

#### zenith dry delay(ZDD)

- accuracy of 1.5 mm from surface pressure 
 
- surface pressure error: 1.1 mm from ECMWF NWP model

Thus: ZDD error is around 1.9 mm from ECMWF NWP.

#### zenith wet delay(ZWD)

hard to estimate cause water vapor has a higher spatial and temporal variability than the pressure.
(大气中水汽含量的变化远远比气压要剧烈）

以往的研究结果发现：

- 对比GPS测量和HIRLAM NWP 模型估计的ZWD，两者的rms相差达16mm;

- 对比幅度计的观测值和一个12小时的Grid NWP模型，两者rms相差达23mm。

因此，模型应该致力于实现对ZWD的准确估计。

### 3.Slant Delays

不考虑`geopotential`,`station coordinates`,`ray bending`带来的大气时延误差，那么斜距时延和天顶时延的相对误差应该是一致的。


### 4.history research

* Yang et al(1999)对比了两个NWP的数据集，分别为0.21°和0.41°的水平方向分辨率，发现NWP模型的horizontal resolution几乎不影响ZWD的估计。也就是说：the horizontal resolution of the water vapor is on average larger than the model grid resolution.

### 5. data 

* need: air pressure, geopotential,temperature and humidity field over the observed place with a nominal resolution of 0.25°.

* format: latitude/longitude grid for each of the 61 vertical levels

* work flow: pressure,temperature and humidity values at grid points,characterized by time,latitude,longitude,ellipsoidal height.(时空一共四个维度）→ refractivity N at each grid point → N of arbitrary time and position is obtained by interpolating logN with cubic spine(在时空维度进行三次样条插值,lowest layer以下视为常数，above highest layer则假设为指数下降)

* caculation： path delay is calculated by numerica integration of N along signal path.

watch out: STD ≠ SWD + SDD,when ray bending becomes significant, the integration is not linear.

### 6.factors in GPS

* JPL orbits, clock corrections

* errors: receiver noise,multipath,residual orbit and satellite clock errors,unmodeled tropospheric delays.

* from pictures: higher elevtaion, smaller RMS of STD. It's true.


  






