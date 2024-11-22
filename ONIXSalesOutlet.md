```xml
<xs:element name="SalesOutlet">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="SalesOutletIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="SalesOutletName" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSalesOutlet](.attachments/ONIXSalesOutlet.png)
