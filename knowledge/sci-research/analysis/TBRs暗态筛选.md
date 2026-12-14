---
tags:
  - 科研课题
  - 后处理
Category:
  - 笔记
---
# 操作步骤

## multiwfn

用s0td上计算出来的TBR-s9和TBRs做初步筛选

1. 把 `TBRs-s0td-full.fchk` 和 `TBRs-s0td-full.log` 放在同一个文件夹里。
2. 启动 Multiwfn，点击主菜单 `18 Electron excitation analysis`。
3. 在子菜单中选 `1`，然后输入 log 文件的路径。
4. 在输入“Perform the analysis for which excited state”时，输入 `4`。
5. 先检查屏幕上显示的两行：`Sum of square of excitation coefficients` 应约为 0.5，`Deviation` 应小于 0.001；如果该值大于 0.05，说明 log 的组态系数被截断，不要继续使用。
6. 在接下来的菜单中选 `3`，再选 `1`（Mulliken）。
7. 屏幕会列出每个非氢原子的 Hole/Electron 百分比；选 `2`，把数据导出成当前文件夹的 `he_atm.txt`。
8. 逐层选 `0` 返回，最后输入 `q` 退出。

## excel

然后用 Excel 把对应环上的原子加总：

- 完整薁的五元环：`6,10,13,28,37`
- 同一个薁的七元环：`3,6,7,10,20,22,26`
- 另一个五元环：`9,19,21,27,44`

把 Hole 列和 Electron 列分别加总即可喵。

![[dark-state.png]]

 Excited State   4:      Singlet-A      3.5944 eV  344.94 nm  f=0.0073 
    <mark style="background: #FFB8EBA6;"> 133 ->137</mark>        -0.32958
     134 ->137         0.19952
     135 ->138         0.20189
     135 ->139        -0.20209
     <mark style="background: #FFB8EBA6;">136 ->138 </mark>        0.45398
     136 ->139        -0.12687


# TBRs-S2

## s4 opt

oldchk：TBRs-s0opt.chk

输入文件：TBRs-s4opt1.gjf

关键词：`# opt td(nstate=20,root=4) cam-B3LYP/6-31g(d,p) scrf# td(nstate=20) cam-B3LYP/6-31g(d,p) scrf=(IEFPCM,Solvent=Dichloromethane) em=gd3bj guess=read  geom=check`

结果：
 Excited State   4:      Singlet-A      2.8628 eV  433.09 nm  f=0.1666
     136 ->137        -0.11125
     136 ->138         0.66845
 This state for optimization and/or second-order correction.
 Total Energy, E(TD-HF/TD-DFT) =  -1611.70347282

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

> [!conclusion]- 
> 应该是没有相似的态，正因为没有相似的态才没有高激发态发光吧。感觉脑子晕晕的当时没想好就计算了，TBR的S9只算了一对0.6的组态，但是S9是多个组态组成的，而TBRs的S2的相似组态占大部分，导致它们整体的电子态性质其实并不相似。