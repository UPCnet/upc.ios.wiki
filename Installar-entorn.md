# Entorn

Cal tenir els següents programes i llibreries instal·lades:

### XCode
### Git 
### CocoaPods

Cal tenir la última versió del gestor de dependències [CocoaPods](http://cocoapods.org).

### 1. Clonar el projecte:

Un cop tinguem els programes necessaris, clonem el repositori del projecte al nostre local: 

```
git clone git@github.com:UPCnet/upc.ios.git
```

Hem de tenir en compte que, per defecte, Git ens situa a la branca `master`. 
Caldrà que sapiguem en quina branca ens hem de posar a treballar!

### 2. Pods: 

L'altre sistema de gestió de dependències del projecte és CocoaPods. Si hem instal·lat la versió correcte del programa, a la carpeta del projecte executarem: 

```
pod install
```

Aquesta operació pot trigar força; és normal, només cal que ens esperem a que acabi. No hauria de generar errors ni *warnings*... Si ho fa, poseu-vos en contacte amb qui mantingui el projecte en aquests moments o solucioneu-los abans de provar de construir el projecte.

### 3. Obrir el *workspace* amb l'XCode:

### 4. Build!

Finalment, quan tinguem el *workspace* obert, seleccionarem el *target* de l'aplicació desitjat i el dispositiu o simulador que volguem... i construïm el projecte!

### 5. Problemas de compilación o linkage:

Normalmente si se limpia el proyecto y se vuelve a compilar funciona. Se pueden limpiar varias cosas:

- Clean (may+cmd+K)
- Clean Build Folder (alt+may+cmd+K)
- Borrar el directorio de Derived Data: Preferences -> Locations ->Derived Data. Sale un path con una flecha al lado. Si se pulsa la flecha se abre un Finder con el directorio de Derived Data de XCode. Se puede borrar sin miedo, enseguida se vuelve a crear.
- Borrar los directorios Pods, *.xcworkspace y el fichero Podfile.lock y ejecutar pod install