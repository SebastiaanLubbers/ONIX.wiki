```xml
<xs:element name="Addressee">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="AddresseeIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="AddresseeName" minOccurs="0" />
            <xs:element ref="ContactName" minOccurs="0" />
            <xs:element ref="EmailAddress" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXAddressee](.attachments/ONIXAddressee.png)
