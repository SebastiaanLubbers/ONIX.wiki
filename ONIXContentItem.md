```xml
<xs:element name="ContentItem">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="LevelSequenceNumber" minOccurs="0" />
            <xs:element name="TextItem">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="TextItemType" />
                        <xs:element ref="TextItemIdentifier" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="PageRun" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="NumberOfPages" minOccurs="0" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="ComponentTypeName" minOccurs="0" />
            <xs:element ref="ComponentNumber" minOccurs="0" />
            <xs:element ref="TitleDetail" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="Contributor" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="Subject" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="NameAsSubject" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="TextContent" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="CitedContent" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="SupportingResource" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="RelatedWork" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXContentItem](.attachments/ONIXContentItem.png)
