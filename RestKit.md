## Mapping

La connexió amb el servidor MAX es delega a la llibreria RestKit. Aquesta fa les consultes al servidor, generant els JSON necessaris a partir del model de dades. A més, parseja el resultat i retorna la response parsejada en objectes del model.

Abans de poder fer les consultes, se li ha de dir a RestKit com fer el parseig. En el nostre cas utilitzem el dynamic object per relacionar la resposta JSON amb el model de dades de l'app.

Per cada mapping necessari, s'ha de definir quina classe s'ha d'utilitzar per encapsular el resultat. A més s'ha d'indicar quins atributs s'han d'agafar. En cas que siguin iguals es pot fer _addAttributeMappingsFromArray_. Si no, si els camps es diuen diferent es pot fer amb _addAttributeMappingsFromDictionary_. Per obtenir aquests camps, aplicarà una conversió de tipus bàsics.

Un cop s'han creat tots els mappings necessaris, s'ha d'afegir-los al dynamic mapping.

```
RKDynamicMapping* dynamicMapping = [RKDynamicMapping new];

contextMapping = [RKObjectMapping mappingForClass:[ASContext class]];
[contextMapping addAttributeMappingsFromArray:@[@"id", @"objectType", @"displayName", @"published", 
                                                @"updated", @"hash", @"permissions", @"tags", @"url"]];

[contextMapping addAttributeMappingsFromDictionary:@{
     @"image.fullURL": @"fullURL",
     @"image.thumbURL": @"thumbURL",
     @"image.mimetype": @"mimetype"
     }];


[dynamicMapping addMatcher:[RKObjectMappingMatcher matcherWithKeyPath:@"objectType" expectedValue:@"context" objectMapping:contextMapping]];
```

Si es vol agafar un atribut d'un tipus no bàsic, s'ha de fer _addPropertyMapping_ afegint el mapping dinàmic creat prèviament.

```
[contextMapping addPropertyMapping:[RKRelationshipMapping relationshipMappingFromKeyPath:@"actor" toKeyPath:@"actor" withMapping:dynamicMapping]];
```

## Serialitzar

A partir del mapping definit prèviament, preparem el sistema de serialització. Això serveix per generar el JSON que s'ha d'enviar al servidor a partir de l'objecte del model.
Es fa automàticament amb la crida _inverseMapping_, i un cop es te l'objecte de serialització s'afegeix a un dynamic mapping (però aquest cop per a serialitzar).

```
RKObjectMapping *contextSerialization = [contextMapping inverseMapping];

RKDynamicMapping* dynamicSerialization = [RKDynamicMapping new];
[dynamicSerialization addMatcher:[RKObjectMappingMatcher matcherWithKeyPath:@"objectType" expectedValue:@"context" objectMapping:contextSerialization]];

```

## Coses a tenir en compte

### Mapping alternatiu

Per evitar que si no troba cap possible dynamic mapping l'aplicació deixi de funcionament, es fa un dynamic mapping al final com a últim recurs. Per fer-ho es fa mitjançant un block de codi.

```
[dynamicMapping setObjectMappingForRepresentationBlock:^RKObjectMapping *(id representation) {
    // There is no valid objectType
    return nil;
}];
```

### Ordre de la configuració

Com que utilitzem la configuració del parseig per fer la serialització, és molt important respectar l'ordre. Això és degut a que per fer la serialització només es vol agafar els atributs de tipus bàsic. Com que els de tipus complex (que es fan amb dinàmic mapping) no es vol a priori que es serialitzin, s'afegeixen al mapping despres de cridar a _inverseMapping_.


