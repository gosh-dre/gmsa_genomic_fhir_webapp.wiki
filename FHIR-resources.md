A non-exhaustive list of useful fhir resources

- [official FHIR documentation](https://www.hl7.org/fhir/documentation.html)
  - has example implementations for each resource
- [Chapter 4: Electronic Health Records Data](https://learning.oreilly.com/library/view/hands-on-healthcare-data/9781098112912/ch04.html) has a brief introduction to FHIR
- [Azure FHIR api documentation](https://docs.microsoft.com/en-us/azure/healthcare-apis/fhir/) - Aridhia has a managed service using Azure FHIR API
- <https://fhir.nhs.uk/NamingSystem> naming system conventions for NHS FHIR. Currently fairly sparse
- [Google cloud FHIR howtos](https://cloud.google.com/healthcare-api/docs/how-tos/fhir-resources)
- synthetic data generator <https://github.com/synthetichealth/synthea>
- [simplifier.net](https://simplifier.net) has multiple examples of FHIR implementation guides e.g. <https://simplifier.net/GenomicsFHIRProfiles/Genomics-DiagnosticReport-1/~details>
- [lightmyfhir.org](https://lightmyfhir.org/) FHIR blog
- [hay on fhir](https://fhirblog.com/) FHIR blog
- [hl7_fhir tag on stack overflow](https://stackoverflow.com/questions/tagged/hl7_fhir)

Tools

- [SUSHI](https://github.com/FHIR/sushi) and [FSH](https://build.fhir.org/ig/HL7/fhir-shorthand/) domain specific language to define the content of fhir implementation guides and profiles (slighltly simplified but custom profiles and validation rules for your data model)
  - [FSH School](https://fshschool.org/docs/) and [FSH seminar](https://fshschool.org/courses/fsh-seminar/) for learning FSH


Notes

The Aridhia synthetic FHIR server is set up using Azure API for FHIR (v2.3.60) which implements FHIR v4.0.1. This version [does not allow transactional bundles](https://docs.microsoft.com/en-us/azure/healthcare-apis/fhir/fhir-faq#whats-the-difference-between-the-fhir-service-in-azure-health-data-services-and-the-open-source-fhir-server)