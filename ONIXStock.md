```xml
<xs:element name="Stock">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="LocationIdentifier" minOccurs="0" />
            <xs:element ref="LocationName" minOccurs="0" />
            <xs:choice>
                <xs:element name="StockQuantityCoded">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element ref="StockQuantityCodeType" />
                            <xs:element ref="StockQuantityCodeTypeName" minOccurs="0" />
                            <xs:element ref="StockQuantityCode" />
                        </xs:sequence>
                    </xs:complexType>
                </xs:element>
                <xs:element ref="OnHand" />
            </xs:choice>
            <xs:element ref="OnOrder" minOccurs="0" />
            <xs:element ref="CBO" minOccurs="0" />
            <xs:element ref="OnOrderDetail" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXStock](.attachments/ONIXStock.png)
