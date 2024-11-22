```xml
<xs:element name="ProductPart">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="PrimaryPart" minOccurs="0" />
            <xs:element ref="ProductIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ProductForm" />
            <xs:element ref="ProductFormDetail" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ProductFormFeature" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ProductFormDescription" minOccurs="0" />
            <xs:element ref="ProductContentType" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="NumberOfItemsOfThisForm" minOccurs="0" />
            <xs:element ref="NumberOfCopies" minOccurs="0" />
            <xs:element ref="CountryOfManufacture" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![alt text](.attachments/ONIXProductPart.png)
