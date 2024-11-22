```xml
<xs:element name="CitedContent">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="CitedContentType" />
            <xs:element ref="ContentAudience" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="SourceType" minOccurs="0" />
            <xs:element ref="SourceTitle" minOccurs="0" />
            <xs:sequence minOccurs="0">
                <xs:element ref="ListName" />
                <xs:element ref="PositionOnList" />
            </xs:sequence>
            <xs:element ref="CitationNote" minOccurs="0" />
            <xs:element ref="ResourceLink" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ContentDate" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXCitedContent](.attachments/ONIXCitedContent.png)
