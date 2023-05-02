# Requerimientos para levantar la VM  de capacitaciones

- Tener VirtualBox instalado(versión 6.1)
- Tener conexión de internet
- Descargar la VM del bucket de S3 : [s3 bucket capacitacion VM](https://s3.console.aws.amazon.com/s3/buckets/sd-all-in-one?region=us-east-1&prefix=capacitacion/&showversions=false) (Necesario tener acceso al s3)
- En caso de no tener acceso al s3 utilizar el pendrive el cual contiene la VM de capacitación.




# Pasos para levantar la VM de capacitaciones
 
1. Descargar la máquina virtual del link proveído anteriormente
2. Entrar a VirtualBox.
3. En "Tools" se busca la opción Import e importamos la VM.
![1523554580-Screenshot from 2022-09-06 14-43-23_2](https://user-images.githubusercontent.com/130503579/235761165-06d6cabb-966b-4dec-825d-6456a5a82be2.png)
4. Seleccionamos la VM **SiembraOnPremiseCP.ova** y presionamos **Next**
5. Luego colocamos en la opción de **MAC Adress Policy** la opción **Include all network adapter and MAC addresses** y presionamos **Next**
6. Colocar en caracteristicas de la VM:


![1699208816-Screenshot from 2022-09-06 14-44-31_2](https://user-images.githubusercontent.com/130503579/235761374-0a4950c6-7fac-46c3-a2eb-7ef11306757e.png)


- RAM: 4096
- CPU: 2

7. Presionamos **Import** y esperamos hasta que se levante la máquina virtual.
8. Luego de tener importada la máquina virtual, la inicializamos dando click en ella.
9. Una vez levantada la VM accedemos con la  IP **192.168.100.104** y nos llevará a la página para acceder a capacitaciones.
10. Podemos acceder usando las credenciales del siguiente link [Credenciales Capacitaciones](https://docs.google.com/spreadsheets/d/1KEk_HRMP-ji4H-sehhyxIlqjukkgd6iuQgmpoW4sCkQ/edit#gid=0)