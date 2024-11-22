```xml
<xs:element name="DiscountCoded">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="DiscountCodeType" />
            <xs:element ref="DiscountCodeTypeName" minOccurs="0" />
            <xs:element ref="DiscountCode" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXDiscountCoded](.attachments/ONIXDiscountCoded.png)
