Les llibreries d'aquest projecte estan afegides seguint dos mètodes, manualment i utilitzant CocoaPods.

## 1 - Manualment

Aquest és el mètode menys recomanable i per tant el que hem intentat evitar. Només hem afegit lliberires així quan no es disposava del codi a cap repositori git, o el que es disposava s'havia de modificar. Per actualitzar aquest codi s'ha de fer a mà.

## 2 - CocoaPods

Aquest és el mètode preferit, i per tant si és possible s'han d'afegir les llibreries seguint aquest sistema. Per gestionar-les només s'ha d'editar el fitxer _Podfile_ i fer:

> pod install
> pod update (sembla que amb pod install només no és suficient).
