```xml
<xs:element name="ResourceVersion">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ResourceForm" />
            <xs:element ref="ResourceVersionFeature" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ResourceLink" maxOccurs="unbounded" />
            <xs:element ref="ContentDate" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXResourceVersion](.attachments/ONIXResourceVersion.png)
