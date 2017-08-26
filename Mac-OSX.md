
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
- rvm list

### Intalar otra versión de RUBY
- rvm install < Vesrion > Ejemplo: rvm install 2.1.1



