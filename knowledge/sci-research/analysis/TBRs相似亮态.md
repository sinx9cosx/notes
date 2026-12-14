---
tags:
  - 计算化学
  - Gaussian
  - 科研课题
Category:
  - 笔记
---
# TBRs-S7

## s7 opt

oldchk：TBRs-s0opt.chk

输入文件：TBRs-s7opt.gjf

关键词：`# opt td(nstate=20,root=7) cam-B3LYP/6-31g(d,p) scrf# td(nstate=20) cam-B3LYP/6-31g(d,p) scrf=(IEFPCM,Solvent=Dichloromethane) em=gd3bj guess=read  geom=check`

结果：


## s4 freq

oldchk:TBRs-s4opt1.chk

输入文件：TBR-s4freq.gjf

关键词：`# freq td(nstate=20,root=2) cam-B3LYP/6-31g(d,p) scrf=(IEFPCM,Solvent=Dichloromethane) em=gd3bj guess=read  geom=check`

结果：无虚频
 Excited State   2:      Singlet-A      2.8628 eV  433.09 nm  f=0.1666
     136 ->137        -0.11125
     136 ->138         0.66845
 This state for optimization and/or second-order correction.
 Total Energy, E(TD-HF/TD-DFT) =  -1611.70347276

Dip.S.=2.3751

## s2 td

oldchk: TBRs-s4freq.chk

输入文件：TBRs-s2td.gjf

关键词：`# td(nstate=20,root=2) cam-B3LYP/6-31g(d,p) scrf=(IEFPCM,Solvent=Dichloromethane) em=gd3bj guess=read  geom=check`

结果：normal termination
Excited State   2:      Singlet-A      2.8879 eV  429.32 nm  f=0.1174
     136 ->137        -0.13766
     136 ->138         0.66511
 This state for optimization and/or second-order correction.
 Total Energy, E(TD-HF/TD-DFT) =  -1611.70254986

Dip.S.=1.6588

## s2 NTO

oldchk:TBRs-s2td.chk

输入文件：TBRs-s2-NTO.gjf

关键词：`# CAM-B3LYP/6-31g(d,p) geom=allcheck guess=(read,only) density=(check,transition=2) pop=(minimal,nto,savento) scrf=(IEFPCM,Solvent=Dichloromethane) em=gd3bj`

结果：normal termination
136-137 0.97381

  <table><tr>
  <td align="center"><img src="TBRs-S2-136.png" width="380"><br>TBRs-S2-136空穴</td>
  <td align="center"><img src="TBRs-S2-137.png" width="380"><br>TBRs-S2-137电子</td>
  </tr></table>

## s2 nacme

oldchk:TBRs-s4freq.chk

输入文件：TBR-s2nacme.gjf

关键词：`# td(nstate=20) cam-B3LYP/6-31g(d,p) scrf=(IEFPCM,Solvent=Dichloromethane) em=gd3bj guess=read  geom=check prop=(fitcharge,field) iop(6/22=-4, 6/29=1, 6/30=0, 6/17=2)`

结果：normal termination

## evc数据

Ead=-1611.82271929-(-1611.70347276)=0.11924653 a.u.

EDMA=$\sqrt{0.0830}\times 2.5417=0.73$ debye

EDME=$\sqrt{ 2.3751}\times 2.5417=3.92$  debye

## evc

**kic：**
evc.cart.dat:
Total reorganization energy      (cm-1):         3062.083041       3154.972416
evc.dint.dat:
Total reorganization energy      (cm-1):         3147.965273       3046.792470

**kr：**
evc.cart.dat:
Total reorganization energy      (cm-1):         3062.083041       3154.972416
evc.dint.dat:
Total reorganization energy      (cm-1):         3147.965273       3046.792470

## 速率

kr-s2=5.10561292E+07 /s
kic-s2=1.42888428E+09 /s

最大荧光量子产率$\phi=3.4$ %