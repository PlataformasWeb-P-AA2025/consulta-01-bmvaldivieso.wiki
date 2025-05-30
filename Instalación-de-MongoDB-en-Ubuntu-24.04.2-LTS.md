# 📌 Instalación de MongoDB en Ubuntu 24.04.2 LTS  

## 🛠 Requisitos previos  
Antes de comenzar, asegúrate de tener:  
✅ Un sistema **Ubuntu** actualizado.  
✅ Acceso a una **terminal** con permisos de administrador.  

## 📥 Instalación de MongoDB Community Edition  
Sigue estos pasos para instalar **MongoDB** en Ubuntu.  

### 🔹 **Soporte de plataforma**  
MongoDB **8.0 Community Edition** es compatible con la arquitectura **x86_64** en las siguientes versiones de Ubuntu LTS:  

🖥 **Versiones compatibles:**  
- **24.04 LTS** (*Noble*)  
- **22.04 LTS** (*Jammy*)  
- **20.04 LTS** (*Focal*)  

📌 **Importante:** MongoDB **solo admite** las versiones de **64 bits** de estas plataformas.  

Para verificar qué versión de Ubuntu tienes instalada, ejecuta el siguiente comando en la terminal:  
```bash
cat /etc/lsb-release
```
![Captura desde 2025-05-30 11-07-32](https://github.com/user-attachments/assets/7a885ddc-7220-4c79-905f-50724ffe6401)

### 🔹 **1. Importar la clave pública** 🔑   
Desde un terminal, instale gnupg y curl:  
```bash
sudo apt-get install gnupg curl
```
Para importar la clave GPG pública MongoDB, ejecute el siguiente comando:
```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
   --dearmor
```
![Captura desde 2025-05-30 11-11-37](https://github.com/user-attachments/assets/7607ae1c-516f-41f9-8648-4d62ee2972eb)

### 🔹 **2. Crear el archivo de lista** 📜  
Para configurar el repositorio de MongoDB en **Ubuntu**, debes crear el archivo de lista correspondiente.  

💡 **Versiones disponibles:**  
✅ **Noble** (Ubuntu 24.04)  
✅ **Jammy** (Ubuntu 22.04)  
✅ **Focal** (Ubuntu 20.04)  

Si tu versión de Ubuntu **no es Noble**, revisa el siguiente enlace para encontrar el comando adecuado:  
🔗 [Guía oficial de instalación de MongoDB](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#run-mongodb-community-edition)  

Crear el archivo de lista para Ubuntu 24.04 (Noble):
```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```
![Captura desde 2025-05-30 11-20-55](https://github.com/user-attachments/assets/85b1a4c4-eac2-403c-8b2d-f5e72f184adc)

### 🔹 **3. Recargar la base de datos del paquete** 🔄  
Para actualizar la lista de paquetes disponibles en tu sistema, ejecuta el siguiente comando en la terminal:  
```bash
sudo apt-get update
```
![Captura desde 2025-05-30 11-22-50](https://github.com/user-attachments/assets/2cb1e2ef-7447-45cf-8aa8-6a49b28e7be1)

### 🔹 **4. Instalar MongoDB Community Server** 🖥️
Para instalar la última versión estable, ejecute lo siguiente:
```bash
sudo apt-get install -y mongodb-org
```
![Captura desde 2025-05-30 11-27-40](https://github.com/user-attachments/assets/77efba48-0870-4b8f-9a94-f633243e3969)

### 🔹 **5. Iniciar el servicio MongoDB y probar la base de datos** 🚀  
Ejecute el siguiente comando systemctl para iniciar el servicio MongoDB:
```bash
sudo systemctl start mongod.service
```
A continuación, compruebe el estado del servicio:
```bash
sudo systemctl status mongod
```
Este comando devolverá un resultado como el siguiente, lo que indica que el servicio está en funcionamiento:

![Captura desde 2025-05-30 11-34-11](https://github.com/user-attachments/assets/55a8c70b-9e44-4c35-b616-db975c6a240b)

Tras confirmar que el servicio se está ejecutando como se espera, habilite el servicio MongoDB para que se inicie en el arranque:
```bash
sudo systemctl enable mongod
```
![Captura desde 2025-05-30 11-40-51](https://github.com/user-attachments/assets/cd4aab64-177c-45d2-a7c2-f5a99db0314d)

Verificar:

![Captura desde 2025-05-30 11-42-13](https://github.com/user-attachments/assets/d40e7304-c862-4935-a548-96b5d5b0c968)

### 🔹 **6. Abrir MongoDB y comprobar que la instalación fue exitosa** ✅  
Puede verificar que la base de datos está operativa conectando con el servidor de la base de datos y ejecutando un comando de diagnóstico.
Accede a la consola de MongoDB Para abrir la shell de MongoDB, simplemente ejecuta:
```bash
mongosh
```
Comprueba la conexión Una vez dentro de la shell de MongoDB, puedes verificar que todo funciona correctamente ejecutando:
```bash
db.runCommand({ connectionStatus: 1 })
```
![Captura desde 2025-05-30 11-48-22](https://github.com/user-attachments/assets/eaf3fde9-f080-4abc-9d85-a3b9d95d9972)

### 🔹 **7. Descargar e instalar MongoDB Compass** 🖥️  

MongoDB Compass es una interfaz gráfica que facilita la gestión de bases de datos MongoDB.  
Seleccione el paquete adecuado según su distribución de Linux:  

✅ **Para Ubuntu y Debian:** Descargar el paquete **`.deb`**  
✅ **Para RHEL:** Descargar el paquete **`.rpm`**  

🔗 **Instalación en RHEL:** Si necesitas el `.rpm`, revisa la documentación oficial:  
🔗 [Guía de instalación de Compass](https://www.mongodb.com/docs/compass/current/install/)  

### 📌 **Requisitos de software**  
Antes de instalar Compass, asegúrate de cumplir con estos requisitos:  
- ✅ Ubuntu **20.04 o posterior** (versión de 64 bits).  
- ✅ MongoDB **4.4 o posterior**.  

Descargar Compass MongoDB:
```bash
wget https://downloads.mongodb.com/compass/mongodb-compass_1.45.4_amd64.deb
```
![Captura desde 2025-05-30 12-19-56](https://github.com/user-attachments/assets/463230f6-cb47-4523-b15d-bca85f0cb231)

Instalar Compass MongoDB:
```bash
sudo apt install ./mongodb-compass_1.45.4_amd64.deb
```
![Captura desde 2025-05-30 12-21-11](https://github.com/user-attachments/assets/039bce34-a910-4c90-a57c-bac25479a1a0)

Abrir Compass MongoDB:
```bash
mongodb-compass
```
![Captura desde 2025-05-30 09-57-58](https://github.com/user-attachments/assets/c613734d-4905-47a4-b1f6-cb1f2e540d45)

### 🔹 **Actualizar a la última versión de MongoDB Compass** 🔄  

Para asegurarte de tener la versión más reciente de **MongoDB Compass**, sigue estos pasos:  

1️⃣ **Ingresar a la página oficial de MongoDB**  
🔗 [Descarga de Compass](https://www.mongodb.com/try/download/compass)  

2️⃣ **Seleccionar la última versión disponible**  
📌 En nuestro caso, la versión más reciente es **1.46.2**.  

3️⃣ **Descargar el archivo correspondiente** según tu sistema operativo.  

![Captura desde 2025-05-30 12-29-42](https://github.com/user-attachments/assets/49a982d8-1570-4b39-8fd3-bcf19692bf5d)

4️⃣ **Instalar la nueva versión** Se descargara un archivo .deb y para ejecutarlo usamos el siguiente comando: 
```bash
sudo dpkg -i nombre_del_archivo.deb
```

Por ultimo abrimos Compass y para verificar que la instalación fue correcta revisamos la versión:

![Captura desde 2025-05-30 12-34-35](https://github.com/user-attachments/assets/84a2da5a-42d8-4a4d-bf5f-59d06a3efb0c)

Y eso e todo ahora ya tienes MongoDB instalado en tu sistema ademas de que cuentas con la interfaz gráfica Compass que facilita la gestión de bases de datos MongoDB.

## 📚 Bibliografía  
🔹 [Documentación oficial de MongoDB Compass](https://www.mongodb.com/docs/compass/current/install/)  
🔹 [Instalación de MongoDB Community Edition](https://www.mongodb.com/docs/manual/tutorial/install-mongodb/#run-mongodb-community-edition)  
🔹 [Tutorial de DigitalOcean sobre instalación de MongoDB en Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04-es)








