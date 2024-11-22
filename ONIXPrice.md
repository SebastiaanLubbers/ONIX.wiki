```xml
<xs:element name="Price">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="PriceType" minOccurs="0" />
            <xs:element ref="PriceQualifier" minOccurs="0" />
            <xs:element ref="PriceTypeDescription" minOccurs="0" />
            <xs:element ref="PricePer" minOccurs="0" />
            <xs:element ref="PriceCondition" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="MinimumOrderQuantity" minOccurs="0" />
            <xs:element ref="BatchBonus" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="DiscountCoded" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="Discount" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="PriceStatus" minOccurs="0" />
            <xs:choice>
                <xs:element ref="PriceAmount" />
                <xs:element name="PriceCoded">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element ref="PriceCodeType" />
                            <xs:element ref="PriceCodeTypeName" minOccurs="0" />
                            <xs:element ref="PriceCode" />
                        </xs:sequence>
                    </xs:complexType>
                </xs:element>
            </xs:choice>
            <xs:element ref="Tax" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="CurrencyCode" minOccurs="0" />
            <xs:element name="Territory" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="CountriesIncluded" minOccurs="0" />
                        <xs:element ref="RegionsIncluded" minOccurs="0" />
                        <xs:element ref="CountriesExcluded" minOccurs="0" />
                        <xs:element ref="RegionsExcluded" minOccurs="0" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="CurrencyZone" minOccurs="0" />
            <xs:element name="ComparisonProductPrice" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="ProductIdentifier" maxOccurs="unbounded" />
                        <xs:element ref="PriceType" minOccurs="0" />
                        <xs:element ref="PriceAmount" />
                        <xs:element ref="CurrencyCode" minOccurs="0" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="PriceDate" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="PrintedOnProduct" minOccurs="0" />
            <xs:element ref="PositionOnProduct" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPrice](.attachments/ONIXPrice.png)
