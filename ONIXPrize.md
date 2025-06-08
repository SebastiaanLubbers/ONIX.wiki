```xml
<xs:element name="Prize">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="PrizeName" />
            <xs:element ref="PrizeYear" minOccurs="0" />
            <xs:element ref="PrizeCountry" minOccurs="0" />
            <xs:element ref="PrizeCode" minOccurs="0" />
            <xs:element ref="PrizeJury" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPrize](.attachments/ONIXPrize.png)
