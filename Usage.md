The following explains how the project can be manipulated.

### Defining the Metamodel relation

The different classes of the metamodel define representations. When deriving a DSL element from the 
metamodel, the according representation will be used for representing the derived element. 

So a domain expert has the responsibility to define the relation between DSL and metamodel. 
This is done either automatically by the *Custom-MADE DSL generation* or by manipulating the
file [`BindingsSetup`](https://github.com/rrcomtech/VisualisingLanguageServer/blob/600ffb4ff6a1b67d52a7a81c45ac9bb82fc683a5/org.xtext.example.mydsl.ide/src/org/xtext/example/mydsl/ide/diagram/flexdr/BindingsSetup.xtend)
(found under `org.xtext.example.mydsl.ide/src/org/xtext/example/mydsl/ide/diagram/flexdr/`).

### Bindings
The file `BindingsSetup` represents all Bindings of the DSL. 
> A Binding is a relation of M1 model and M2 metamodel.

So a Binding shows which DSL element was derived from which metamodel element. 
> The collection of all
Bindings is the derivation of a DSL from a metamodel.

Currently there are four types of Bindings available:

#### 1 Standard Binding

```java
Binding(String nameOfDslClass, EMetaModelTypes type)
```
The standard binding states a direct relation between a metamodel type and a dsl class.
The dsl class is identified by its name as a String. The metamodel type is given by an enum, which 
holds all possible metamodel classes.

#### 2 Standard Binding with Parent Relation
```java
Binding(String nameOfDslClass, EMetaModelTypes type, EMetaModelTypes parentType)
```
This binding has the same purpose as the Standard Binding (1). But it adds the condition, that
a specific parent type is present.

If both, binding (1) and binding (2) are present, binding (2) will be used. So it has a high
priority than the standard binnding (1).

Scientifically, this is not allowed, because in most use cases, a single DSL class was derived
from two metamodel classes. Practically, this results mostly from the use of cross references.

#### 3 Standard Relation Binding
```java
Binding(String nameOfDslClass, EMetaModelTypes type, EMetaModelTypes source, EMetaModelTypes target)
```
The standard relation binding represents the relation of two dsl elements. It takes the
name of the dsl element as String and the metamodel type it was derived from. Additionally, the type
of source and target are to be specified. 

#### 4 Class-less Relation Binding
```java
Binding(EMetaModelTypes type, EMetaModelTypes source, EMetaModelTypes target)
```
Often a language only contains contents, but not relation between the contents. To address this
issue, a class-less relation was introduced. It only takes a metamodel type and the types of
source and target. Still, this relation respects the tree  structure. 

As in Binding (2), this is not scientifically correct. Still, it has a practical purpose and was
therefore kept in the sourcecode.