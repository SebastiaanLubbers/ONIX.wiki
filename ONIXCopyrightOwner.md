```xml
<xs:element name="CopyrightOwner">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="CopyrightOwnerIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:choice minOccurs="0">
                <xs:element ref="PersonName" />
                <xs:element ref="CorporateName" />
            </xs:choice>
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXCopyrightOwner](.attachments/ONIXCopyrightOwner.png)
