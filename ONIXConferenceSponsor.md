```xml
<xs:element name="ConferenceSponsor">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ConferenceSponsorIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:choice minOccurs="0">
                <xs:element ref="PersonName" />
                <xs:element ref="CorporateName" />
            </xs:choice>
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXConferenceSponsor](.attachments/ONIXConferenceSponsor.png)
