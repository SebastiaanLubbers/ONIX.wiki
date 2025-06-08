```xml
<xs:element name="Date">
    <xs:complexType>
        <xs:simpleContent>
            <xs:extension base="dt.NonEmptyString">
                <xs:attribute name="dateformat" type="List55" />
            </xs:extension>
        </xs:simpleContent>
    </xs:complexType>
</xs:element>
```

![ONIXContentDate](.attachments/ONIXContentDate.png)
```xml
<xs:element name="ContentDate">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="ContentDateRole">
                <xs:complexType>
                    <xs:simpleContent>
                        <xs:extension base="List155" />
                    </xs:simpleContent>
                </xs:complexType>
            </xs:element>
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXContributorDate](.attachments/ONIXContributorDate.png)
```xml
<xs:element name="ContributorDate">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="ContributorDateRole">
                <xs:complexType>
                    <xs:simpleContent>
                        <xs:extension base="List177" />
                    </xs:simpleContent>
                </xs:complexType>
            </xs:element>
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXMarketDate](.attachments/ONIXMarketDate.png)
```xml
<xs:element name="MarketDate">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="MarketDateRole">
                <xs:complexType>
                    <xs:simpleContent>
                        <xs:extension base="List163" />
                    </xs:simpleContent>
                </xs:complexType>
            </xs:element>
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPriceDate](.attachments/ONIXPriceDate.png)
```xml
<xs:element name="PriceDate">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="PriceDateRole">
                <xs:complexType>
                    <xs:simpleContent>
                        <xs:extension base="List173" />
                    </xs:simpleContent>
                </xs:complexType>
            </xs:element>
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPublishingDate](.attachments/ONIXPublishingDate.png)
```xml
<xs:element name="PublishingDate">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="PublishingDateRole">
                <xs:complexType>
                    <xs:simpleContent>
                        <xs:extension base="List163" />
                    </xs:simpleContent>
                </xs:complexType>
            </xs:element>
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSupplyDate](.attachments/ONIXSupplyDate.png)
```xml
<xs:element name="SupplyDate">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="SupplyDateRole">
                <xs:complexType>
                    <xs:simpleContent>
                        <xs:extension base="List166" />
                    </xs:simpleContent>
                </xs:complexType>
            </xs:element>
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```
