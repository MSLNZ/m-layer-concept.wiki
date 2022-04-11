# Overview

The purpose of an M-layer is to provide digital systems with sufficient information to handle quantities. Without this, there are potential ambiguities that digital systems cannot resolve, as well as information that is informally communicated to human readers but difficult for digital systems to capture.

A quantity is usually expressed by a number paired with a reference (unit), like 10 kg, which may be called a 'quantity value'.

The M-layer extends this: 
    
* The notion of a reference is extended to include information about how to convert between expressions using different references, for example, pounds (lb) instead of kilograms (kg). To do this, the M-layer defines different classes of scale.  

* The kind of the quantity is also made explicit. That is, 10 kg is an expression of the kind of quantity *mass*. Digital systems need the kind of quantity to be identified, but this is not done by the quantity-value format. 

### Unique identifiers
Individual quantities can be classified into different kinds of quantity. For example, an apple and a dog each have an individual aspect that can be compared: they each have a mass. Digital systems need a way to uniquely identify such aspects. 

Similarly, the references (units) used in quantity values need to be uniquely identified (the many ways of writing conventional unit names and symbols prevent systems from rigorously processing textual identifiers). Furthermore, the scales (extended references) we use in an M-layer need unique identities too, because some conventional units are used with more than one class of scale.

Unique identifiers will disambiguate digital objects in a system and support interoperability between diverse systems. Ideally, a central register would hold a controlled set of unique identifers for all kinds of quantity (aspects) and all measurement scales (extended units). However, there is no such register yet. For the time being, M-layer implementations need to provide metadata about uniquely identified objects. This metadata should allow intelligent actors (skilled people or AI systems) to attribute the correct meaning to an object.  

### The M-layer expression of quantity
The expression of a quantity using an M-layer consists in three components: 
* an aspect (kind of quantity)
* a value
* a scale (extended reference)

As a special notation, we express a quantity `q` as a triplet: 
``` 
<q>, {q}, [q], 
```
where `<q>` denotes the aspect identifier, `{q}` denotes the value, `[q]` and denotes the scale identifier. 

### Rendering and recording quantity values
The M-layer provides several important functions to support physical quantity data:
* It may be used to store and retrieve quantity values without loss of information
* It may be used to convert between different expressions of the same quantity 
* It may be used to render quantity values in formats that people wish to see (hiding unwanted details)

The first point should apply to different systems (i.e., stored by one system and retrieved by another), but there is not yet a diversity of different systems using the M-layer. Instead, this project will store sufficient metadata in records to support reconciliation later.

### Types of scale
The figure below shows a UML class diagram with different classes of scale. 

A `RatioScale` is also called a `Quantity` here, because that corresponds to common usage. We simply refer to a `NominalScale` as a `Scale`, because that is the most basic category of scale . 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/scale.png "UML class diagram showing different scale classes")

### Registers
Only unique identifiers for different objects are needed to encode M-layer quantity expressions, although additional information may be used when converting expressions, rendering expressions, or making records of expressions for later use. So, information about specific scales, aspects and references (units) is held in registers. 

The `AspectRegister` keeps records about aspects, which will be indexed by a unique identifier. The term 'aspect' may be used more broadly here in a sense that encompasses 'kind of quantity'. Things that are not strictly quantities, like method-defined measurements, may be considered as aspects.  

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/aspect_register.png "UML class diagram for the register of aspects")

The extended references are recorded in a `ScaleRegister`. 
![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/scale_register.png "UML class diagram for the register of scales")

The `ReferenceRegister` keeps records of existing units and other references. Instances of `Reference` will be indexed by a unique identifier. 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/reference_register.png "UML class diagram for the register of references (units)")

### Context
The different registers are held in a `Context` class, which provides an interface to basic M-layer functionality. 

![alt text](https://github.com/apmp-dxfg/m-layer-concept/wiki/images/context.png "UML class diagram for context") 
