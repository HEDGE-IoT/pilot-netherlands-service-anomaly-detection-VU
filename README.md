# SUC-NL-02-01 - Anomaly Detection on the Local Grid

**Owner:** VU Amsterdam  

---

## Services Functional Specifications

### General Information and Purpose
**Service Name/Title:** SUC-NL-02-01 - Anomaly detection on the local grid  
**Description and Purpose:** Real-time monitoring of data streams between energy nodes, aiming to detect technical failures within the system.  
**Owner/Contact Information:** VU Amsterdam  

---

### Functional Requirements
- Process streaming RDF data  
- Learn representations of nominal behaviour  
- Adapt to natural deviations from nominal behaviour  
- Detect unnatural deviations from nominal behaviour (anomaly)  
- Report detected anomalies  

---

### Non-Functional Requirements
- Flexibility towards varying frequencies of incoming data  
- Scalability towards an increase of broadcasting devices  
- Anomalies should be detected in (near) real-time  
- Periodic backups in case of failures  

---

### Service Interfaces

The service offers two interfaces. There is no further API provided.  

#### Command-line Interface
This interface can be used by human agents to start the service with the default or custom configuration, and to gracefully terminate the service. Custom settings can be specified via command line arguments, allowing the agent to influence the anomaly detection process. The service outputs a Unix return signal on exit, which conveys a possible error message in case of unexpected termination.  

#### Network Interface
This interface is used by the service to communicate with the Knowledge Engine runtime(s) via dedicated adaptors, one per endpoint, for both input and output.  

- **Input:** Stream of graphs in RDF format reporting on IoT device states, accessible via HTTP calls to the REST API of the Knowledge Engine runtime(s).  
- **Output:** Stream of graphs in RDF format, one per input graph, containing validation reports of device behaviour. Published back to the Knowledge Engine runtime(s) via HTTP.  

---

### Data Model

Both input and output are **streams of graph data** in the **RDF (Resource Description Framework)** format. RDF is an open W3C standard encoding knowledge and data as **triples** (subject, predicate, object).  

- **Subject (s)**: URI  
- **Predicate (p)**: URI (relationship)  
- **Object (o)**: URI or literal  

**Best practices:** Separate schema-level and instance-level data for reuse and interoperability. Schema-level frameworks are ontologies/vocabularies (e.g., **SAREF** for energy IoT, **SHACL** for anomalies).  

#### Example Input Graph (Turtle)
```turtle
@PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@PREFIX saref: <http://saref.etsi.org/core/> .
@PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#> .
@PREFIX ex:   <http://example.org/demo/> .

ex:Uwm0dxkgf8jd9bmjsq rdf:type saref:Observation ;
    saref:madeBy ex:byuvdy51ip44lnuqtx ;
    saref:hasTimestamp "2024-12-30T16:55:33.225Z"^^xsd:dateTime ;
    saref:hasResult ex:Uwm2wgp6691lqorcj87j .

ex:Uwm2wgp6691lqorcj87j rdf:type saref:PropertyValue ;
    saref:isValueOfProperty ex:Energy ;
    saref:hasValue "1.391"^^xsd:float ;
    saref:isMeasuredIn "kWh"^^xsd:string .
```

#### Example Output Graph (Turtle)
```turtle
@PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@PREFIX sh:  <http://www.w3.org/ns/shacl#> .
@PREFIX ex:  <http://example.org/demo/> .

ex:report rdf:type sh:ValidationReport ;
    sh:conforms false ;
    sh:result [
        rdf:type sh:ValidationResult ;
        sh:resultSeverity sh:Violation ;
        sh:sourceConstraintComponent sh:InConstraintComponent ;
        sh:focusNode ex:Uwm0dxkgf8jd9bmjsq ;
        sh:value "Unknown" ;
        sh:resultMessage "Observed value deviates too much from expected behaviour: Expected = 26.5, Observed = 32.6 (27.3% > 10%, p = 0.013)" ;
    ] .
```

---

### Integration and Dependencies

This service integrates with the **Semantic Interoperability Framework** via the **Knowledge Engine runtime(s)**, and indirectly with the smart devices that consume and/or publish data.  

#### Integrations
- **Knowledge Engine (TNO):** Subscribes to smart devices, listens for observations, and forwards validation reports to consumers.  
- **Smart Dashboards (VU):** Displays validation reports from Knowledge Engine runtime(s).  
- **Smart Devices:** Publishes messages listened to by the service via the Knowledge Engine runtime(s).  

#### Dependencies
- **Knowledge Engine (TNO):** Required for routing, converting messages, and keeping track of available devices.  

#### Roles and Responsibilities

| Actor Name                   | Actor Type        | Actor Description |
|-------------------------------|------------------|------------------|
| **Prosumer**                  | Business actor    | Visitor/tenant paying energy bills, owner of connected PV, chargers, batteries |
| **Local DSO**                 | Operator          | Owner of mid/low voltage grid |
| **System Operator**           | Operator          | Ensures maintenance, operation, development of decentral grid/system |
| **System Integrator**         | Operator          | Facilitates integration across systems |
| **Digital System & Infrastructure** | Logical actor | Provides communication among nodes, monitoring, control, optimization, anomaly detection, predictive maintenance |  

---

### Security and Privacy

- **Deployment Context:** Runs on edge (LAN) in controlled environments with minimal threat exposure.  
- **Access Control:**  
  - Local dedicated server in Dockerized virtual server  
  - PAM & SELinux for internal access  
  - VPN/SSH + IP whitelisting for external access  
- **Data Sensitivity:**  
  - Communicates device states and locations (sensitive info)  
  - Encrypted via TLS, transmitted over unicast protocol  
  - Dockerised environment provides separation & encryption layers  
- **Logging:**  
  - Continuous logs for service and host server  
  - Includes access attempts, suspicious events  
  - Can be monitored or published for auditing  

---

### Testing and Validation
- Current status: **Prototype phase**  
- Tested in controlled environment  
- No results available yet  

---

### Deployment and Environment
- To be deployed on **dedicated local servers**  
- **Dockerised virtual environment** ensures consistency and portability  

---

## Architecture
(*Placeholder for architectural diagrams and details*)  
