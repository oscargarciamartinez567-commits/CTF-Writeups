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
