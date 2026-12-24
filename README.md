# CTF-Writeups
Documentación de mis máquinas CTF y laboratorios de ciberseguridad - TryHackMe,  Reconocimiento, enumeración, explotación y escalada de privilegios



Usamos Nmap para ver los servicios expuestos en la máquina Hoker y recopilar la información descubierta.
El objetivo de esta fase es identificar qué puertos están abiertos, qué servicios están corriendo y qué versiones están utilizando, para después saber por dónde podemos entrar


<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/58d8d50c-ced1-44bd-9db5-6e420323cc48" />



Vemos que hay un servicio web alojándose por el puerto 80
Al revisar el puerto 80 encontramos una página web activa, por lo que procedemos a analizar su contenido, formularios y archivos para buscar una posible vía de acceso

<img width="1920" height="922" alt="VirtualBox_kali-linux-2025 3-virtualbox-amd64paginawebjoker" src="https://github.com/user-attachments/assets/fdfcee4e-cdf4-404e-949a-355e4781e24b" />


Después de checar la página web y no encontrar nada interesante a simple vista, procedemos a hacer fuzzing para ver si podemos encontrar directorios ocultos.
Usamos Gobuster para enumerar directorios y archivos que no están visibles en la página principal


<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/87fd3123-e853-464b-a43d-f82a5b1afaed" />

Dado que a nuestra enumeración encontramos información de backend, logramos identificar el archivo phpinfo.php.  Además, encontramos un archivo secret.txt con código 200, lo que indica que el archivo existe y es accesible.


Al acceder a secret.txt, encontramos que parece ser un chiste / diálogo entre Batman y Joker

También suponemos que es una pista de algún nombre de usuario joker,  Debido a que todo el diálogo se centra en Joker y el sitio también tiene temática de Joker, suponemos que joker puede ser un usuario válido dentro del sistema
<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/d9e25b8a-ed8e-4be3-905a-5baed9b46c0f" />

Recordando en nuestro primer escaneo, nos arrojó un http-proxy que corría por el puerto 8080.Esto es importante,  porque significa que en el puerto 8080 hay otro servicio web corriendo, aparte del puerto 80 que ya estuvimos revisando
<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/968a4408-fdd9-4aea-a1da-72da80268502" />

Posteriormente, se accedió al servicio http-proxy que corría en el puerto 8080, el cual mostraba un panel de inicio de sesión.Con base en la pista obtenida en secret.txt, se supuso que el nombre de usuario era joker.Para obtener la contraseña, se realizó un ataque de fuerza bruta utilizando la herramienta Hydra con el diccionario rockyou.txt   

Al ingresar, se observó que únicamente se presentaba un panel sintético, sin funcionalidad aparente ni información relevante a simple vista.Ante esto, se procedió a realizar una enumeración más profunda utilizando la herramienta Nikto, proporcionando las credenciales obtenidas para permitir el análisis autenticado del servicio, con el objetivo de revelar información oculta, directorios, archivos y posibles vulnerabilidades del panel

<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/8983c720-f1ae-468f-bbce-bc3595701489" />


Al ejecutar Nikto con las credenciales obtenidas, la herramienta reveló información relevante. Se identificó la existencia de un archivo de respaldo potencialmente interesante en /backup.zip, además del directorio /administrator/, correspondiente al panel administrativo del CMS Joomla detectado en el sitio. También se detectó que la versión de Apache 2.4.41 se encuentra desactualizada

backup Durante la enumeración de directorios se descubrieron las rutas /administrator/ y un archivo de respaldo llamado backup.zip.Al intentar descomprimir el archivo, se identificó que estaba protegido con contraseña. Por lo tanto, se extrajo su hash y se realizó un ataque de diccionario con John the Ripper utilizando la wordlist rockyou.txt para obtener la contraseña.

<img width="1920" height="922" alt="VirtualBox_kali-linux-2025 3-virtualbox-amd64_23_12_2026_19_09_27" src="https://github.com/user-attachments/assets/b15b69f3-8479-42ba-9229-fd01fee938ad" />


Después de descomprimir el backup, se accedió a la base de datos de la aplicación, donde se encontró el hash de la contraseña del usuario administrador. Se copió el hash a un archivo y se realizó nuevamente un ataque de diccionario con John the Ripper utilizando la wordlist rockyou.txt para revelar la contraseña en texto plano

<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/9ce01ae9-d53c-4d27-a7eb-c9b95cae888b" />
