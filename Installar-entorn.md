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

### 5. Problemas de linkage:
ld: warning: ignoring file /Users/miguel/Documents/Apps/UPC.Prova/upc.ios/Pods/GoogleAnalytics-iOS-SDK/libGoogleAnalyticsServices.a, missing required architecture x86_64 in file /Users/miguel/Documents/Apps/UPC.Prova/upc.ios/Pods/GoogleAnalytics-iOS-SDK/libGoogleAnalyticsServices.a (3 slices)

Undefined symbols for architecture x86_64:

  "_OBJC_CLASS_$_GAI", referenced from:

      objc-class-ref in UPCAppDelegate.o

      objc-class-ref in UPCViewController.o

  "_OBJC_CLASS_$_GAIDictionaryBuilder", referenced from:

      objc-class-ref in UPCViewController.o

  "_kGAIScreenName", referenced from:

      -[UPCViewController viewDidLoad] in UPCViewController.o

ld: symbol(s) not found for architecture x86_64

clang: error: linker command failed with exit code 1 (use -v to see invocation)


