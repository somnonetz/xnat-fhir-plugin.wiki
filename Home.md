# Requirements 
## Fhir Encounter
### 1. Extension of the current xnat-fhir-plugin
The current xnat-fhir-plugin enables interoperability of FHIR data on XNAT platform \[1\]. Currently implemented FHIR Profile is Patient. The next expected profile is Encounter for MII Module Fall \[2,3\].

Basic features of the plugin:

* FHIR data import into XNAT platform
* data management on XNAT
* data export als xml
* "search" feature per REST API (based on FHIR)

### 2. discussion & evaluation of the extension implementation for more FHIR-Profiles
According the previous experience to setup the process of the implementation of xnat-plugin for more FHIR profiles, try to reuse the exist code and so on.

## Reference
1. Khvastova M, Witt M, Essenwanger A, Sass J, Thun S, Krefting D. Towards Interoperability in Clinical Research - Enabling FHIR on the Open-Source Research Platform XNAT. J Med Syst. 2020 Jul 9;44(8):137.
https://owncloud.gwdg.de/index.php/f/1008999655

2. Medizininformatik Initiative - Modul Fall - ImplementationGuide, https://simplifier.net/guide/MedizininformatikInitiative-ModulFall-ImplementationGuide/BeschreibungModul?version=current

3. MII core dataset, https://art-decor.org/art-decor/decor-datasets--mide-?id=&effectiveDate=&conceptId=&conceptEffectiveDate=

4. Incremental extraction of DICOM header to a FHIR Database for Data Integration Centers of the Medical Infomatics Initative, https://www.egms.de/static/de/meetings/gmds2022/22gmds122.shtml

