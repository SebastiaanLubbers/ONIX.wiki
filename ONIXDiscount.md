```xml
<xs:element name="Discount">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="DiscountType" minOccurs="0" />
            <xs:element ref="Quantity" minOccurs="0" />
            <xs:element ref="DiscountPercent" minOccurs="0" />
            <xs:element ref="DiscountAmount" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXDiscount](.attachments/ONIXDiscount.png)
