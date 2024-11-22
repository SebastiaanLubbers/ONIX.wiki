```xml
<xs:element name="TextContent">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="TextType" />
            <xs:element ref="ContentAudience" maxOccurs="unbounded" />
            <xs:element ref="Text" />
            <xs:element ref="TextAuthor" minOccurs="0" />
            <xs:element ref="TextSourceCorporate" minOccurs="0" />
            <xs:element ref="SourceTitle" minOccurs="0" />
            <xs:element ref="ContentDate" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXTextContent](.attachments/ONIXTextContent.png)
