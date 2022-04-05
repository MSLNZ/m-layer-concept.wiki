# Overview

The purpose of an M-layer is to provide digital systems with sufficient information to handle quantities. Without this, there are potential ambiguities that digital systems cannot resolve, as well as information that is informally communicated to human readers but difficult for digital systems to capture.

A quantity is usually expressed by a number paired with a reference (unit), like 10 kg. This is may be called a 'quantity value'.

The M-layer extends this: 
    
* The notion of a reference is extended by information about how to convert between expressions using different references, for example, pounds (lb) instead of kilograms (kg). The M-layer will define a number of different classes of scale. Instances of these scales will represent extended references. 

* The kind of the quantity is also made explicit. That is, 10 kg is an expression of the kind of quantity mass. Digital systems need a specification for the kind of quantity, but this is not part of the quantity-value expression. 

### Unique identifiers
Part of the general idea of quantity is that there is a classification of kinds of quantity. For example, an apple and a dog each have an aspect in common that can be compared: they each have a mass. We need a way to uniquely identify the kind of quantity, like 'mass', so that a digital system can determine this aspect ('aspect' is a more general term that encompasses 'kind of quantity').

Similarly, the references (units) in quantity values need to be uniquely identified (the many ways of writing conventional unit names and symbols prevent systems from rigorously processing textual identifiers). Furthermore, scales (extended references) in an M-layer need unique identities, because there are some conventional units used by more than one class of scale.

Unique identifiers must disambiguate digital entities in a system and support interoperability between diverse systems. Ideally, a central register would hold a controlled reference set unique identifers for all kinds of quantity (aspects) and all measurement scales (extended units). However, there is no such register. Instead, M-layer implementations need to provide metadata about uniquely identified objects. This metadata should allow intelligent actors (skilled people or AI systems) to attribute the correct meaning to an object.  

### The M-layer expression of quantity
The expression of a quantity using an M-layer consists in three components: 
* a value
* a scale (extended reference)
* an aspect (kind of quantity)

As a special notation, we express a quantity `q` as a triplet: 
``` 
{q}, <q>, [q], 
```
where `{q}` denotes the value, `[q]` denotes the scale identifier, and `<q>` denotes the aspect identifier. 

A UML class diagram for quantity value objects is shown below. It is essentially a container for the triplet `({q}, <q>, [q])`.

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/quantity-value.png "UML class diagram for a quantity value")


### Rendering and recording quantity values
The M-layer provides several important functions:
* It may be used to store and retrieve quantity values without loss of information
* It may be used to convert between different expressions of the same quantity 
* It may be used to render quantity values in formats that people wish to see (hiding unwanted details)

The first point should apply to different systems (i.e., stored by one system and retrieved by another), but there is not yet a diversity of different systems using the M-layer. Instead, this project will store sufficient metadata in records to support reconciliation later.

### Types of scale
The figure below shows a UML class diagram with different classes of scale. 

A `RatioScale` is also called a `Quantity` here, because that corresponds to common usage. We simply refer to a `NominalScale` as a `Scale`, because that is the most basic category of scale . 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/scale.png "UML class diagram showing different scale classes")

### Registers
Only unique identifiers for different objects are needed to encode M-layer quantity expressions, but additional information may be required when converting expressions, rendering expressions, or making records of expressions for later use. So, there are dedicated registers to hold information about specific scales, aspects and references (units). 

The following figures show UML class diagrams for these registers.

The `AspectRegister` class looks after instances of `Aspect` or `KindOfQuantity`, which will be stored and indexed by a unique identifier. We distinguish between a `Aspect` and `KindOfQuantity`, reserving the latter for quantities expressed on a ratio scale only. 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/aspect_register.png "UML class diagram for the register of aspects")

The extended references are managed by the `ScaleRegister` class. Instances of the different classes of scale will be indexed by a unique identifier.
![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/scale_register.png "UML class diagram for the register of scales")

The `ReferenceRegister` class looks after existing units and other references. Instances of `Reference` will be stored and indexed by a unique identifier. We distinguish between a `Reference` and a `Unit`, reserving the latter for quantities expressed on a ratio scale only. 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/reference_register.png "UML class diagram for the register of references (units)")

### Context
A `Context` class holds the various registers in an M-layer and provides an interface to basic M-layer functionality. 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/context.png "UML class diagram for context") 
