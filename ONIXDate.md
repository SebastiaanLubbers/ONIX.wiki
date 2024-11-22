```xml
<xs:element name="***Date">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="***DateRole" />
            <!--<xs:element ref="DateFormat" minOccurs="0" />-->
            <xs:element ref="Date" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

|		|		|		|
|---	|---	|---	|
|	![ONIXContentDate](.attachments/ONIXContentDate.png)	|	![ONIXContributorDate](.attachments/ONIXContributorDate.png)	|	![ONIXMarketDate](.attachments/ONIXMarketDate.png)	|
|	![ONIXPriceDate](.attachments/ONIXPriceDate.png)		|	![ONIXPublishingDate](.attachments/ONIXPublishingDate.png)		|	![ONIXSupplyDate](.attachments/ONIXSupplyDate.png)	|
|		|		|		|
