### Database Structure

- CertificateInfo : collection that includes private key for PMS, certificate for PMS, and certificate for certificate authority(CA)

- CompanyInfo : collection that includes the information of PMS owner

- EPCISEvent : collection that includes the events fetched from EPCIS

- PartnerInfo : collection that includes the information about business partners and their person in charge

- PedigreeInfo : collection that includes the pedigrees

- ProductInfo : collection that includes the information of product. the information are identified by sgtin. a PMS refers a production information to generate or update a pedigree, so oritinally the PMS should generate the pedigree with the production information fetched from GS1 source. however, this makes a PMS interoperate with GS1 source, we temporally make the manager of PMS store the product information to the PMS in advance.

- UserInfo : collection that includes the information of PMS user or manager.


