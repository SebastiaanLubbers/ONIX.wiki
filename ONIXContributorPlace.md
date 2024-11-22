```xml
<xs:element name="ContributorPlace">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ContributorPlaceRelator" />
            <xs:element ref="CountryCode" minOccurs="0" />
            <xs:element ref="RegionCode" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXContributorPlace](.attachments/ONIXContributorPlace.png)
