```xml
<xs:element name="SalesRights">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="SalesRightsType" />
            <xs:element name="Territory" maxOccurs="unbounded" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="CountriesIncluded" minOccurs="0" />
                        <xs:element ref="RegionsIncluded" minOccurs="0" />
                        <xs:element ref="CountriesExcluded" minOccurs="0" />
                        <xs:element ref="RegionsExcluded" minOccurs="0" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="ProductIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="PublisherName" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSalesRights](.attachments/ONIXSalesRights.png)
