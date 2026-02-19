REPASO EXAMEN 2EV 

----------------                                  ----------------

---- **UBUNTU** ----                                  ----- **LINUX** ----

----------------                                  ----------------

1- sudo apt update                      |          1- sudo dnf update -y

2- sudo apt install docker.io -y    |              2- sudo dnf install docker -y

3- sudo systemctl start docker	

4- sudo systemctl start docker

5.0 - whoami -> saber el usuario

5- sudo usermod -aG docker "5.0"

**VERIFICAR LA INSTALACIÓN**

6- docker --versión

7- docker run hello-world

**USO DE DOCKER**

8- sudo apt install docker-compose -y \_> instalar docker compose

9- docker-compose --versión -> comprobar versión

**CLONACIÓN APP:**

10- mkdir Taller -> crear carpeta

11- cd Taller

12- git clone https://github.com/JavierMasDiaz/docker-php-mysql.git

13- cd docker-php-mysql

**CREAR DOCKERFILE**

14- nano Dockerfile

15- RELLENARLO

FROM php:8.2-apache

RUN docker-php-ext-install mysqli

COPY . /var/www/html/

16- cd ..

17- nano docker-compose.yml

18- RELLENARLO
```
services:
  web:
    build: ./docker-php-mysql
    ports:
        - "80:80"
    depends\_on:
        - db

  db:
    image: mysql:8.0
    environment:
      MYSQL\_ROOT\_PASSWORD: rootpass
      MYSQL\_DATABASE: TallerMecanico
      MYSQL\_USER: usuario
      MYSQL\_PASSWORD: password
    volumes:
      - db\_data:/var/lib/mysql
      - 
volumes:
  db\_data:
```
**DESPLEGAR LA APP**
19- docker-compose up -d

20- docker ps -> comprobar los contenedores

**ACCEDER DESDE EL NAVEGADOR**

21- http://IP\_PÚBLICA

---------

**ROUTE-53:**

---------

22- VAMOS a route-53

23- zonas hospedadas

24- crear zona alojada

25- poner nombre (prueba.ubuntu)

26- tipo privada

27- Región: Norte de Virginia

28- VPC por defecto

29- creamos

30- Crear registro

31- nombre (practica-taller)

32- tipo de registro -> A

33- Valor: IP\_PRIVADA\_EC2

34- crear registro

**COMPROBAR**

35- nslookup nombreRegistro.nombreZona

(practica-taller.prueba.ubuntu)

36- curl nombreRegistro.nombreZona

(practica-taller.prueba.ubuntu)


  -----------
## USO DE DOCKER CON NGINX  
  -----------
1- docker pull nginx  

2- docker run -d -p 80:80 --name web-nginx nginx -> ejecuta un contenedor  

**PROBAR EN LA WEB CON IP PÚBILCA** 

3- http://IP_PUBLICA  

**INSTALAR DOCKER COMPOSE**  

4- sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose  

5- sudo chmod +x /usr/local/bin/docker-compose  

6- docker-compose version  

**Práctica guiada**  

7-mkdir docker-app && cd docker-app  

8- nano docker-compose.yml  

9- PONER:  
```
version: '3.8'  
services:  
  web:  
    image: nginx  
    ports:  
      - "80:80"  
```

10- docker-compose up -d

11- docker-compose ps

12- docker-compose down