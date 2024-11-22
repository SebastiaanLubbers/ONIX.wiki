```xml
<xs:element name="Tax">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="TaxType" minOccurs="0" />
            <xs:element ref="TaxRateCode" minOccurs="0" />
            <xs:element ref="TaxRatePercent" minOccurs="0" />
            <xs:element ref="TaxableAmount" minOccurs="0" />
            <xs:element ref="TaxAmount" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXTax](.attachments/ONIXTax.png)
