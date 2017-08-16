# Impact Claim Template Specification

***

### _Public Working Draft dated 15 August 2017_
**Editors**

Cedric Franz (cedric@ixo.foundation.org)

## Abstract
An Impact Claim Template is used to specify the format off of which an impact claim is based.  This specification provides a standard way to express impact claims in a way that is cryptographically secure, privacy respecting, and automatically verifiable.  By standardizing the way impact claims are expressed impact claims can be compared and measured against one another.

## Status of This Document
This document is in draft status and comments regarding this document are welcome. Please file issues directly on [Github](https://github.com/TrustlabTech/Amply-Platform/issues).

***

## 1. Introduction
The Impact Claim Template is used to add consistency to the data attributes that are captured as part of an impact claim.  These standards and specifications allow for evaluating and measuring impact claims in consistent way.  Impact Claim Templates are created and stored in a decentralized public repository.  Entities that want to specify a new type of impact claim may create their own Impact Claim Templates so that it may be used as a blueprint for the impact claims they will create. 
 
### 1.1 Ecosystem Overview
The Impact Claim ecosystem is made up of a number of different entities, but at it's core there are Funders, Service Providers and Evaluators. Funders fund the work needed to deliver on impact claims and require that these claims are evaluated to verify the impact has been delivered.  Service Providers deliver the impact, while Evaluators verify the impact, as claimed by the Service Provider of having been delivered, has actually be delivered. The data captured by the Service Provider that is need to verify the delivery of the impact is stored in an impact claim and the data that the Service Provider needs to capture so the impact claim can be verified is specified in an Impact Claim Template.

![Impact Claim Ecosystem](https://github.com/TrustlabTech/Amply-Platform/blob/master/Use%20Cases.png)

### 1.2 What is an Impact Claim Template
The impact Claim Template is a schema that defines the format of impact claims.  It is structured in a way that the impact claims created using the template can be measured, evaluated and queried in a manner that is consistent across the impact claim ecosystem. The Impact Claim Template format specifies sections that contain attributes that conform to widely used schemas from the likes of [Schema.org](http://www.schema.org). 

### 1.3 What is an Impact Claim Template Registry
The Impact Claim Registry is a registry of prebuilt templates that define the attributes that are needed when creating different types of impact claims.  The registry is publicly available and is needed to ensure consistency in the way that impact claims are captured.  Any entity may add to the Impact Claim Template Registry provided that the Impact Claim Template that is added conforms to the Impact Claim Template specification.

### 1.4 Use Cases and Requirements

## 2. Data Model and Relationships

## 3. Impact Claim Template Specification

### 3.1 Syntax

#### 3.1.1 JSON-LD

### 3.2 Components of an Impact Claim Template

#### 3.2.1 Header

#### 3.2.2 Metadata

#### 3.2.3 Authentication

#### 3.2.4 Attributes

## 4. JSON-LD Schema

### 4.1. References
[http://schema.org](http://schema.org)

[http://schema.cnsnt.io](http://schema.cnsnt.io)

[https://www.jamesdflynn.com/json-ld-schema-generator/](https://www.jamesdflynn.com/json-ld-schema-generator/)

[https://www.schemaapp.com/tools/jsonld-schema-generator/](https://www.schemaapp.com/tools/jsonld-schema-generator/)

[https://search.google.com/structured-data/testing-tool](https://search.google.com/structured-data/testing-tool)


## 5. Privacy Considerations

## 6. Device Fingerprinting Considerations

## 7. Storage Considerations









