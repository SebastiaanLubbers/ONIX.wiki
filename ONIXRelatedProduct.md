```xml
<xs:element name="RelatedProduct">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ProductRelationCode" maxOccurs="unbounded" />
            <xs:element ref="ProductIdentifier" maxOccurs="unbounded" />
            <xs:element ref="ProductForm" minOccurs="0" />
            <xs:element ref="ProductFormDetail" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXRelatedProduct](.attachments/ONIXRelatedProduct.png)
