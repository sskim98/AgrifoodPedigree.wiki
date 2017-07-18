### Database Structure

- CertificateInfo : collection that includes private key for PMS, certificate for PMS, and certificate for certificate authority(CA)

- CompanyInfo : collection that includes the information of PMS owner

- EPCISEvent : collection that includes the events fetched from EPCIS

- PartnerInfo : collection that includes the information about business partners and their person in charge

- PedigreeInfo : collection that includes the pedigrees

- ProductInfo : collection that includes the information of products. the information is identified by sgtin. a PMS refers a production information to generate or update a pedigree, so originally the PMS should generate the pedigree with the production information fetched from GS1 source. however, this makes a PMS interoperate with GS1 source, we temporally make the manager of PMS store the product information to the PMS in advance.

- TrustCertificateInfo : collection that includes private certificate for private certificate authority(CA). When cooperatives in the supply chain, the cooperatives can be a private CA. when a member generates a pedigree, the pedigree is signed by the private key for the member and include the private certificate for the member and private CA. when a PMS detect a pedigree which includes a private CA certificate, the PMS extracts the certificate and store it into this collection. The manager of PMS can decide whether he/she trusts the certificate or not. Only he/she decide to trust the certificate, the pedigree that includes the certificate can be in PMS's confidence.

- UserInfo : collection that includes the information of PMS user or manager.


