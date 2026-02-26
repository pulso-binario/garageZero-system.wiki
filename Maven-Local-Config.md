# 1. Crear un archivo settings.xml por proyecto

Se debe de crear un archivo settings en `.mvn/settings.xml`

_Ejemplo de archivo settings básico_

<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0
                              https://maven.apache.org/xsd/settings-1.2.0.xsd">

    <localRepository>${user.home}/.m2/repository/zeroGarage</localRepository>

    <profiles>
        <profile>
            <id>zeroGarage</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <url>https://repo.maven.apache.org/maven2</url>
                    <releases><enabled>true</enabled></releases>
                    <snapshots><enabled>false</enabled></snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central</id>
                    <url>https://repo.maven.apache.org/maven2</url>
                    <releases><enabled>true</enabled></releases>
                    <snapshots><enabled>false</enabled></snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>zeroGarage</activeProfile>
    </activeProfiles>

</settings>

_El `<localRepository>`, apunta a un directorio local, en donde se almacenará el repositorio específico de ese proyecto._

# 2. Crear un archivo maven.config

Se debe crear un archivo maven.config en `.mvn/maven.config`

_Ejemplo de un archivo `maven.config`_

`-s .mvn/settings.xml`


# 3. Estructura de archivos de configuración.

Debe de tener la siguiente estructura.

<img width="191" height="99" alt="Screenshot 2026-02-25 at 6 42 18 p m" src="https://github.com/user-attachments/assets/d403468b-d662-474c-8089-bb8aea51ea9f" />


# 4. Configuración en IntelliJ.

* Set "User settings file" to .mvn/settings.xml (relative or absolute path)
* Check "Override"

<img width="724" height="523" alt="Screenshot 2026-02-25 at 6 41 22 p m" src="https://github.com/user-attachments/assets/3aaf7f59-5b55-4ce0-ad64-5db732ddd55a" />





