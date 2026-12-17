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
