```xml
<xs:element name="Territory">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="CountriesIncluded" minOccurs="0" />
            <xs:element ref="RegionsIncluded" minOccurs="0" />
            <xs:element ref="CountriesExcluded" minOccurs="0" />
            <xs:element ref="RegionsExcluded" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXTerritory](.attachments/ONIXTerritory.png)
