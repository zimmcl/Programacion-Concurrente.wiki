<h4 align=center>Marcado 219</h4>
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M219.png" width="750" height="500"</p>
Se produce interbloqueo ya que:
 1. Para disparar t<sub>10</sub> se necesita de r<sub>1</sub>, actualmente ocupado con el transporte de Pieza A.
 2. Para disparar t<sub>11</sub> se necesita de m<sub>1</sub>, actualmente ocupada en el procesamiento de otra pieza A en alternativa 1.
 3. Para disparar t<sub>12</sub> se necesita de m<sub>3</sub>, actualmente ocupada en el procesamiento de otra pieza A en alternativa 2.
 4. Para disparar t<sub>13</sub> se necesita de r<sub>2</sub>, actualmente ocupado con el transporte de Pieza C.
 5. Para disparar t<sub>14</sub> se necesita de r<sub>2</sub>, actualmente ocupado con el transporte de Pieza C.
 6. Para disparar t<sub>15</sub> se necesita de pieza A en alternativa 1 preprocesada, imposibilitado debido al no disparo de 4).
 7. Para disparar t<sub>16</sub> se necesita de pieza A en alternativa 2 preprocesada, imposibilitado debido al no disparo de 5).
 8. Para disparar t<sub>17</sub> se necesita de pieza A procesada, imposibilitado debido al no disparo de 6).
 9. Para disparar t<sub>18</sub> se necesita de pieza A procesada, imposibilitado debido al no disparo de 7).
 10. Para disparar t<sub>21</sub> se necesita de r<sub>2</sub>, actualmente ocupado con el transporte de pieza C.
 11. Para disparar t<sub>22</sub> se necesita de pieza B en línea de producción, inexistente debido al no disparo de 10).
 12. Para disparar t<sub>31</sub> se necesita de pieza C, actualmente línea de producción ocupada.
 13. Para disparar t<sub>32</sub> se necesita de pieza C en línea de producción, inexistente debido a 12).
 14. Para disparar t<sub>34</sub> se necesita de m<sub>3</sub>, actualmente ocupado en producción de pieza A mediante alternativa 2.

--

####Marcado 386
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M386.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
 1. Para disparar t10 se necesita de r1 actualmente ocupado con transporte de Pieza A.
 2. Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1.
 3. Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra pieza A en alternativa 2.
 4. Para disparar t13 se necesita de r2 actualmente ocupado con transporte de Pieza C.
 5. Para disparar t14 se necesita de r2 actualmente ocupado con transporte de Pieza C.
 6. Para disparar t16 se necesita de pieza A en alternativa 2 preprocesada, imposibilitado debido al no disparo de e).
 7. Para disparar t18 se necesita de pieza A procesada, imposibilitado debido al no disparo de f).
 8. Para disparar t23 se necesita de r2 actualmente ocupado con transporte de Pieza C.
 9. Para disparar t31 se necesita de pieza C, actualmente línea de producción ocupada.
 10. Para disparar t32 se necesita de pieza C en línea de producción, inexistente debido a i).
 11. Para disparar t34 se necesita de m3, actualmente ocupada en el procesamiento de Pieza A en alternativa 2.

--

####Marcado 392
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M392.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
 1. Para disparar t10 se necesita de r1 actualmente ocupado con transporte de Pieza A.
 2. Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1.
 3. Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra pieza A en alternativa 2.
 4. Para disparar t13 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2.
 5. Para disparar t14 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
 6. Para disparar t15 se necesita de pieza A en alternativa 1 preprocesada, imposibilitado debido al no disparo de d).
 7. Para disparar t16 se necesita de m4, actualmente ocupada con el procesamiento de Pieza C.
 8. Para disparar t17 se necesita de pieza A procesada, imposibilitado debido al no disparo de f).
 9. Para disparar t18 se necesita de pieza A procesada, imposibilitado debido al no disparo de g).
 10. Para disparar t21 se necesita de r2 actualmente ocupado con transporte de pieza A en alternativa 2.
 11. Para disparar t22 se necesita de pieza B en línea de producción, inexistente debido al no disparo de j).
 12. Para disparar t31 se necesita de pieza C, actualmente línea de producción ocupada.
 13. Para disparar t33 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2.

--

####Marcado 554
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M554.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
 1. Para disparar t10 se necesita de r1 actualmente ocupado con transporte de Pieza A.
 2. Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
 3. Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de Pieza C.
 4. Para disparar t13 se necesita de r2 actualmente ocupado con transporte de otra Pieza A en alternativa 1.
 5. Para disparar t15 se necesita de m2, actualmente ocupada en el procesamiento de Pieza B.
 6. Para disparar t16 se necesita de pieza A en alternativa 2 preprocesada, imposibilitado debido al no disparo de c).
 7. Para disparar t18 se necesita de pieza A procesada, imposibilitado debido al no disparo de f).
 8. Para disparar t23 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 1.
 9. Para disparar t31 se necesita de pieza C, actualmente línea de producción ocupada.
 10. Para disparar t32 se necesita de pieza C en línea de producción, inexistente debido a i).
 11. Para disparar t35 se necesita de r1 actualmente ocupada con transporte de Pieza A.

--

####Marcado 556
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M556.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
 1. ara disparar t10 se necesita de r1 actualmente ocupado con transporte de Pieza A.
 2. Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
 3. Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
 4. Para disparar t13 se necesita de r2 actualmente ocupado con transporte de otra Pieza A en alternativa 2.
 5. Para disparar t16 se necesita de m4, actualmente ocupada con el procesamiento de Pieza C.
 6. Para disparar t18 se necesita de pieza A procesada, imposibilitado debido al no disparo de e).
 7. Para disparar t23 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2.
 8. Para disparar t31 se necesita de pieza C, actualmente línea de producción ocupada.
 9. Para disparar t33 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2.

--

####Marcado 567
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M567.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
 1. Para disparar t10 se necesita de r1 actualmente ocupado con transporte de Pieza A.
 2. Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
 3. Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
 4. Para disparar t13 se necesita de r2 actualmente ocupado con transporte de otra Pieza A en alternativa 1.
 5. Para disparar t14 se necesita r2 actualmente ocupado con transporte de otra Pieza A en alternativa 1.
 6. Para disparar t15 se necesita m2 actualmente ocupada con en el procesamiento de Pieza B. 
 7. Para disparar t17 se necesita de pieza A procesada, imposibilitado debido al no disparo de f).
 8. Para disparar t18 se necesita de pieza A procesada, imposibilitado debido al no disparo de e).
 9. Para disparar t23 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 1.
 10. Para disparar t31 se necesita de pieza C, actualmente línea de producción ocupada.
 11. Para disparar t33 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 1.

--

####Marcado 677
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M677.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
 1. Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
 2. Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
 3. Para disparar t13 se necesita de r2 actualmente ocupado con transporte de otra Pieza A en alternativa 2.
 4. Para disparar t14 se necesita r2 actualmente ocupado con transporte de otra Pieza A en alternativa 2.
 5. Para disparar t15 se necesita de pieza A en alternativa 1 preprocesada, imposibilitado debido al no disparo de c). 
 6. Para disparar t16 se necesita de m4, actualmente ocupada con el procesamiento de otra Pieza A.
 7. Para disparar t18 se necesita de r3 actualmente ocupado con el transporte de Pieza C.
 8. Para disparar t21 se necesita de r2 actualmente ocupado con transporte de pieza A en alternativa 2.
 9. Para disparar t22 se necesita de pieza B en línea de producción, inexistente debido al no disparo de h).
 10. Para disparar t32 se necesita de m4, actualmente ocupada con el procesamiento de Pieza A en alternativa 2.

--

####Marcado 805
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M805.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
a)	Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
b)	Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
c)	Para disparar t13 se necesita de r2 actualmente ocupado con transporte de otra Pieza A en alternativa 2.
d)	Para disparar t14 se necesita r2 actualmente ocupado con transporte de otra Pieza A en alternativa 2.
e)	Para disparar t16 se necesita de m4, actualmente ocupada con el procesamiento de otra Pieza A.
f)	Para disparar t18 se necesita de r3 actualmente ocupado con el transporte de Pieza C.
g)	Para disparar t22 se necesita de m2, actualmente ocupada con el procesamiento de otra Pieza B.
h)	Para disparar t23 se necesita de r2 actualmente ocupado con transporte Pieza A en alternativa 2.
i)	Para disparar t32 se necesita de m4, actualmente ocupada con el procesamiento de Pieza A en alternativa 2.

--

####Marcado 806
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M806.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
a)	Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
b)	Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
c)	Para disparar t13 se necesita de r2 actualmente ocupado con transporte de otra Pieza A en alternativa 1.
d)	Para disparar t14 se necesita r2 actualmente ocupado con transporte de otra Pieza A en alternativa 1.
e)	Para disparar t15 se necesita m2 actualmente ocupada con en el procesamiento de Pieza B. 
f)	Para disparar t18 se necesita de r3 actualmente ocupado con el transporte de Pieza C.
g)	Para disparar t23 se necesita de r2 actualmente ocupado con transporte Pieza A en alternativa 1.
h)	Para disparar t32 se necesita de m4, actualmente ocupada con el procesamiento de Pieza A en alternativa 2.

--

####Marcado 807
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M807.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
a)	Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
b)	Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
c)	Para disparar t13 se necesita de r2 actualmente ocupado con transporte de Pieza B.
d)	Para disparar t14 se necesita de r2 actualmente ocupado con transporte de Pieza B.
e)	Para disparar t17 se necesita de r3 actualmente ocupado con transporte de Pieza C. 
f)	Para disparar t18 se necesita de r3 actualmente ocupado con el transporte de Pieza C.
g)	Para disparar t22 se necesita de m2 actualmente ocupada en el procesamiento de Pieza A en alternativa 1.
h)	Para disparar t32 se necesita de m4, actualmente ocupada con el procesamiento de Pieza A en alternativa 2.

--

####Marcado 848
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M848.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
a)	Para disparar t10 se necesito que alguna pieza salga de la línea de producción
b)	Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
c)	Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
d)	Para disparar t13 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2.
e)	Para disparar t14 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 2.
f)	Para disparar t16 se necesita de m4, actualmente ocupada con el procesamiento de otra Pieza A.
g)	Para disparar t17 se necesita de r3 actualmente ocupado con el transporte de Pieza C.  
h)	Para disparar t18 se necesita de r3 actualmente ocupado con el transporte de Pieza C.
i)	Para disparar t21 se necesita de r2 actualmente ocupado con transporte de pieza A en alternativa 2.
j)	Para disparar t32 se necesita de m4, actualmente ocupada con el procesamiento de Pieza A en alternativa 2.

--

####Marcado 849
<p align="center">
<img src="https://github.com/zimmcl/Programacion-Concurrente/blob/master/Imagenes/DL-M849.png" width="800" height="540"</p>
Se produce interbloqueo ya que:
a)	Para disparar t10 se necesito que alguna pieza salga de la línea de producción
b)	Para disparar t11 se necesita de m1, actualmente ocupada con el procesamiento de otra pieza A en alternativa 1. En adición a que cada plaza salvo p10 pueden contener como máximo 1 token.
c)	Para disparar t12 se necesita de m3, actualmente ocupada en el procesamiento de otra Pieza A en alternativa 2.
d)	Para disparar t13 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 1.
e)	Para disparar t14 se necesita de r2 actualmente ocupado con transporte de Pieza A en alternativa 1.
f)	Para disparar t15 se necesita m2 actualmente ocupada con en el procesamiento de otra Pieza A en alternativa 1.
g)	Para disparar t17 se necesita de r3 actualmente ocupado con el transporte de Pieza C.  
h)	Para disparar t18 se necesita de r3 actualmente ocupado con el transporte de Pieza C.
i)	Para disparar t21 se necesita de r2 actualmente ocupado con transporte de pieza A en alternativa 1.
j)	Para disparar t32 se necesita de m4, actualmente ocupada con el procesamiento de Pieza A en alternativa 2.
