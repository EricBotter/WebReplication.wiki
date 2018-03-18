# IPNS

InterPlanetary Name Space is a system used in [[IPFS]] to create an association between an immutable link/URL to mutable data. 

Since [[IPFS]] is content addressed, every time a change happens to an object, its address changes too. With IPNS, we can associate an IPFS address to an IPNS address, and that association can be updated over time.

Sadly, an IPNS address is also a hash, used to verify the validity of the content published to that address. That hash can be represented in more human readable forms, such as Proquint Pronounciable Identifiers or support for DNS TXT records.

## Contrasts with WebR

- IPNS does not allow abritrary names to be used as addresses, without resorting to DNS TXT records. DNS is a centralized system, which should be avoided in WebR.
- IPNS records are not permanent, and last twelve hours (see note 1). In WebR, names should live as long as the content creator wants, without being tied to some time constraint.

# Resources

- Note 1: [https://discuss.ipfs.io/t/confusion-about-ipns/1414]
