Describe CaAdditionalAttributes here.

SAN
	

Name-value collection
	

This value MUST contain a collection of one or more name-value pairs for the SubjectAltName extension. The format for the internal collection MUST be: "name1=value1&name2=value".

The supported names for this internal name-value collection are:

Guid

Email

FQDN

Dn

url

ipaddress

oid

upn

spn

For all these names, the value MAY be any string.

In addition to these names, the name MAY be any OID. If it is an OID, the value MUST be encoded as defined in the following table.
	

1.2.3.4=user679

&guid=exampleguid

&oid=4.3.2.1

&email=user679@c
