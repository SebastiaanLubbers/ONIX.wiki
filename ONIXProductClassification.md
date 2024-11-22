```xml
<xs:element name="ProductClassification">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ProductClassificationType" />
            <xs:element ref="ProductClassificationCode" />
            <xs:element ref="Percent" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXProductClassification](.attachments/ONIXProductClassification.png)
