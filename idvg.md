

*** option
.option  opts gmin=1e-18 gmindc=1e-18 ingold=2
+        absmos=1e-12 relmos=1e-6 absvdc=1e-9 relvdc=1e-6
+        nomod nopage brief newtol probe post
+        numdgt=8 co=300 scale=1

*** model card
.lib '@{1}@{2}'tt_@{3}

.lib 'para_diode_hspice.LIB'tt_dio

*** TR./Polarities select" + nextLine;
.malias @{4}= tr
.param  cor_flg = 0
.param  polarities = @{5} $(NMOS=1, PMOS=-1)

*** temp
.temp @{6}

*** size
.param wid='@{7}u*@{8}' len=@{9}u

*** voltage
.param vdlin = '@{10} * polarities'
.param vdsat = '@{11} * polarities'

.param vgstart = '-0.5 * polarities'
.param vgend = '@{12} * polarities' $Vgs Sweep End Voltag
.param vgstep = '@{13} * polarities' $vgs sweep step voltage

.param vgs = '0 * polarities'
.param vbs = '0 * polarities'

*** voltage source/node
vdl  dl  0 vdlin
vdd  dd  0 vdsat
vgh  gh  g ' 1*vgstep'
vgm  g   0 vgs
vgl  gl  g '-1*vgstep'
vss  s   0 0
vbb  b   0 vbs

*** voltage sweep
.dc vgs vgstart vgend vgstep



*** sub circuit
xg   dl  g   s b @{14} tr width=wid length=len  $ vtext monitoring
xds  dd  g   s b @{15} tr width=wid length=len  $ vtsat monitoring

*** monitoring item
.measure dc corner_flag param='cor_flg'
.measure dc temp param='temper'
.measure dc w param = 'wid'
.measure dc l param = 'len'

.print idvg_lin =i(xg.m@{16}) $ id-vg curve(vds : low)
.print idvg_sat=i(xds.m@{17}) $ id-vg curve(vds : high)


.alter
.param vbs = '@{18}'



.alter" + nextLine;
.param vbs = '@{19}'



.alter" + nextLine;
.param vbs = '@{20}'



.alter" + nextLine;
.param vbs = '@{21}'



** end