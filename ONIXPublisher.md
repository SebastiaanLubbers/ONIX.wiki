```xml
<xs:element name="Publisher">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="PublishingRole" />
            <xs:element ref="PublisherIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="PublisherName" minOccurs="0" />
            <xs:element ref="Website" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPublisher](.attachments/ONIXPublisher.png)
