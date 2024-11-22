```xml
<xs:element name="PriceCondition">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="PriceConditionType" />
            <xs:element ref="PriceConditionQuantity" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPriceCondition](.attachments/ONIXPriceCondition.png)
