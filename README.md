# TP2 – Déploiement d’une application Java avec Vagrant (Tomcat + MySQL)

##  Objectif

Mettre en place une architecture distribuée avec deux machines virtuelles :

* `srv-app` : serveur applicatif (Tomcat + application Java)
* `srv-db` : serveur base de données (MySQL)

L’application Java EE (JSP/Servlet) déployée sur Tomcat consomme une base MySQL distante.

---

##  Architecture

* VM 1 : `srv-app`

  * Java (JDK 8 / 11 / 17)
  * Apache Tomcat 9
  * Application web (.war)

* VM 2 : `srv-db`

  * MySQL Server
  * Base de données `gestionlocations`

Communication via réseau privé Vagrant.

---

##  1. Démarrage des machines

```bash
vagrant up
```

Connexion aux VM :

```bash
vagrant ssh srv-app
vagrant ssh srv-db
```

---

##  2. Configuration de la base de données (srv-db)

### Installation MySQL

```bash
sudo apt update
sudo apt install mysql-server
```

### Accès root (mode socket)

```bash
sudo mysql
```

### Création de la base et utilisateur

```sql
CREATE DATABASE gestionlocations;

CREATE USER 'gestionuser'@'%' IDENTIFIED BY 'password123';

GRANT ALL PRIVILEGES ON gestionlocations.* TO 'gestionuser'@'%';

FLUSH PRIVILEGES;
```

### Autoriser connexions distantes

Modifier :

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Changer :

```
bind-address = 0.0.0.0
```

Redémarrer MySQL :

```bash
sudo systemctl restart mysql
```

---

##  3. Configuration du serveur applicatif (srv-app)

### Installation Java

```bash
sudo apt update
sudo apt install openjdk-8-jdk openjdk-11-jdk openjdk-17-jdk
```

Vérification :

```bash
java -version
```

---

### Installation Tomcat 9

```bash
sudo apt install tomcat9 tomcat9-admin
sudo systemctl start tomcat9
sudo systemctl enable tomcat9
```

---

##  4. Déploiement de l’application

Copier le fichier WAR :

```bash
sudo cp GestionLocation-1.0-SNAPSHOT.war /var/lib/tomcat9/webapps/
```

Tomcat déploie automatiquement l’application.

---

##  5. Configuration de la connexion MySQL

Dans `persistence.xml` :

```xml
jdbc:mysql://192.168.56.11:3306/gestionlocations
```

Avec :

* user : `gestionuser`
* password : `password123`

---

##  6. Initialisation JPA / Hibernate

Un `JPAListener` est utilisé pour :

* initialiser Hibernate au démarrage
* créer automatiquement les tables (`hbm2ddl.auto=update`)

Ajout dans `web.xml` :

```xml
<listener>
    <listener-class>com.example.gestionlocation.config.JPAListener</listener-class>
</listener>
```

---

##  7. Tests

### Accès à l’application

```
http://192.168.56.10:8080/GestionLocation-1.0-SNAPSHOT
```

### Vérification des tables

```sql
USE gestionlocations;
SHOW TABLES;
```







<img width="1893" height="999" alt="image" src="https://github.com/user-attachments/assets/a6ede38f-5904-42da-b2bc-75dda9f85a49" />

<img width="1874" height="929" alt="image" src="https://github.com/user-attachments/assets/8bb38531-e01f-4209-966f-cf1947140c33" />
