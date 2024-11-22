```xml
<xs:element name="Barcode">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="BarcodeType" />
            <xs:element ref="PositionOnProduct" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXBarcode](.attachments/ONIXBarcode.png)
