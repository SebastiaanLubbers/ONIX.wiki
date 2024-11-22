```xml
<xs:element name="ProductFormFeature">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ProductFormFeatureType" />
            <xs:element ref="ProductFormFeatureValue" minOccurs="0" />
            <xs:element ref="ProductFormFeatureDescription" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXProductFormFeature](.attachments/ONIXProductFormFeature.png)
