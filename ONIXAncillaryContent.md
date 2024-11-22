```xml
<xs:element name="AncillaryContent">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="AncillaryContentType" />
            <xs:element ref="AncillaryContentDescription" minOccurs="0" />
            <xs:element ref="Number" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXAncillaryContent](.attachments/ONIXAncillaryContent.png)
