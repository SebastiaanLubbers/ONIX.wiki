```xml
<xs:element name="ProductSupply">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="Market" minOccurs="0" maxOccurs="unbounded" />
            <xs:element name="MarketPublishingDetail" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="PublisherRepresentative" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="MarketPublishingStatus" />
                        <xs:element ref="MarketPublishingStatusNote" minOccurs="0" />
                        <xs:element ref="MarketDate" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="PromotionCampaign" minOccurs="0" />
                        <xs:element ref="PromotionContact" minOccurs="0" />
                        <xs:element ref="InitialPrintRun" minOccurs="0" />
                        <xs:element ref="ReprintDetail" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="CopiesSold" minOccurs="0" />
                        <xs:element ref="BookClubAdoption" minOccurs="0" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="SupplyDetail" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXProductSupply](.attachments/ONIXProductSupply.png)
