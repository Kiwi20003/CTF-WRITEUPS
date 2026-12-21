
## Resumen

Es una maquina de dificultad media en la que se trabaja la explotacion de Asterisk, la decompilacion y analisis de archivos.

## Enumeración

Empiezo haciendo un ping a la máquina para saber qué SO usa fijándome en el TTL:

```bash
ping -c 1 <vmip>
```

```text
64 bytes from <vmip>: icmp_seq=1 ttl=62 time=28.1 ms
```

Con esto sé que la máquina es Linux.

Sigo con nmap escaneando los puertos:

```text
PORT     STATE SERVICE     VERSION
22/tcp   open  ssh         OpenSSH 7.2p2 Ubuntu 4ubuntu2.10 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 fe:e3:52:06:50:93:2e:3f:7a:aa:fc:69:dd:cd:14:a2 (RSA)
|   256 9c:4d:fd:a4:4e:18:ca:e2:c0:01:84:8c:d2:7a:51:f2 (ECDSA)
|_  256 c5:93:a6:0c:01:8a:68:63:d7:84:16:dc:2c:0a:96:1d (ED25519)
80/tcp   open  http        Apache httpd 2.4.18 ((Ubuntu))
|_http-title: Aster CTF
|_http-server-header: Apache/2.4.18 (Ubuntu)
1720/tcp open  h323q931?
2000/tcp open  cisco-sccp?
5038/tcp open  asterisk    Asterisk Call Manager 5.0.2
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

Puertos encontrados: `22/ssh`, `80/http`, `1720/h323q931?`, `2000/cisco-sccp?` y `5038/asterisk` (Asterisk Call Manager 5.0.2).

A falta de credenciales, empiezo enumerando el puerto 80.

## Análisis puerto 80

Entro en la web y veo un mensaje que dice que se ha creado un script de Python, así que lo descargo para analizarlo en mi máquina.

![[Pasted image 20261220200849.png]]

Al descargarlo veo que es un `.pyc`, así que lo decompilo.

`uncompyle6 archivo.pyc > archivo_decompilado.py`

![pyc decompilado](<Imagenes/pyc-decompilado.png>)

Al principio no lo entendí, pero lo que hace es generar un banner con `pyfiglet` y definir dos cadenas en hexadecimal que se decodifican.

La primera cadena, `oO00oOo`, decodificada:

```text
Good job, user "admin" the open source framework for building communications, installed in the server.
```

La segunda, `Oo`, que está repetida 3 veces:

```text
Good job reverser, python is very cool!
```

Sigo enumerando subdirectorios con gobuster:

```bash
gobuster dir -u http://<vmip> -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt
```

```text
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://<vmip>
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
images               (Status: 301) [Size: 317] [--> http://<vmip>/images/]
assets               (Status: 301) [Size: 317] [--> http://<vmip>/assets/]
server-status        (Status: 403) [Size: 279]
Progress: 220557 / 220557 (100.00%)
===============================================================
Finished
===============================================================
```

Veo el subdirectorio `/assets`, así que lo investigo. Al entrar no veo nada interesante, así que paso a Asterisk.

## Análisis puerto 5038

Me conecto con `netcat` para ver qué hay:

```bash
nc <vmip> 5038
```

```text
Asterisk Call Manager/5.0.2
```

Con este banner confirmo la versión y el servicio.

Con el script de antes obtuvimos el usuario `admin`, así que intento hacer fuerza bruta contra el servicio.

Saqué un script de Python de internet y lo usé para llevar a cabo la fuerza bruta.

![script fuerza bruta](<Imagenes/script-fuerza-bruta.png>)

(Hay que cambiar la IP del script por la de la máquina.)

Ejecuto el script:

```bash
python3 exploit.py <vmip>
```

![contraseña encontrada](<Imagenes/password-encontrada.png>)

Después de un tiempo consigo la contraseña, así que inicio sesión en el servicio.

![login asterisk](<Imagenes/login-asterisk-nc.png>)

Empiezo listando los permisos que tengo:

![comando core show help](<Imagenes/comando-core-show-help.png>)

Veo estos permisos interesantes:

![permisos sip show users](<Imagenes/permisos-sip-show-users.png>)

Con estos permisos puedo ver usuarios, así que los listo:

```text
Action: Command
Command: sip show users
```

```text
Response: Success
Message: Command output follows
Output: Username                   Secret           Accountcode      Def.Context      ACL  Forcerport
Output: 100                        100                               test             No   No        
Output: 101                        101                               test             No   No        
Output: harry                      [REDACTED]                      test             No   No        

```

## Escalada de privilegios

Con esto pude acceder por SSH como `harry` y conseguir la user flag.

```bash
cat user.txt
```

```text
thm{*******}
```

Además de la flag, hay un `.jar` en el directorio que me paso a mi máquina para investigarlo con calma.

Levanto un servidor en la máquina víctima:

```bash
python3 -m http.server 8000
```

Lo descargo en mi máquina:

```bash
wget http://<vmip>:8000/Example_Root.jar
```

Lo descomprimo:

```bash
unzip Example_Root.jar -d extract/
```

```text
Archive:  Example_Root.jar
   creating: extract/META-INF/
  inflating: extract/META-INF/MANIFEST.MF  
  inflating: extract/Example_Root.class  
```

Veo el contenido del `.class`:

![contenido class](<Imagenes/contenido-class.png>)

Aunque no se entiende mucho, deduzco que con `isFileExists()` comprueba si existe el archivo `/tmp/flag.dat` y, si existe, escribe `root.txt` en el home de `harry`, que es donde estamos. Probablemente con esto podamos conseguir la flag de root.

Empiezo creando el archivo necesario:

```bash
harry@ubuntu:~$ touch /tmp/flag.dat
```

Descomprimo el archivo y ejecuto el `.class`:

```bash
harry@ubuntu:~$ unzip Example_Root.jar
```

```text
Archive:  Example_Root.jar
   creating: META-INF/
  inflating: META-INF/MANIFEST.MF    
  inflating: Example_Root.class 
```

```bash
java Example_Root
```

```text
Successfully wrote to the file.
```

Ahora veo que se ha creado el archivo `root.txt` en nuestro directorio `home`, consiguiendo así la última flag y dando por terminada la máquina.

```bash
harry@ubuntu:~$ cat root.txt
```

```text
thm{*********}
```

## Flujo de ataque

1. **Enumeración:** se encuentran los siguientes puertos abiertos con nmap: `22/ssh`, `80/http`, `1720/h323q931?`, `2000/cisco-sccp?` y `5038/asterisk` (Asterisk Call Manager 5.0.2).
2. **Análisis puerto 80:** se encuentra un archivo Python en la web; al decompilarlo y decodificar la cadena hexadecimal se obtiene el usuario `admin`.
3. **Análisis puerto 5038:** con el usuario obtenido del script de la web se hace fuerza bruta al servicio, consiguiendo acceso. Una vez dentro se listan los permisos y se ve que se pueden listar usuarios; al hacerlo se obtienen un usuario y una contraseña (`harry`) que sirven para SSH, consiguiendo así el acceso inicial.
4. **Escalada de privilegios:** se encuentra el archivo `Example_Root.jar` y, al analizarlo, se ve que si existe `/tmp/flag.dat` escribe `root.txt` en el home de `harry`. Al extraer el `.jar`, crear `flag.dat` y ejecutar el `.class` se genera `root.txt` en el home, terminando así la máquina.
