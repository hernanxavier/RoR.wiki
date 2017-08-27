
# Instalar Ruby && Ruby on Rails en Mac OSX

## REQUISITOS PREVIOS
Para poder hacer de nuestro MAC una maquina de desarrollo debemos tener instalado lo siguiente:
- Xcode (Desde AppStore)
- Hombrew (Necesario para isntalar CURL) se instala desde la Terminal con:
`    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null`
Posteriormente se instala CURL con:
`    brew install curl`
- [RVM](https://rvm.io) (Ruby Version Manager). Este es un una herramienta de linea de comandos que nos permite gestionar distintas versiones e instalaciones de Ruby en el link están instrucciones de instalación.
  

## USO BÁSICO DE RVM
Luego de instalados los requisitos previos podemos utilizar RVM para crear conjuntos de GemSets que contengan las versiones y gemas utilizadas para un proyecto específico.

### Versión de RUBY (Verificación)
- ` rvm list`

### Intalar otra versión de RUBY:
-  ` rvm install < Vesrion > Ejemplo: rvm install 2.1.1`

### Elegir una versión de RUBY para trabajar:
-  ` rvm use < Versión>`

## CREACIION DE UN GEMSET PARA UN PROYECTO
Luego de tener la versión deseada de RUBY instalada en el ordenador, debemos crear espacios de trabajo llamados GEMSET, estos almacenan los archivos y librerías necesarias para nuestro un proyecto en desarrollo, evitando conflictos de versiones con otros proyectos. Antes de crear un GEMSET, esmejor organizarnos creando un directorio para el proyecto y ubicarnos en este y para crear un nuevo GEMSET tenemos el siguiente comando:
- ` rvm use <Version de Ruby> @ <Nombre del GEMSET> --create`

Para verificar cuales son nuestras GEMSET existentes usamos:
- ` rvm gemset list `

Para usar un GEMSET:
- ` rvm gemset use < Nombre de GEMSET>`

## INSTALACIÓN DE RAILS
Ya dentro de del directorio creado para el proyecto y con la GEMSET seleccionada procedemos a instalar rails:
- ` gem install rails`

Esto instalará en la GEMSET seleccionada la ultima versión de Rails dentro de ella.

## CREACIÓN DE UN PROYECTO EN RAILS
para crear un nuevo proyecto en rails unicamente ejecutamos:

- ` rails new <Nombre del Proyecto> -d= <Motor DB> `
- EJEMPLO: ` rails new . -d=postgresql`  En donde . es el nombre del directorio actual






