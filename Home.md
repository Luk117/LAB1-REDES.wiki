En este Wiki se mostrara la documentacion del lab que realizamos.


En nuestro lab se evidencia una red simple la cual implementa el modelo cliente-servidor creada por medio del software de Cisco Packet Tracer y su respectiva configuracion. Se puede evidenciar la implementacion de los siguientes dispositivos:

- Tres Nodos terminales los cuales son la laptop, un PC de escritorio y un servidor. 
- Dos Nodos Intermedios, Un router y un modem (capa 3 - internet)
- 1 Mesh (PT-CLOUD)

![redLN](https://user-images.githubusercontent.com/78616272/155375197-fcdcac66-4213-4579-abc4-190d0e774ba6.jpg)

Se realiza la configuración de la laptop utilizando el modulo Linksys-WPC300N para permitir la conexion inalabrica al router, se conectan el cable ethernet del pc al router y este se conecta a un modem.


La siguiente configuracion implica conectar el modem al PT-CLOUD por medio de un cable coaxial. Posteriormente se conecta el PT-Cloud al servidor.


El inicio de la configuracion recide el el router al realizar la configuracion de este para que implemente el protocolo DHCP, esto entrango al GUI y habilitando este protocolo y poniendo una direccion DNS fija para posteriormente guardar la configuracion. Despues de esto se configuran los nodos terminales para que se conecten al router e implementen el modelo DHCP el cual asignara una IP a cada dispositivo con un rango especifico ej 192.168.0.x. Si lo definimos de manera mas especifica: "El Protocolo de configuración dinámica de host (DHCP) es un protocolo cliente/servidor que proporciona automáticamente un host de Protocolo de Internet (IP) con su dirección IP y otra información de configuración relacionada, como la máscara de subred y la puerta de enlace predeterminada." (Microsoft, 20222)

el numero x depende de la cantidad de dispositivos que hay en la red, cada equipo tendra su propio numero y cabe resaltar que el limite de numeros o dispositivos depende del router.


![routersettings](https://user-images.githubusercontent.com/78616272/155375433-ee2ca3d5-307a-4cb3-9f19-89ab99010bca.jpg)

![image](https://user-images.githubusercontent.com/78616272/155375824-c0873799-bd1f-4b46-9fe2-af00a0c38857.png)


Ya se habló previamente de la configuración de un servidor DNS en el router, esta configuración se hace para establecer el protocolo de resolución de nombres para la red, lo cual permite buscar una página que dirige a un servidor con una IP específica, el protocolo DNS mapea las IPs y las relaciona con nombres para así encontrar servidores fácilmente desde un navegador en la red. Cabe tener en cuenta que fué necesario conectar el Nodo Servidor al DNS del router para lograr que su nombre se relacionara con su IP. Gracias a la configuración de este servidor DNS en el router nos podemos comunicar con el Servidor que hostea una página la cual podemos encontrar con sólo el nombre.

Al configurar el DNS no hubo muchos obstaculos ya que la configuración es bastante intuitiva por parte de la guía, y gracias a esto no generó problemas aunque es necesario tener en cuenta que el DNS debe ser configurado para que la WAN pudiese funcionar.

-Configuracion del Cloud-

Para configurar la internet cloud es necesario instalar dos modulos. El PT-CLOUD-NM-1CX que nos proporciona un conector coaxial utilizado para establecer una conexión cableada al servicio del modem y el PT-CLOUD-NM-1CFE que nos habilita una interfaz de fast-Ethernet para utilizar por medios de cobre. 

Para esto, se hace click en el icono de internet cloud y se accede a la pestaña Physical. Apagamos el dispositivo y arrastramos los modulos antes mencionados a los espacios vacios. Nuevamente se enciende el dispositivo.

<img width="350" alt="moduloscloudes" src="https://user-images.githubusercontent.com/78554835/155432620-e7cd74e1-42c6-4cfa-889d-aff77a58ad97.PNG">


Posteriormente se identifica el puerto de origen y el puerto de destino.Vamos a la pestaña de configuración de la nube, entre las opciones se escoge CONNECTIONS y en el menú desplegable la opción Cable. En el puerto de origen se selecciona cable coaxial, en el puerto de salida ethernet y se da un click en la opción add. 

<img width="348" alt="puertosorgiendestino" src="https://user-images.githubusercontent.com/78554835/155432724-f6a4387e-58b0-4722-b179-91dc16e536d4.PNG">


Para terminar se seleccionó el tipo de proveedor. Para esto continuamos en la pestaña de configuración de la nube pero se escoge la opción INTERFACE y en el menú desplegable ethernet. Marcamos que el proveedor de red va a ser por cable.

<img width="349" alt="proveedor" src="https://user-images.githubusercontent.com/78554835/155432887-4f63752d-c5eb-43ba-8791-bb44a945f2ef.PNG">





-Configuracion del Servidor-

En el servidor se necesitan configurar dos elementos diferentes, uno es el DHCP y otro es la conexión al servidor DNS para propositos de resolución de nombres. Para configurar el servidor se entra a la pestaña GUI del equipo (un desktop virtual) y se entra a la configuración IP, en esta ventana se configura una IP estática o dictada por DHCP y la dirección del servidor DNS, así cuando busquemos la página contenida en el servidor sólo utilizamos el nombre y no la IP.

![image](https://user-images.githubusercontent.com/78450716/155377473-6a413c71-3fb6-4a6e-844f-eccc494e5d29.png)

la ventana de configuración de la IP y el servidor DNS.


-Verificación de Conectividad-

la verificación de conectividad se lleva a cabo para saber si todo está en su lugar y configurado correctamente, cada dispositivo debe tener una dirección IP dictada por DHCP o puesta Manualmente para que la comunicación entre dispositivos sea satisfactoria. Para esto existen varios comandos para verificar si un dispositivo (Con un GUI que permita utilizar comandos de sistema) tiene una conexión y si el protocolo DHCP esté funcionando correctamente.
 
![image](https://user-images.githubusercontent.com/78450716/155378786-820b7a15-242a-497c-8267-d86713ace108.png)

Este es el comando y el resultado esperado cuando se utiliza, esta listado el DHCP y el servidor DNS al que etá conectado el computador.

![image](https://user-images.githubusercontent.com/78450716/155443536-f1e4e254-8154-4e60-a154-6e99d0619cdb.png)

Este comando desconecta o libera la conexión del computador con el router, este es un comando que se utiliza antes de renovar la conexión para verificar completamente la conexión y configuración.

![image](https://user-images.githubusercontent.com/78450716/155379481-02f2a6ec-cc5f-4c59-aa1d-bc415466646e.png)

Este es un comando que renueva la conexión a la red, es la mejor manera para lograr determinar si el DHCP funciona correctamente y nos puede orientar a encontrar problemas con cableado o configuraciones.

Fuentes Bibliograficas:

Microsoft. (2022, February 7). Protocolo de Configuración Dinámica de host (DHCP). Protocolo de configuración dinámica de host (DHCP). Retrieved February 23, 2022, from https://docs.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top#:~:text=El%20Protocolo%20de%20configuraci%C3%B3n%20din%C3%A1mica,la%20puerta%20de%20enlace%20predeterminada. 

Cisco, A. (2019). Packet Tracer – Create a Simple Network Using Packet Tracer. Cisco Networking Academy. 

Devices and modules: Other devices. (s/f). Yueplus.ink. Recuperado el 23 de febrero de 2022, de https://help.cisco.yueplus.ink/Simplified%20Chinese/devicesAndModules_others.htm


