En este Wiki se mostrara la documentacion del lab que realizamos.


En nuestro lab se evidencia una red simple la cual implementa el modelo cliente-servidor creada por medio del software de Cisco Packet Tracer y su respectiva configuracion. Se puede evidenciar la implementacion de los siguientes dispositivos:

- Tres Nodos terminales los cuales son la laptop, un PC de escritorio y un servidor. 
- Dos Nodos Intermedios, Un router y un modem (capa 3 - internet)
- 1 Mesh (PT-CLOUD)

![redLN](https://user-images.githubusercontent.com/78616272/155375197-fcdcac66-4213-4579-abc4-190d0e774ba6.jpg)

Se realiza la configuración de la laptop utilizando el modulo Linksys-WPC300N para permitir la conexion inalabrica al router, se conectan el cable ethernet del pc al router y este se conecta a un modem.


La siguiente configuracion implica conectar el modem al PT-CLOUD por medio de un cable coaxial. Posteriormente se conecta el PT-Cloud al servidor.


El inicio de la configuracion recide el el router al realizar la configuracion de este para que implemente el protocolo DHCP, esto entrango al GUI y habilitando este protocolo y poniendo una direccion DNS fija para posteriormente guardar la configuracion. Despues de esto se configuran los nodos terminales para que se conecten al router e implementen el modelo DHCP el cual asignara una IP a cada dispositivo con un rango especifico ej 192.168.0.x

el numero x depende de la cantidad de dispositivos que hay en la red, cada equipo tendra su propio numero y cabe resaltar que el limite de numeros o dispositivos depende del router.

![image](https://user-images.githubusercontent.com/78616272/155375824-c0873799-bd1f-4b46-9fe2-af00a0c38857.png)



![routersettings](https://user-images.githubusercontent.com/78616272/155375433-ee2ca3d5-307a-4cb3-9f19-89ab99010bca.jpg)


Ya se habló previamente de la configuración de un servidor DNS en el router, esta configuración se hace para establecer el protocolo de resolución de nombres para la red, lo cual permite buscar una página que dirige a un servidor con una IP específica, el protocolo DNS mapea las IPs y las relaciona con nombres para así encontrar servidores fácilmente desde un navegador en la red. Cabe tener en cuenta que fué necesario conectar el Nodo Servidor al DNS del router para lograr que su nombre se relacionara con su IP. Gracias a la configuración de este servidor DNS en el router nos podemos comunicar con el Servidor que hostea una página la cual podemos encontrar con sólo el nombre.

Al configurar el DNS no hubo muchos obstaculos ya que la configuración es bastante intuitiva por parte de la guía, y gracias a esto no generó problemas aunque es necesario tener en cuenta que el DNS debe ser configurado para que la WAN pudiese funcionar.


