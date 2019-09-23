

*** option
.option  opts gmin=1e-18 gmindc=1e-18 ingold=2
+        absmos=1e-12 relmos=1e-6 absvdc=1e-9 relvdc=1e-6
+        nomod nopage brief newtol probe post
+        numdgt=8 co=300 scale=1

*** model card
.lib '@1'tt_@2

.lib 'para_diode_hspice.LIB'tt_dio

*** TR./Polarities select
.malias @3 = tr
.param  cor_flg = 0
.param  polarities = @4 $(NMOS=1, PMOS=-1)

*** temp
.temp @5

*** size
.param wid='@6u*@7' len=@8u

*** voltage
.param vgstart = '-0 * polarities'
.param vgend = '@9 * polarities' $Vgs Sweep End Voltag
.param vgstep = '@10 * polarities' $vgs sweep step voltage

.param vds = '0 * polarities'
.param vgs = '0 * polarities'
.param vbs = '0 * polarities'

*** voltage source/node
vds  ds  0 vds
vgm  g   0 vgs
vgg  gg  0 vgsat
vss  s   0 0
vbb  b   0 vbs

*** voltage sweep
.dc vds vdstart vdend vdstep sweep vgs poi @11
=>Y_CNT 필드 값 만큼 돌며 YN 필드 값을 추가(Y_CNT 필드 값이 5개인 경우 y1~y5까지의 값을 추가
+@12
+@13
+@14
+@15
+@16
*** sub circuit
xd ds g s b @17 tr width=wid length=len $vd-id monitoring


*** monitoring item
.measure dc corner_flag param='cor_flg'
.measure dc temp param='temper'
.measure dc w param = 'wid'
.measure dc l param = 'len'


*** graph
.print idvd =id(xg.m@18) $ id-vd curve(vds : 0)

.alter  =>ldmos인 경우 .alter부분 생성하지 않음
.param vbs = '@19'


*** end
.end