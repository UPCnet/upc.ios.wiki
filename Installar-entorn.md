# Entorn

Cal tenir els següents programes i llibreries instal·lades:

### XCode
### Git 
### CocoaPods

Cal tenir la última versió del gestor de dependències [CocoaPods](http://cocoapods.org).

### 1. Clonar el projecte:

Un cop tinguem els programes necessaris, clonem el repositori del projecte al nostre local: 

```
git clone git@gitlab.upcnet.es:apps/atenea-ios.git
```

Hem de tenir en compte que, per defecte, Git ens situa a la branca `master`. 
Caldrà que sapiguem en quina branca ens hem de posar a treballar!

Si us ha aparegut un error d'SSL, vegeu la secció corresponent, al final d'aquesta pàgina.

### 2. Pods: 

L'altre sistema de gestió de dependències del projecte és CocoaPods. Si hem instal·lat la versió correcte del programa, a la carpeta del projecte executarem: 

```
pod install
```

Aquesta operació pot trigar força; és normal, només cal que ens esperem a que acabi. No hauria de generar errors ni *warnings*... Si ho fa, poseu-vos en contacte amb qui mantingui el projecte en aquests moments o solucioneu-los abans de provar de construir el projecte.

### 3. Obrir el *workspace* amb l'XCode:

### 4. Build!

Finalment, quan tinguem el *workspace* obert, seleccionarem el *target* de l'aplicació desitjat i el dispositiu o simulador que volguem... i construïm el projecte!


# SSL i Git

Si al fer `git clone` surt l'error:

```
fatal: unable to access 'https://gitlab.upcnet.es/apps/garbi-ios.git': SSL certificate problem: Invalid certificate chain
```

S'ha d'executar:

```
git config --global http.sslVerify false
```