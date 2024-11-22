```xml
<xs:element name="SalesRestriction">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="SalesRestrictionType" />
            <xs:element ref="SalesOutlet" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="SalesRestrictionNote" minOccurs="0" />
            <xs:element ref="StartDate" minOccurs="0" />
            <xs:element ref="EndDate" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSalesRestriction](.attachments/ONIXSalesRestriction.png)
