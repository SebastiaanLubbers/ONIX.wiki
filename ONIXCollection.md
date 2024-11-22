```xml
<xs:element name="Collection">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="CollectionType" />
            <xs:element ref="SourceName" minOccurs="0" />
            <xs:element ref="CollectionIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="TitleDetail" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="Contributor" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXCollection](.attachments/ONIXCollection.png)
