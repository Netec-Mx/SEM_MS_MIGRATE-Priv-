# Demostraciones Seminario Migración a Azure

## Explorar capacidades de Microsoft Azure

* Ingresar al portal de azure, explorar las capacidades, las categorías y servicios sin detallar mucho

## Usar servicios de datos, bases de datos y servidores virtuales en Microsoft Azure

* Crear una Azure VM y Storage Account con configuraciones basicas.

## Migrar una instancia de Amazon EC2 a Azure por Catalyst

* Crear un proyecto en Catalyst

* Descargar CLI en la máquina Windows de EC2. Acceder por RDP

`New-Item -Path "C:\Temp" -ItemType Directory -Force
Invoke-WebRequest -Uri "https://awscli.amazonaws.com/AWSCLIV2.msi" -OutFile "C:\Temp\AWSCLIV2.msi"`
* Instalar CLI en la máquina Windows de EC2
  
`Start-Process -FilePath "msiexec.exe" -ArgumentList "/i C:\Temp\AWSCLIV2.msi /qn" -Wait`
Reiniciar la instancia

* Cargar el instalador del appliance de Catalyst .zip en un s3

`aws s3 cp s3://TU-BUCKET/AzureMigrateInstaller.zip ./`

* Descomprimir el zip
```
New-Item -Path "C:\AzureMigrate" -ItemType Directory -Force
Expand-Archive -Path "C:\Users\Administrator\Documents\AzureMigrateInstaller.zip" -DestinationPath "C:\AzureMigrate" -Force
Get-ChildItem -Path "C:\AzureMigrate" | Unblock-File
Set-Location "C:\AzureMigrate"
```
* Habilitar ejecución de scripts en la sesión actual

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force`

* Ejecutar AzureMigrateInstaller.ps1

`.\AzureMigrateInstaller.ps1`

Seguir los pasos del instalador. 

* Se accede automáticamente a Azure Migrate en el navegador.

* Regresar al portal de Azure y verificar que en discovery que la instancia esté en el inventario

* Ingresar a Migrate, y proceder con la migración 
