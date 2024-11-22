```xml
<xs:element name="PublisherRepresentative">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="AgentRole" />
            <xs:element ref="AgentIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="AgentName" minOccurs="0" />
            <xs:element ref="TelephoneNumber" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="FaxNumber" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="EmailAddress" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="Website" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPublisherRepresentative](.attachments/ONIXPublisherRepresentative.png)
