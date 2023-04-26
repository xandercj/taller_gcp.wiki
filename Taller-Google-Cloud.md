# **DESPLEGAR UNA MÀQUINA VIRTUAL EN GCP**

## **Tarea 1. Crear una instancia desde Cloud console**
* Crear una instancia VM desde Compute Engine haciendo clic en CREATE INSTANCE: suministre el nombre, regiòn,zona,serie, tipo de máquina, imagen ([Debian 11 (bullseye)](https://cloud.google.com/compute/docs/images#debian)) y firewall. Hacer clic en Crear
* Luego, haga clic en SSH para conectarse a la VM

## **Tarea 2. Instalar un servidor web en la VM**
* >> sudo apt-get update
* >> sudo apt-get install -y nginx
* >> ps auwx | grep nginx
* Con la IP externa acceda al servidor web

## **Tarea 3. Instalar una VM por comando**
* Abra Cloud shell
* >> gcloud compute instances create vmlab --machine-type e2-medium --zone 
* >> gcloud compute instances create --help
* Conectarse a la VM por SSH >> gcloud compute ssh vmlab --zone  

Ver: https://www.cloudskillsboost.google/focuses/3563?parent=catalog
