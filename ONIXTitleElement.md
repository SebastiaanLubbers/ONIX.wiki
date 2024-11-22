```xml
<xs:element name="TitleElement">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="TitleElementLevel" />
            <xs:element ref="PartNumber" minOccurs="0" />
            <xs:element ref="YearOfAnnual" minOccurs="0" />
            <xs:element ref="TitleText" minOccurs="0" />
            <xs:element ref="TitlePrefix" minOccurs="0" />
            <xs:element ref="TitleWithoutPrefix" minOccurs="0" />
            <xs:element ref="Subtitle" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXTitleElement](.attachments/ONIXTitleElement.png)
