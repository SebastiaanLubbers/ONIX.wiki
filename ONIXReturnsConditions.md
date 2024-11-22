```xml
<xs:element name="ReturnsConditions">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ReturnsCodeType" />
            <xs:element ref="ReturnsCodeTypeName" minOccurs="0" />
            <xs:element ref="ReturnsCode" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXReturnsConditions](.attachments/ONIXReturnsConditions.png)
